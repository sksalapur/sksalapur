<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=111111&height=250&section=header&text=Shashank%20Salapur&fontSize=80&animation=fadeIn&fontAlignY=35&desc=Android%20%7C%20Systems%20%7C%20Backend%20%7C%20AI%20Engineer&descAlignY=60&descAlign=50&fontColor=ffffff" />

  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=20&pause=1000&color=00D2FF&center=true&vCenter=true&width=640&lines=Building+Things+That+Actually+Ship;Android+%7C+Kotlin+%7C+Jetpack+Compose+%7C+FFmpeg;AOSP+17+ROMs+%7C+Linux+6.6+Kernel+%7C+ADPF;Audio+HAL+%7C+Native+C%2B%2B+%7C+HIDL+%7C+SELinux;Python+%7C+FastAPI+%7C+Next.js+%26+RAG;Open+To+Internships+%26+Remote+Roles" alt="Typing SVG" />
</div>

<p align="center">
  <a href="https://sksalapur.github.io/"><img src="https://img.shields.io/badge/Portfolio-sksalapur.github.io-00D2FF?logo=googlechrome&logoColor=white&style=for-the-badge" /></a>
  <a href="mailto:sksalapur@gmail.com"><img src="https://img.shields.io/badge/Gmail-sksalapur%40gmail.com-EA4335?logo=gmail&logoColor=white&style=for-the-badge" /></a>
  <a href="https://linkedin.com/in/sksalapur"><img src="https://img.shields.io/badge/LinkedIn-sksalapur-0A66C2?logo=linkedin&logoColor=white&style=for-the-badge" /></a>
  <img src="https://img.shields.io/badge/Open%20To-Internships%20%26%20Remote-brightgreen?style=for-the-badge" />
</p>

---

## ⚡ What I Do

I build across the full stack—from **AOSP/Android 17 ROMs, Linux 6.6 kernels, C/C++ HAL bridges, and hardware telemetry pipelines** to **cloud/edge backends and applied AI**. My focus is shipping **complete, original production software**, not just prototypes.

- 🔧 **Systems, Kernel & ROMs**: AOSP/Android 17 ROM bring-up (`camellia` / MT6833), Linux `6.6.30` (`EEVDF`, `MGLRU`, `BBR`, `Mali r49p1`), PowerHAL/`ADPF` & `HIDL` C++ daemons, `SELinux` policies, native `C` codec shims, Android Audio HAL overlays, `/proc/asound` polling, `LSPosed`/Xposed hooks, ELF/vtable/Smali patching, Bluetooth `RFCOMM`, and `OBD2`/`ISO-TP` diagnostics.
- 📱 **Android**: `Kotlin 2.0+`, `Jetpack Compose`, `Android Auto`, `USB OTG` / `SAF`, `FFmpegKit Audio`, `Room DB`, `WorkManager`, `Dagger Hilt`, `DataStore`, `Foreground Services`, `Glance` widgets, and `AGSL` runtime shaders.
- ⚙️ **Backend & Edge**: `Python`, `FastAPI`, `Cloudflare Workers` (`TypeScript`), `Cloudflare D1` (`SQLite`), `Docker`, `SQLite`, and high-concurrency ETL pipelines.
- 🤖 **AI / ML**: Retrieval-Augmented Generation (`Firestore` 768-dim vector search, `Groq LLaMA 3.3 70B`, `Google Gemini`), `scikit-learn`, `LIME` explainability, `VADER`, and on-device `ML Kit`.
- 🕸️ **Web**: Full-stack web apps with `Next.js`, `React`, `TypeScript`, and `TailwindCSS`.

---

## 🚀 Featured Projects

