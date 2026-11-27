# Sideload build: signed APK, Plus included, Poco M6 Plus 5G tuned

Two things change in this tree: a CI workflow and the default LLM parameters.
Everything else is upstream `a-ghorbani/pocketpal-ai` at v1.24.0.

## 1. Why Plus is unlocked here (and why that is not a crack)

The Plus gate is a build-time constant, not a server check and not a receipt
check at runtime:

- `src/services/plus/gate.ts` → `isPlusUnlocked() = !__PLUS_STORE_GATE__ || purchaseStore.plusUnlocked`
- `babel.config.js` → `__PLUS_STORE_GATE__` is `true` only when `PLUS_STORE_GATE === 'true'`
- `.github/workflows/release.yml` (upstream) → the GitHub-Release APK is built
  with `PLUS_STORE_GATE=false`; only the Play Store AAB uses `true`
- `README.md` → *"Builds from source, and the APK on GitHub Releases from the
  release after v1.23.0, include every Plus feature with no purchase."*

So "unlocked Plus" means building the APK the way upstream builds its own free
APK. No gate code is patched, no entitlement is forged, no billing SDK removed.

| Feature | Implementation | Network needed |
|---|---|---|
| Hands-free voice | `useVoiceMode` + `whisper.rn` (local STT) | No, after the whisper model download |
| Whisper STT | whisper.cpp GGML model, cached per device tier | One-time download |
| TTS | `@pocketpalai/react-native-speech` → Android system TTS | No, once a system voice is installed |
| Local API server | `LocalApiServerStore`, on-device HTTP | No |

## 2. Source changes

### `src/utils/contextInitParamsVersions.ts` (schema 2.3 → 2.4)

New defaults in `createDefaultContextInitParams()`, and the same fallbacks in
`createContextInitParams()`:

| Param | Was | Now |
|---|---|---|
| `cache_type_k` / `cache_type_v` | `f16` | `q8_0` |
| `flash_attn_type` | `off` on Android | `auto` |
| `use_mmap` | `false` on Android | `'true'` |
| `n_gpu_layers` | `99` | `0` |
| `n_threads` | `4` | `4` (unchanged) |

Two deliberate deviations from the literal spec, both to avoid breaking model
loading:

- **`flash_attn_type: 'auto'`, not `'on'`.** `'on'` forces flash attention even
  on architectures that do not implement it, and llama.cpp then fails the
  context load. `'auto'` enables it wherever the model supports it — the intent
  of `flash_attn: true` — without that failure mode. Force `'on'` in
  Settings if you want it.
- **`n_threads_batch` is not set.** llama.rn 0.13.0-rc.11's `ContextParams` has
  no such field (`lib/typescript/types.d.ts`, verified against the published
  package). Passing it would be silently dropped, so it is omitted rather than
  faked.

The migration `2.3 → 2.4` changes **no persisted values**: these are defaults,
so an existing install keeps the settings its user chose. Only fresh installs
pick up the new ones.

Note on Android GPU: llama.rn documents `n_gpu_layers` as iOS-only. On Android,
device selection is driven by `devices` (auto) and the app's GPU toggle
(`no_gpu_devices`). `n_gpu_layers: 0` is set as requested, but if the Adreno 613
path misbehaves, turn the GPU toggle off in Settings — that is the lever that
actually works on Android.

### `src/utils/deviceCapabilities.ts`

`getRecommendedThreadCount()` is clamped to `MAX_RECOMMENDED_THREADS = 4`.
The old rule was `floor(cores * 0.8)` → **6** on this 8-core SoC; the app then
wrote 6 into the persisted settings on first launch, so a `n_threads: 4` default
alone would never have taken effect. 4 = the two A78s plus two A55s, which is
where decode throughput plateaus on this part.

### Not changed, because it already exists

- **Wake lock**: `useVoiceMode.enter()` calls `acquireKeepAwake()` and
  `exit()` releases it after the engines are freed (lines ~293 / ~355).
- **Mic muting while TTS speaks**: `voiceModeStore.setMicMuted(true)` is driven
  by the speaking phase in `useVoiceMode`.
