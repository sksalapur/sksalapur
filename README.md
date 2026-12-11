<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=111111&height=250&section=header&text=Shashank%20Salapur&fontSize=80&animation=fadeIn&fontAlignY=35&desc=Android%20%26%20Systems%20Developer%20%7C%20Backend%20%26%20AI%20Engineer&descAlignY=60&descAlign=50&fontColor=ffffff" />

  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=20&pause=1000&color=00D2FF&center=true&vCenter=true&width=480&lines=Building+Things+That+Actually+Ship;Android+%7C+Kotlin+%7C+Jetpack+Compose;Audio+HAL+%7C+Native+C+%7C+LSPosed;Python+%7C+FastAPI+%7C+Cloudflare+Workers;Open+To+Internships+%26+Remote+Roles" alt="Typing SVG" />
</div>

<p align="center">
  <a href="https://sksalapur.github.io/"><img src="https://img.shields.io/badge/Portfolio-sksalapur.github.io-00D2FF?logo=googlechrome&logoColor=white&style=for-the-badge" /></a>
  <a href="mailto:sksalapur@gmail.com"><img src="https://img.shields.io/badge/Gmail-sksalapur%40gmail.com-EA4335?logo=gmail&logoColor=white&style=for-the-badge" /></a>
  <a href="https://linkedin.com/in/sksalapur"><img src="https://img.shields.io/badge/LinkedIn-sksalapur-0A66C2?logo=linkedin&logoColor=white&style=for-the-badge" /></a>
  <img src="https://img.shields.io/badge/Open%20To-Internships%20%26%20Remote-brightgreen?style=for-the-badge" />
</p>

---

## ⚡ What I Do

I build across the full stack—from **low-level Android systems, C shims, and hardware telemetry pipelines** to **cloud/edge backends and applied AI**. My focus is shipping **complete, production-ready software**, not just prototypes.

- 🔧 **Systems & Hardware**: Native `C` codec shims (`dlopen`/`dlsym`), Android Audio HAL overlays, `/proc/asound` kernel telemetry, `LSPosed`/Xposed hooks, binary ELF/Dalvik patching, Bluetooth `RFCOMM`, and `OBD2`/`ISO-TP` diagnostics.
- 📱 **Android**: `Kotlin 2.0+`, `Jetpack Compose`, `Android Auto`, `Room DB`, `WorkManager`, `Dagger Hilt`, `Foreground Services`, `Glance` widgets, and `AGSL` runtime shaders.
- ⚙️ **Backend & Edge**: `Python`, `FastAPI`, `Cloudflare Workers` (`TypeScript`), `Cloudflare D1` (`SQLite`), `Docker`, `SQLite`, and high-concurrency ETL pipelines.
- 🤖 **AI / ML**: Retrieval-Augmented Generation (`Firestore` 768-dim vector search, `Groq LLaMA 3.3 70B`, `Google Gemini`), `scikit-learn`, `LIME` explainability, `VADER`, and on-device `ML Kit`.
- 🕸️ **Web**: Full-stack web apps with `Next.js`, `React`, `TypeScript`, and `TailwindCSS`.

---

## 🚀 Featured Projects

<!-- SPOTLIGHT PROJECT -->
<table>
  <tr>
    <td align="center">
      <h3>🎧 <a href="https://github.com/sksalapur/Timbre">Timbre</a> + <a href="https://github.com/sksalapur/Timbre-addon-worker">Edge Worker</a> &nbsp;—&nbsp; <em>FLAGSHIP</em></h3>
      <p><strong>Bit-Perfect 24-bit/192kHz Lossless Music Player &amp; Cloudflare Edge Gateway</strong></p>
      <p>High-fidelity Android music player with direct userspace USB DAC (UAC1/UAC2) hardware routing, 0 ms queue artwork pre-warming, and live Bluetooth LHDCv5/LDAC telemetry. Paired with an original <strong>Cloudflare Workers + D1 (SQLite) TypeScript edge gateway</strong> featuring parallel lossless probing, Telegram Bot token auth, and strict daily quota enforcement.</p>
      <p>
        <img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white" />
        <img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?logo=jetpackcompose&logoColor=white" />
        <img src="https://img.shields.io/badge/USB_DAC_/_AudioTrack-00E5FF" />
        <img src="https://img.shields.io/badge/Cloudflare_Workers-F38020?logo=cloudflare&logoColor=white" />
        <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" />
        <img src="https://img.shields.io/badge/D1_SQLite-003B57?logo=sqlite&logoColor=white" />
      </p>
    </td>
  </tr>