<!-- SPOTLIGHT PROJECT -->
<table>
  <tr>
    <td align="center">
      <h3>🏍️ <a href="https://github.com/sksalapur/MotoCortex">MotoCortex V2</a> &nbsp;—&nbsp; <em>FLAGSHIP</em></h3>
      <p><strong>Offline Motorcycle Telemetry, Android Auto &amp; ISO-TP Diagnostics HUD</strong></p>
      <p>100% offline Kotlin telemetry platform built end-to-end: Bluetooth RFCOMM reflection fallback for ELM327 adapters, calibrated throttle &amp; ignition inference, and Foreground Service Room logging, plus <strong>ISO-TP multi-frame DTC parsing</strong>, speed-density power/torque calibration, Android Auto <code>CarAppService</code>, UDP IMU lean telemetry, AGSL shaders, Room v2 &amp; 15+ unit test suites.</p>
      <p>
        <img src="https://img.shields.io/badge/Kotlin_2.0+-7F52FF?logo=kotlin&logoColor=white" />
        <img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?logo=jetpackcompose&logoColor=white" />
        <img src="https://img.shields.io/badge/OBD2_/_ISO--TP-FF4500" />
        <img src="https://img.shields.io/badge/Android_Auto-3DDC84?logo=androidauto&logoColor=white" />
        <img src="https://img.shields.io/badge/Bluetooth_RFCOMM-0082FC?logo=bluetooth&logoColor=white" />
        <img src="https://img.shields.io/badge/AGSL_/_Room_DB-34A853?logo=sqlite&logoColor=white" />
      </p>
    </td>
  </tr>
</table>