- **Background resource release**: `ttsStore.setVoiceOutputActive(false)` and
  `engine.release()` run in `exit()`.

## 3. The workflow

`.github/workflows/build-apk.yml` (`workflow_dispatch` or a `v*` tag):

1. `ubuntu-latest`, JDK 17, Node from `.nvmrc`, Yarn classic.
2. Optional from-source llama.cpp: derives the `rnllamaVariants` allowlist and
   runs the repo's own `.github/actions/setup-hexagon-sdk`.
3. Writes `android/app/google-services.json` from `GOOGLE_SERVICES_JSON`, or a
   valid stub when absent (Firebase is only App Check for feedback/benchmark,
   which `src/api/feedback.ts` already reports as unavailable on sideloads).
4. Restores `ANDROID_KEYSTORE_BASE64`, or mints a throwaway key so a
   zero-secret run still yields an installable APK.
5. `./gradlew assembleProdRelease -PreactNativeArchitectures=arm64-v8a` with
   signing injected through the same `android.injected.signing.*` properties
   upstream's `fastlane build_android_apk` lane uses.
6. Asserts `scripts/verify-plus-gate.sh <apk> --ungated`, runs `apksigner
   verify`, dumps badging, uploads APK + `SHA256SUMS.txt` + build log, and
   attaches both to a Release.

## 4. Running it

Upstream's `.gitignore` ends with a bare `workflows/` pattern, which also matches
`.github/workflows/`. Committed files stay tracked; a new file needs `-f`:

```bash
git add -f .github/workflows/build-apk.yml
```

Stable signing identity, so a new APK updates the installed one instead of
requiring an uninstall. A 4096-bit RSA keystore is in
`/tmp/opencode/pocketpal-signing/`:

```bash
gh secret set ANDROID_KEYSTORE_BASE64   < /tmp/opencode/pocketpal-signing/pocketpal-release-key.keystore.b64
gh secret set ANDROID_KEYSTORE_PASSWORD --body "$(cat /tmp/opencode/pocketpal-signing/.storepass)"
gh secret set ANDROID_KEY_ALIAS         --body "pocketpal_key_alias"
```

The alias **must** be `pocketpal_key_alias`: `android/app/build.gradle`
hardcodes it in `signingConfigs.release`. Keep that directory somewhere safe —
losing it means later builds cannot update an installed APK.

```bash
gh workflow run build-apk.yml -f abi=arm64-v8a -f llama=from-source -f publish_release=true
gh run watch
adb install -r pocketpal-<sha>.apk
```

## 5. Poco M6 Plus 5G notes

2× Cortex-A78 @2.3 GHz + 6× Cortex-A55, Adreno 613, LPDDR4X, 6/8 GB, UFS 2.2,
5030 mAh, Android 14 / HyperOS, arm64-only.

- `abi=arm64-v8a` drops the x86_64 slice: about half the download and install
  time, and nothing on this phone can execute x86_64.
- 6 GB variant: stay at ≤1.5 B params Q4_K_M (~1 GB file). 8 GB variant: ≤3 B
  Q4_K_M (~2 GB). Raise `n_ctx` above 2048 only if you need long chats; context
  is the cheapest memory to waste.
- HyperOS: Settings → Apps → PocketPal → Battery saver → **No restrictions**,
  and enable **Autostart**. Otherwise the Local API Server and the TTS
  foreground service get killed in the background.
- Turn **Memory Extension / virtual RAM off**: it is swap on UFS 2.2, which
  costs latency and flash wear for LLM weights.
- Unload the model (Models → eject) rather than leaving it resident if standby
  drain matters.

## 6. What was verified, and where

Locally: `tsc --noEmit`, the targeted Jest suites, `actionlint` on the workflow,
and a `keytool -list` read-back of the keystore. The APK itself is only provable
in CI — no Gradle/NDK build runs in this sandbox (9.9 GB free on `/`, and the
from-source llama.cpp build plus NDK does not fit). The CI run's log and its
`--ungated` assertion are uploaded as artifacts.