</table>

<table bordercolor="#30363d">
  <!-- ROW 1: SYSTEMS & AUDIO HAL -->
  <tr>
    <td width="50%" valign="top">
      <h3 align="center">💎 <a href="https://github.com/sksalapur/Bypass-Audio-Engine">Bypass Audio Engine</a></h3>
      <br />
      <p><strong>Zero-Latency Android Audio HAL Mod &amp; Companion Suite</strong></p>
      <p>Bypasses Android AudioFlinger 48 kHz resampling up to 384 kHz via <code>DIRECT|RAW</code> HAL overlays, <strong>0.05 ms lock-free kernel ALSA polling</strong> (eliminating 45 ms mutex freezes), LSPosed hooks, Bluetooth RFCOMM TWS ANC/battery telemetry, live widgets, and a Compose + Cyberpunk WebUI (<code>:9090</code>) suite.</p>
      <p align="center">
        <img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white" />
        <img src="https://img.shields.io/badge/Audio_HAL_/_LSPosed-FF416C" />
        <img src="https://img.shields.io/badge/Shell_/_ALSA-4EAA25?logo=gnu-bash&logoColor=white" />
        <img src="https://img.shields.io/badge/RFCOMM-0082FC?logo=bluetooth&logoColor=white" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3 align="center">📡 <a href="https://github.com/sksalapur/LHDC-For-Camellia">LHDC for Camellia</a></h3>
      <br />
      <p><strong>Native C Codec Shim &amp; Binary Patchset (48kHz/24-bit)</strong></p>
      <p>Brings genuine LHDC V3/V5 Hi-Res audio to MediaTek Dimensity 700 devices via a <strong>native C V3&rarr;V5 ABI translation shim</strong> (<code>liblhdcBT_enc.so</code>), 2-frame A2DP batching @ 660 MTU, Fluoride TX queue expansion (120 packets) with congestion ABR, Dalvik Smali fixes, <code>framework-bluetooth.jar</code> backports, and a live WebUI tuner (<code>:9092</code>).</p>
      <p align="center">
        <img src="https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=black" />
        <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" />
        <img src="https://img.shields.io/badge/JNI_/_Smali-3DDC84?logo=android&logoColor=white" />
        <img src="https://img.shields.io/badge/Bluetooth_A2DP-0082FC?logo=bluetooth&logoColor=white" />
      </p>
    </td>
  </tr>
  <!-- ROW 2: HARDWARE & OFFLINE-FIRST ANDROID -->
  <tr>
    <td width="50%" valign="top">
      <h3 align="center">🏍️ <a href="https://github.com/sksalapur/MotoCortex">MotoCortex</a> (<a href="https://github.com/sksalapur/MotoCortex/tree/revamp/v2-autonomous">v2 branch</a>)</h3>
      <br />
      <p><strong>Offline Motorcycle Telemetry &amp; Diagnostics HUD</strong></p>
      <p>100% offline Android HUD featuring ELM327 Bluetooth RFCOMM reflection fallback, calibrated throttle &amp; ignition inference, and Foreground Service Room DB logging. Active <a href="https://github.com/sksalapur/MotoCortex/tree/revamp/v2-autonomous"><code>revamp/v2-autonomous</code></a> adds <strong>ISO-TP multi-frame DTC parsing</strong>, speed-density power/torque math, Android Auto <code>CarAppService</code>, UDP IMU lean telemetry, AGSL shaders &amp; 15+ unit test suites.</p>
      <p align="center">
        <img src="https://img.shields.io/badge/Kotlin_2.0+-7F52FF?logo=kotlin&logoColor=white" />
        <img src="https://img.shields.io/badge/OBD2_/_ISO--TP-FF4500" />
        <img src="https://img.shields.io/badge/Android_Auto-3DDC84?logo=androidauto&logoColor=white" />
        <img src="https://img.shields.io/badge/AGSL_/_Room_DB-34A853?logo=sqlite&logoColor=white" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3 align="center">📸 <a href="https://github.com/sksalapur/RoutePix">RoutePix</a></h3>
      <br />
      <p><strong>Unlimited Telegram Cloud Albums + On-Device AI Search</strong></p>
      <p>Zero-cost collaborative photo sharing using Telegram Bot API as cloud storage. Features WorkManager upload queues, <strong>AES-256-GCM encryption</strong>, and on-device ML Kit semantic image indexing across 13+ shipped releases.</p>
      <p align="center">
        <img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white" />
        <img src="https://img.shields.io/badge/Compose-4285F4?logo=jetpackcompose&logoColor=white" />
        <img src="https://img.shields.io/badge/AES--256--GCM-26A5E4?logo=telegram&logoColor=white" />
        <img src="https://img.shields.io/badge/ML_Kit-34A853?logo=google&logoColor=white" />
      </p>
    </td>
  </tr>
  <!-- ROW 3: AI / RAG / ML -->
  <tr>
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
    <td width="50%" valign="top">
      <h3 align="center">🛡️ <a href="https://github.com/sksalapur/ReviewTrust">ReviewTrust AI</a></h3>
      <br />
      <p><strong>Fake Review Detector Across 5 E-Commerce Platforms</strong></p>
      <p>6-stage AI/ML pipeline (TF-IDF + AdaBoost, VADER, LSA, burst &amp; reviewer profiling) outputting a 0&ndash;100 Trust Score with per-review <strong>LIME explainability</strong> via FastAPI, Docker, and Kotlin Compose.</p>
      <p align="center">
        <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" />
        <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" />
        <img src="https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white" />
        <img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white" />
      </p>
    </td>
  </tr>
  <!-- ROW 4: DATA ENGINEERING & FRAMEWORK MODS -->
  <tr>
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
    <td width="50%" valign="top">
      <h3 align="center">🎯 <a href="https://github.com/sksalapur/MIUI-Back-Gesture-Width">MIUI Back Gesture Width</a></h3>
      <br />
      <p><strong>LSPosed Input Pipeline Hook &amp; Custom APK Toolchain</strong></p>
      <p>Runtime Java hook into MIUI/HyperOS launcher (<code>com.miui.home</code>) customizing touch trigger zones, swipe thresholds, and flick sensitivity&mdash;compiled directly via a zero-Gradle Python (<code>aapt</code>/<code>d8</code>/<code>apksigner</code>) build pipeline.</p>
      <p align="center">
        <img src="https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white" />
        <img src="https://img.shields.io/badge/LSPosed_/_Xposed-FF416C" />
        <img src="https://img.shields.io/badge/Python_Build-3776AB?logo=python&logoColor=white" />
      </p>
    </td>
  </tr>