<table bordercolor="#30363d">
  <!-- ROW 1: ANDROID 17 ROMS & LINUX 6.6 KERNEL -->
  <tr>
    <td width="50%" valign="top">
      <h3 align="center">🤖 <a href="https://github.com/sksalapur/voltage_camellia">VoltageOS 6.4</a> &amp; <a href="https://github.com/sksalapur/infinity_camellia">Infinity X 4.3</a></h3>
      <br />
      <p><strong>Unofficial Android 17 (<code>cp2a</code>) ROMs &middot; 371 GitHub Downloads</strong></p>
      <p>Maintained release hubs, manifests &amp; OTA feeds for Redmi Note 10 5G / Note 10T 5G / POCO M3 Pro 5G (<code>M2103K19I</code> verified, SELinux <code>Enforcing</code>, <code>0</code> crashes). Ships <strong>FLUX 6.6 v1.2</strong>, <code>MiuiCamera</code> + <code>Aperture</code>, <code>MiRemote</code>, 5G NR SA (<code>mtk_5g_sa</code>), recovery touch, SD card &amp; AAC VBR fixes, SourceForge GApps/Vanilla builds &amp; <a href="https://t.me/camellia_builds_by_sks">Telegram support</a>.</p>
      <p align="center">
        <img src="https://img.shields.io/badge/Android_17-3DDC84?logo=android&logoColor=white" />
        <img src="https://img.shields.io/badge/AOSP_/_OTA-00D2FF" />
        <img src="https://img.shields.io/badge/SELinux_Enforcing-228B22" />
        <img src="https://img.shields.io/badge/MT6833-F38020" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3 align="center">🐧 <a href="https://github.com/sksalapur/kernel_xiaomi_mt6833">FLUX Linux 6.6 Kernel</a></h3>
      <br />
      <p><strong>Production <code>6.6.30-Flux-v1.2</code> Kernel (+ Optional KernelSU <code>v3.3.2</code>)</strong></p>
      <p>Downstream fork of <a href="https://github.com/SantiPT007/kernel_xiaomi_mt6833"><code>SantiPT007</code></a> (<strong>26 commits ahead</strong>): <strong>EEVDF</strong> + <code>300 Hz</code>, Mali <strong><code>r49p1</code></strong>, <strong>MGLRU</strong> + <code>lz4</code>/<code>zstd</code> ZRAM, <strong>BBR</strong>/<code>FQ</code>/WireGuard, kCFI/BTI/MTE &amp; 279 modules. Measured on <code>M2103K19I</code>: SystemUI jank <strong>15.75% &rarr; 5.19% (&minus;67%)</strong>, p95 <strong>57 &rarr; 34 ms</strong>, GPU fence timeouts <strong>102 &rarr; 52</strong>, QC2 9V &amp; SD CD fixes.</p>
      <p align="center">
        <img src="https://img.shields.io/badge/Linux_6.6-FCC624?logo=linux&logoColor=black" />
        <img src="https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=black" />
        <img src="https://img.shields.io/badge/Clang_18--20-262D3A" />
        <img src="https://img.shields.io/badge/KernelSU-009688" />
      </p>
    </td>
  </tr>
  <!-- ROW 2: USB OTG AUDIO UTILITY & AUDIO HAL -->
  <tr>
    <td width="50%" valign="top">
      <h3 align="center">🎧 <a href="https://github.com/sksalapur/BitDock">BitDock</a></h3>
      <br />
      <p><strong>Offline USB OTG DAP Sync, FFmpeg Transcoder &amp; Health Scanner</strong></p>
      <p>100% offline Android utility for USB Mass Storage audio players: cold-start <code>UsbAttachActivity</code> with VID/PID pairing, single-threaded persistable <strong>SAF</strong> mirroring, <strong>Smart Codec</strong> (AAC&rarr;MP3 320k CBR, ALAC&rarr;FLAC 16/44.1), ID3v2.3 &amp; 300&times;300 art sanitizer, pre-transcode codec-weighted quality checks, corrupt-audio slice scanner &amp; <strong>24 passing unit tests</strong>.</p>
      <p align="center">
        <img src="https://img.shields.io/badge/Kotlin_2.0-7F52FF?logo=kotlin&logoColor=white" />
        <img src="https://img.shields.io/badge/Compose_M3-4285F4?logo=jetpackcompose&logoColor=white" />
        <img src="https://img.shields.io/badge/FFmpegKit_6.0.4-FF4500" />
        <img src="https://img.shields.io/badge/USB_OTG_/_SAF-0EA5E9" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3 align="center">💎 <a href="https://github.com/sksalapur/Bypass-Audio-Engine">Bypass Audio Engine</a></h3>
      <br />
      <p><strong>Zero-Latency Android Audio HAL Mod &amp; Companion (55 Downloads)</strong></p>
      <p>Bypasses Android AudioFlinger 48 kHz resampling up to 384 kHz via <code>DIRECT|RAW</code> HAL overlays, <strong>0.05 ms lock-free kernel ALSA polling</strong> (eliminating 45 ms mutex freezes), LSPosed hooks, Bluetooth RFCOMM TWS ANC/battery telemetry, live widgets, and a Compose + Cyberpunk WebUI (<code>:9090</code>) suite.</p>
      <p align="center">
        <img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white" />
        <img src="https://img.shields.io/badge/Audio_HAL_/_LSPosed-FF416C" />
        <img src="https://img.shields.io/badge/Shell_/_ALSA-4EAA25?logo=gnu-bash&logoColor=white" />
        <img src="https://img.shields.io/badge/RFCOMM-0082FC?logo=bluetooth&logoColor=white" />
      </p>
    </td>
  </tr>
  <!-- ROW 3: NATIVE CODEC SHIM & CAMERA PORT -->
  <tr>
    <td width="50%" valign="top">
      <h3 align="center">📡 <a href="https://github.com/sksalapur/LHDC-For-Camellia">LHDC for Camellia</a></h3>
      <br />
      <p><strong>Native C Codec Shim &amp; Binary Patchset (48kHz/24-bit)</strong></p>
      <p>Brings genuine LHDC V3/V5 Hi-Res audio (up to 1000 kbps) to MediaTek Dimensity 700 devices via a <strong>native C V3&rarr;V5 ABI translation shim</strong> (<code>liblhdcBT_enc.so</code>), 2-frame A2DP batching @ 660 MTU, Fluoride TX queue expansion (120 packets) with congestion ABR, Dalvik Smali fixes, <code>framework-bluetooth.jar</code> backports, and a live WebUI tuner (<code>:9092</code>).</p>
      <p align="center">
        <img src="https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=black" />
        <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" />
        <img src="https://img.shields.io/badge/JNI_/_Smali-3DDC84?logo=android&logoColor=white" />
        <img src="https://img.shields.io/badge/Bluetooth_A2DP-0082FC?logo=bluetooth&logoColor=white" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3 align="center">📷 <a href="https://github.com/sksalapur/android_device_xiaomi_miuicamera-camellia">MIUI 14 Camera (Android 17)</a></h3>
      <br />
      <p><strong>Stock <code>V14.0.6.0.TKSINXM</code> Port via C++ Vtable Patching</strong></p>
      <p>Runs stock MIUI 14 Camera natively on Android 17 (<code>cp2a</code>) alongside <code>Aperture</code> (macro/aux unlocked). Patches <code>Surface::connect(int)</code> vtable slots (<code>#0xb8</code>) directly in Xiaomi JNI libs (<strong>zero</strong> <code>libgui_shim_miuicamera.so</code>), <code>patchelf-0_9</code> ELF fixes, Smali + <code>classes4.dex</code> stubs, <code>platform_app</code> SELinux pin (<code>0</code> AVCs), 48 MP &amp; 120 fps <code>HSR_120</code> verified on <code>M2103K19I</code>.</p>
      <p align="center">
        <img src="https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white" />
        <img src="https://img.shields.io/badge/C++_Vtable_/_ELF-00599C?logo=cplusplus&logoColor=white" />
        <img src="https://img.shields.io/badge/Smali_/_DEX-3DDC84?logo=android&logoColor=white" />
        <img src="https://img.shields.io/badge/SELinux-228B22" />
      </p>
    </td>
  </tr>
  <!-- ROW 4: OFFLINE-FIRST ANDROID & PRODUCTION RAG -->
  <tr>
    <td width="50%" valign="top">
      <h3 align="center">📸 <a href="https://github.com/sksalapur/RoutePix">RoutePix</a></h3>
      <br />
      <p><strong>Unlimited Telegram Cloud Albums + AI Search (4★ &middot; 23 Releases &middot; 92 Downloads)</strong></p>
      <p>Zero-cost collaborative photo sharing using Telegram Bot API as cloud storage. Features WorkManager upload queues, <strong>AES-256-GCM encryption</strong>, and on-device ML Kit semantic image indexing across 13+ shipped releases.</p>
      <p align="center">
        <img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white" />
        <img src="https://img.shields.io/badge/Compose-4285F4?logo=jetpackcompose&logoColor=white" />
        <img src="https://img.shields.io/badge/AES--256--GCM-26A5E4?logo=telegram&logoColor=white" />
        <img src="https://img.shields.io/badge/ML_Kit-34A853?logo=google&logoColor=white" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3 align="center">🕉️ <a href="https://github.com/sksalapur/SanatanaGPT">SanatanaGPT</a></h3>
      <br />
      <p><strong>Production RAG Platform Grounded in Hindu Scriptures</strong></p>
      <p>Live full-stack RAG system (<a href="https://sanatangpt-ee992.web.app">live app</a>) performing Firestore 768-dim vector similarity search with multi-LLM orchestration (Groq LLaMA 3.3 70B &amp; Gemini 2.5 Flash) citing exact verses.</p>
      <p align="center">
        <img src="https://img.shields.io/badge/Next.js-000000?logo=next.js&logoColor=white" />
        <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" />
        <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" />
        <img src="https://img.shields.io/badge/LLaMA%20%7C%20Gemini-4285F4?logo=google&logoColor=white" />
      </p>
    </td>
  </tr>
  <!-- ROW 5: ML & DATA ENGINEERING -->
  <tr>
    <td width="50%" valign="top">
      <h3 align="center">🛡️ <a href="https://github.com/sksalapur/ReviewTrust">ReviewTrust AI</a></h3>
      <br />
      <p><strong>Fake Review Detector Across 5 E-Commerce Platforms</strong></p>
      <p>6-stage AI/ML pipeline (TF-IDF + AdaBoost, VADER, LSA, burst &amp; reviewer profiling) outputting a 0&ndash;100 Trust Score with per-review <strong>LIME explainability</strong> via FastAPI, Docker, and Kotlin Compose (with live backend status pill &amp; 5-step progress).</p>
      <p align="center">
        <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" />
        <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" />
        <img src="https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white" />
        <img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3 align="center">📱 <a href="https://github.com/sksalapur/gsmarena-scraper">GSMArena Scraper</a></h3>
      <br />
      <p><strong>Concurrent Hardware Spec ETL Pipeline (6★ &middot; 4 Forks)</strong></p>
      <p>High-concurrency Python extraction pipeline storing 106,410+ specifications across 2,751 devices into a strictly typed, 15-index SQLite relational database with proxy rotation and CLI querying.</p>
      <p align="center">
        <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" />
        <img src="https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white" />
        <img src="https://img.shields.io/badge/Data_Engineering-FF9900?logo=amazondynamodb&logoColor=white" />
      </p>
    </td>
  </tr>
  <!-- ROW 6: FRAMEWORK MODS & REAL-TIME TRACKING -->
  <tr>
    <td width="50%" valign="top">
      <h3 align="center">🎯 <a href="https://github.com/sksalapur/MIUI-Back-Gesture-Width">MIUI Back Gesture Width</a></h3>
      <br />
      <p><strong>LSPosed Input Pipeline Hook &amp; Custom APK Toolchain (1★ &middot; 57 Downloads)</strong></p>
      <p>Runtime Java hook into MIUI/HyperOS launcher (<code>com.miui.home</code>) customizing touch trigger zones, swipe thresholds, and flick sensitivity&mdash;compiled directly via a zero-Gradle Python (<code>aapt</code>/<code>d8</code>/<code>apksigner</code>) build pipeline.</p>
      <p align="center">
        <img src="https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white" />
        <img src="https://img.shields.io/badge/LSPosed_/_Xposed-FF416C" />
        <img src="https://img.shields.io/badge/Python_Build-3776AB?logo=python&logoColor=white" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3 align="center">🚌 <a href="https://github.com/sksalapur/NextStop">NextStop</a></h3>
      <br />
      <p><strong>Real-time School Bus GPS Tracking (4★ &middot; 24 Downloads)</strong></p>
      <p>Live GPS push every 4s, Haversine ETA, FCM proximity alerts, Dagger Hilt dependency injection, and role-based Compose UI (Driver/Student/Admin).</p>
      <p align="center">
        <img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white" />
        <img src="https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black" />
        <img src="https://img.shields.io/badge/Google_Maps-34A853?logo=googlemaps&logoColor=white" />
      </p>
    </td>
  </tr>
</table>

---

## 🧩 Open-Source Contributions & Additional Work

- 📡 **[`mtk_5g_sa` — Upstream Cherry-Pick](https://github.com/cristidclxvi/android_device_xiaomi_camellia/commit/e15c1758b6e1da46dbc9539a4d9c788eb4c5e2b7)** *(Cherry-picked into [`cristidclxvi/android_device_xiaomi_camellia`](https://github.com/cristidclxvi/android_device_xiaomi_camellia) `lineage-24.0`, 29★)* — `C++` / HIDL / SELinux commit `e15c1758` (`7 files, +235 insertions`, from `6d1a084`): native 188-line `IMtkRadioEx` daemon (`getSmartRatSwitch` / `smartRatSwitch`) enabling 5G NR SA provisioning at boot plus `config_hotswapCapable`.
- 🖥️ **[iDroid](https://github.com/sksalapur/iDroid)** *(OSS Systems Contribution to [`tiann/iDroid`](https://github.com/tiann/iDroid))* — `C++` / `C` / `Go` / Metal patch ([commit `3e3aadf`](https://github.com/sksalapur/iDroid/commit/3e3aadfedc051d83aa2cd7e7655c350ed184bb61)) resolving Adreno 830 Metal-to-Vulkan GPU mode, Spotlight CPU spin, and IconServices `vm_copy` bounds.
- ✅ **[TaskSync](https://github.com/sksalapur/TaskSync)** *([Live App](https://tasksync-0711.web.app) &middot; 1★)* — Real-time collaborative workspace with pagination and workflow state transitions built in React 18, Vite, TailwindCSS &amp; Firebase.
- 💤 **[MIUI-Home-DT2S](https://github.com/sksalapur/MIUI-Home-DT2S)** *(46 downloads)* — Single-purpose Java LSPosed module enabling Double Tap to Sleep on empty launcher workspace areas.

### 🛠️ Patched Android 17 Forks (`camellia` / MT6833)

All 15 downstream forks maintained alongside [VoltageOS 6.4](https://github.com/sksalapur/voltage_camellia) and [Project Infinity X 4.3](https://github.com/sksalapur/infinity_camellia) with original upstream history and attribution preserved:

| Repository | Branch | Upstream Base | Key Patches &amp; Customizations |
| :--- | :--- | :--- | :--- |
| [`kernel_xiaomi_mt6833`](https://github.com/sksalapur/kernel_xiaomi_mt6833) | `camellia-6.6` | [`SantiPT007`](https://github.com/SantiPT007/kernel_xiaomi_mt6833) | **26 ahead** &mdash; `FLUX v1.2` (`6.6.30`), Clang 18&ndash;20, `host-suspend-disable;` OTG fix, SD CD polarity, `apusys` stubs, HVDCP 9V, recovery touch, optional KernelSU `v3.3.2` |
| [`android_device_xiaomi_camellia`](https://github.com/sksalapur/android_device_xiaomi_camellia) | `voltage-17` / `infinity-17` / `voltage-16` | [`cristidclxvi`](https://github.com/cristidclxvi/android_device_xiaomi_camellia) | **20 / 22 / 1 ahead** &mdash; `mtk_5g_sa`, QS blur &amp; 90 Hz SF tuning, `ADPF_DEFAULT`, `task_profiles` uclamp, MLS `setsched`, OTA overlays, `11240000.mmc` fstab, FP nav exclusion, AAC VBR |
| [`android_hardware_lineage_interfaces`](https://github.com/sksalapur/android_hardware_lineage_interfaces) | `infinity-17` | [`LineageOS`](https://github.com/LineageOS/android_hardware_lineage_interfaces) | **3 ahead** &mdash; Open-source `AdpfMtkBridge.h` (64-slot `mSessionId&harr;sid`, 8 guarded hooks) + `livedisplay_sysfs_se_value` HBM fix |
| [`hardware_voltage_interfaces`](https://github.com/sksalapur/hardware_voltage_interfaces) | `voltage-17` | [`VoltageOS`](https://github.com/VoltageOS/hardware_voltage_interfaces) | `AdpfMtkBridge` (`1b20631`) + `livedisplay_sysfs_se_value` (`46220c2`) |
| [`packages_modules_Wifi`](https://github.com/sksalapur/packages_modules_Wifi) | `voltage-17` / `voltage-16` | [`VoltageOS`](https://github.com/VoltageOS/packages_modules_Wifi) | **5 ahead** &mdash; MTK `configureChip` quirk, HAL country-code fallback, single-radio SoftAP/STA channel sharing (`fieldmar`) |
| [`packages_modules_Bluetooth`](https://github.com/sksalapur/packages_modules_Bluetooth) | `voltage-17` / `voltage-16` | [`VoltageOS`](https://github.com/VoltageOS/packages_modules_Bluetooth) | Multipoint A2DP/HFP retry (`Clément Songis`), MTK sniff subrating &amp; stray LE HCI response filters |
| [`frameworks_av`](https://github.com/sksalapur/frameworks_av) | `voltage-17` | [`VoltageOS`](https://github.com/VoltageOS/frameworks_av) | MediaTek Codec2 `dequeueBuffer` release-fence leak fix (`a212b433ab`, `fieldmar`) |
| [`bootable_recovery`](https://github.com/sksalapur/bootable_recovery) | `voltage-17` | [`VoltageOS`](https://github.com/VoltageOS/bootable_recovery) | MT6833 `minui` DRM null connector/CRTC guard (`85bcd136`) |
| [`packages_apps_FMRadio`](https://github.com/sksalapur/packages_apps_FMRadio) | `voltage-17` | [`VoltageOS`](https://github.com/VoltageOS/packages_apps_FMRadio) | LP64 `sizeof(RDSData_Struct)` ABI fix (`4b52870`) |
| [`hardware_interfaces`](https://github.com/sksalapur/hardware_interfaces) | `voltage-17` | [`VoltageOS`](https://github.com/VoltageOS/hardware_interfaces) | Xiaomi MultiHAL vendor sensor type `75` crash fix (`1d8358242e`) |
| [`vendor_voltage`](https://github.com/sksalapur/vendor_voltage) | `voltage-17` | [`VoltageOS`](https://github.com/VoltageOS/vendor_voltage) | `SimpleDeviceConfig` Android 17 `cp2a` obsolete AppOps fix |
| [`android_device_mediatek_sepolicy_vndr`](https://github.com/sksalapur/android_device_mediatek_sepolicy_vndr) | `voltage-17` | [`LineageOS`](https://github.com/LineageOS/android_device_mediatek_sepolicy_vndr) | `libperfmgr` SELinux policy path switch (`721918e`) |
| [`android_kernel_xiaomi_camellia`](https://github.com/sksalapur/android_kernel_xiaomi_camellia) | `voltage-17` | Legacy `4.14.357` | `4.14.357-openela` kernel with APatch &amp; recovery touch support |
| [`android_kernel_modules_xiaomi_camellia`](https://github.com/sksalapur/android_kernel_modules_xiaomi_camellia) | `voltage-17` | MT6833 connsys | Connectivity kernel modules (Wi-Fi, BT, GPS, FM) |
| [`android_vendor_mediatek_ims`](https://github.com/sksalapur/android_vendor_mediatek_ims) | `voltage-17` | [`techyminati`](https://github.com/techyminati) / [`cristidclxvi`](https://github.com/cristidclxvi) | Unified prebuilt `com.mediatek.ims` adapted for Android 17 VoLTE &amp; NR SA (`32a265a`) |

<sub>Credits: Base trees &amp; upstream patches by <strong>SantiPT007</strong>, <strong>cristidclxvi</strong>, <strong>fieldmar</strong>, <strong>Cl&eacute;ment Songis</strong>, <strong>techyminati</strong>, <strong>Wmakes</strong>, <strong>PawelKowalsky</strong>, <strong>LineageOS</strong>, <strong>VoltageOS</strong>, <strong>Project Infinity X</strong>, and <strong>tiann/KernelSU</strong>.</sub>

---

## 📊 GitHub Analytics

<div align="center">
  <a href="https://git.io/streak-stats"><img src="https://github-readme-streak-stats-eight.vercel.app/?user=sksalapur&theme=dark&hide_border=true&border_radius=10&background=111111" alt="GitHub Streak" /></a>
</div>

<br/>

<div align="center">
  <img src="https://github-readme-stats-one-bice.vercel.app/api?username=sksalapur&show_icons=true&theme=dark&hide_border=true&include_all_commits=true&count_private=true&border_radius=10&bg_color=111111" height="150" alt="GitHub Stats" />
  <img src="https://github-readme-stats-one-bice.vercel.app/api/top-langs/?username=sksalapur&layout=compact&theme=dark&hide_border=true&border_radius=10&bg_color=111111" height="150" alt="Top Languages" />
</div>