</table>

---

## 🧩 Open-Source Contributions & Additional Work

- 🖥️ **[iDroid](https://github.com/sksalapur/iDroid)** *(OSS Systems Contribution to [`tiann/iDroid`](https://github.com/tiann/iDroid))* — `C++` / `C` / `Go` / Metal patch ([commit `3e3aadf`](https://github.com/sksalapur/iDroid/commit/3e3aadfedc051d83aa2cd7e7655c350ed184bb61)) resolving Adreno 830 Metal-to-Vulkan GPU mode, Spotlight CPU spin, and IconServices `vm_copy` bounds.
- 🚌 **[NextStop](https://github.com/sksalapur/NextStop)** *(4★)* — Real-time school bus GPS tracking in Kotlin, Jetpack Compose, Dagger Hilt & Firebase (4s live updates, Haversine ETA, FCM proximity alerts, role-based Driver/Student/Admin UI).
- ✅ **[TaskSync](https://github.com/sksalapur/TaskSync)** *([Live App](https://tasksync-0711.web.app))* — Real-time collaborative workspace with pagination and workflow state transitions built in React 18, Vite, TailwindCSS & Firebase.
- 💤 **[MIUI-Home-DT2S](https://github.com/sksalapur/MIUI-Home-DT2S)** — Single-purpose Java LSPosed module enabling Double Tap to Sleep on empty launcher workspace areas.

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
