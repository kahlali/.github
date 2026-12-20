<p align="center"><img src="kahlali-logo.svg" width="120" alt="Kahlali"></p>

# Kahlali

Kahlali is based on the Android™ Open Source Project (AOSP) and is designed for single-purpose devices that run unattended. When an app crashes or hangs, Kahlali gets it running again automatically. It also comes with a web console and shows what the device has for AI.

> This is a trial preview: a container you run with Docker on a board ([RUBIK Pi 3](https://www.rubikpi.ai/) or [Raspberry Pi 5](https://www.raspberrypi.com/products/raspberry-pi-5/)), or try on an x86_64 Linux PC or a Mac. It is free to evaluate, but not for commercial use as is. For commercial customization, [contact us](https://github.com/kahlali/kahlali-container/blob/main/docs/details.md#working-with-us). The image is not open source, and it cannot show its screen on a connected display. See [Main limitations](https://github.com/kahlali/kahlali-container#main-limitations).

### Apps that stop are restarted automatically

Android was designed for devices with a person nearby: when your app crashes or is ended by the system, it is not guaranteed to come back on its own, and if it does not, someone has to open it. Your own watchdog that checks whether your app is running is an ordinary app, so Android can end it too; Kahlali builds the watchdog into the system, and the system starts it again if it stops ([how they differ](https://github.com/kahlali/kahlali-container/blob/main/docs/details.md#how-kahlali-differs-from-a-device-owner-you-write)). After a crash or an ANR (the app stops responding), Kahlali restarts your app whether or not the device is locked. When the system ends the app, for example to free memory, or it ends for any other unexpected reason, Kahlali by default restarts it only while the device is locked. Kahlali grants a managed app the runtime permissions it declares, so no one on site has to tap Allow (a Device Owner can do this too). You can manage several apps, with one in the foreground: by default the first in the managed list (**Apps › Managed app**; [how to change it](https://github.com/kahlali/kahlali-container/blob/main/docs/details.md#lock-mode)). The other managed apps run in the background and are supervised the same way: restarted after a crash or an ANR, and, when the system ends them, only while the device is locked. You can lock the device to them: people on site then cannot use the system screens to switch to another app or open Android settings, and unlocking requires signing in with the local admin account.

![Left: standard Android. When the app crashes or is ended by the system, it does not necessarily come back; if it does not, someone has to tap it. Your own watchdog can be ended too. Right: Kahlali. The supervisor in the system restarts the app. While locked, people can't use the system screens to switch to another app, and Home only opens a read-only console.](https://github.com/kahlali/kahlali-container/blob/main/docs/images/how-it-works.en.svg)

### A built-in web console

Open the console in a browser on your computer to see the device status and manage the device, without typing adb commands (adb is the command-line tool for Android devices). **Overview** shows the network, memory, storage, CPU and the managed app on one page. In **Apps › Managed app** you upload an APK and choose the apps Kahlali manages, and in **Apps › Lock & on-site access** you lock and unlock the device (while it is unlocked, **Apps › Managed app** also has a **Switch to lock mode** button). **Tools › App kill log** records every app the system ended, why, and the memory state at the time; **Tools › Activity log** records who changed what.

![The console's Overview page on a Raspberry Pi 5: one tile each for the network, temperature, memory, storage, managed app, uptime, CPU and system load](console-overview.en.png)

*The Overview page on a Raspberry Pi 5, set up as in the guide (2 CPUs and 1.5 GB of memory for the container).*

### Edge AI

**AI › Platform capability** in the console shows the AI hardware this device has: an NPU, a GPU and a CPU. In this community edition it shows only what it detects. The console's model check looks at a model's structure and does not run the model. The built-in sample app detects objects live from a USB camera.

**Running models with AI-chip acceleration in a product is offered only in the evaluation image and the integrated version.** Both are installed directly on the device and integrated together with the board maker's drivers. This community edition (container) only checks a model's structure, and apps run AI inference on the CPU; the board's GPU is not used for inference either. The sample app runs on the CPU too: on a Raspberry Pi 5 with 2 CPUs given to the container, it took about 23 ms per frame at the median (p50) (EfficientDet-Lite0, USB camera at 640×480, model inference only; [how we measured](https://github.com/kahlali/kahlali-container/blob/main/docs/details.md#measured-speed-in-the-container)). This is a CPU figure, not an accelerator figure. To ask about the evaluation image or the integrated version, see [Working with us](https://github.com/kahlali/kahlali-container/blob/main/docs/details.md#working-with-us).

![The sample app on a Raspberry Pi 5 (English interface): live detection from a USB camera, with a box labelled book 0.46 and a count of 1 book](camera-detect.png)

The FPS in the corner of the picture counts the frames shown per second through the whole loop: waiting for the camera, scaling, inference and drawing the boxes. That is why it is far lower than the inference time alone would allow.

Recordings of a locked device are in [What you see when the device is locked](https://github.com/kahlali/kahlali-container#what-you-see-when-the-device-is-locked).

Kahlali is in **preview**: we offer a free container image to evaluate it, plus open-source tools, an SDK and a sample app.

| Repository | What it is |
|---|---|
| [kahlali-container](https://github.com/kahlali/kahlali-container) | Start here. The Kahlali container image, the host check and how to run it |
| [kahlali-sdk](https://github.com/kahlali/kahlali-sdk) | What your app needs to talk to Kahlali on the device: API stubs, REST clients and a developer guide |
| [kahlali-sample](https://github.com/kahlali/kahlali-sample) | A small Android app that shows the platform from an app's point of view |
| [kahlali-porting-kit](https://github.com/kahlali/kahlali-porting-kit) | Turns a Python program from Linux into an Android app (APK) that Kahlali manages |

**Where it runs.** To evaluate on a board: as a container on a **RUBIK Pi 3** or a **Raspberry Pi 5**. To try it on a computer: an **x86_64 Linux PC** or a **Mac with Apple silicon**. Kahlali on boards is for demonstration and trial. There is no fixed update schedule. For use in a product that needs ongoing maintenance, write to **contact@kahlali.org** about working together. The preview shows nothing on a screen you connect (HDMI or DisplayPort). Its display is virtual, and you view it from a computer with scrcpy, a tool that shows an Android screen in a window. Details and current status: [Kahlali in detail](https://github.com/kahlali/kahlali-container/blob/main/docs/details.md#platforms).

**Help and working together.** Ask questions in [Discussions](https://github.com/kahlali/kahlali-container/discussions/categories/q-a), report bugs in the issues of the repository they concern, and send security reports privately as described in [SECURITY.md](https://github.com/kahlali/.github/blob/main/SECURITY.md). See also [CONTRIBUTING.md](https://github.com/kahlali/.github/blob/main/CONTRIBUTING.md) and the [Code of Conduct](https://github.com/kahlali/.github/blob/main/CODE_OF_CONDUCT.md). Hsin-Hsien Lee started Kahlali and maintains it. To work together, or for a commercial deployment license, write to **contact@kahlali.org**. We cannot promise a response time; see [SUPPORT.md](https://github.com/kahlali/.github/blob/main/SUPPORT.md). Device makers and distributors can start with [a short trial](https://github.com/kahlali/kahlali-container/blob/main/docs/quick-trial.md).

---

Kahlali 基於 Android™ 開放原始碼專案（AOSP），專為單一用途、無人值守的設備設計。應用程式崩潰或卡住時，Kahlali 會自動把它恢復運行；它也內建網頁主控台，並列出這台設備在 AI 上有什麼硬體可用。

> 這是用 Docker 執行的容器試用預覽版，可以免費評估，但不能直接商用；有商用客製需求，請[聯絡我們](https://github.com/kahlali/kahlali-container/blob/main/docs/details.zh-TW.md#合作)。它在板子上（[RUBIK Pi 3](https://www.rubikpi.ai/) 或 [Raspberry Pi 5](https://www.raspberrypi.com/products/raspberry-pi-5/)）跑，也可以在 x86_64 Linux 電腦或 Mac 上試用。映像不是開源的，也不能接實體螢幕。見[主要限制](https://github.com/kahlali/kahlali-container/blob/main/README.zh-TW.md#主要限制)。

### 應用程式停了會自動恢復運行

Android 原本是為旁邊有人的設備設計的：你的應用程式崩潰或被系統結束後，不保證會自己再開起來；沒有重開的話，要有人手動打開。你也許會自己寫一支看門狗，監看應用程式有沒有在執行，但它也是一般應用程式，一樣可能被 Android 結束；Kahlali 把看門狗做進系統裡，它停了也會由系統重新啟動（[差在哪](https://github.com/kahlali/kahlali-container/blob/main/docs/details.zh-TW.md#跟自己寫的-device-owner-差在哪)）。應用程式崩潰或沒有回應（ANR）時，不管設備有沒有鎖定，Kahlali 都會重新啟動它。被系統結束（例如為了騰出記憶體），或因為其他非預期的原因結束時，預設只有在鎖定時才會重新啟動。受管應用程式宣告的 Android 執行期權限，Kahlali 會直接授予，現場不用有人去按「允許」（Device Owner 本來就能這樣做）。你可以管好幾支應用程式，同一時間一支在前景，預設是受管清單（**應用 › 受管應用程式**）上的第一支（[怎麼改](https://github.com/kahlali/kahlali-container/blob/main/docs/details.zh-TW.md#鎖定模式)）。其他受管應用程式在背景執行，一樣受到監督：崩潰或 ANR 時重新啟動；被系統結束時，鎖定中才重新啟動。也可以把設備鎖定在這些應用程式上：鎖定後，現場的人無法從系統畫面切到別的應用程式，也打不開 Android 設定，要解除鎖定，必須用本機的 admin 帳號登入。

### 內建網頁主控台

在電腦的瀏覽器打開主控台，就能看設備狀態、管理設備，不用打 adb 指令（adb 是 Android 的命令列工具）。**總覽**一頁看得到網路、記憶體、儲存空間、CPU 和受管應用程式的狀態。在**應用 › 受管應用程式**上傳 APK、選要交給 Kahlali 管理的應用程式，在**應用 › 鎖定與現場存取**鎖定和解除（還沒鎖定時，**應用 › 受管應用程式**頁上也有**切到鎖定**按鈕）。**維運工具 › 殺程序紀錄**記下系統結束的每個應用程式、原因和當時的記憶體狀態；**維運工具 › 操作紀錄**記下誰改了什麼。

![Raspberry Pi 5 上的主控台總覽頁：網路、溫度、記憶體、儲存空間、受管應用程式、運行時間、CPU、系統負載各一格](console-overview.zh.png)

*Raspberry Pi 5 上的總覽頁，照教學的設定（容器分到 2 顆 CPU、1.5 GB 記憶體）。*

### 邊緣 AI

主控台的 **AI › 平台能力** 顯示這台設備有哪些 AI 硬體：NPU、GPU、CPU。在社群版裡，它只顯示偵測到什麼。主控台的模型檢查只看模型結構，不實際跑模型。內建的範例程式可以接 USB 相機即時偵測物件。

**在產品裡用 AI 晶片加速跑模型，只在直接裝在設備上的評估映像和整合版提供（和原廠驅動一起整合）；社群版（容器）只檢查模型結構，應用程式的 AI 推論用 CPU。** 板子的 GPU 也不用來推論。範例程式同樣用 CPU：在 Raspberry Pi 5 上、容器分到 2 顆 CPU 時，每張畫面的中位數（p50）約 23 毫秒（EfficientDet-Lite0、USB 相機 640×480、只算模型推論；[怎麼量的](https://github.com/kahlali/kahlali-container/blob/main/docs/details.zh-TW.md#容器裡實測的速度)）。這是 CPU 的數字，不是加速器的。想詢問評估映像或整合版，見[合作](https://github.com/kahlali/kahlali-container/blob/main/docs/details.zh-TW.md#合作)。

![Raspberry Pi 5 上的範例程式：USB 相機即時偵測（英文介面），框出 book 0.46，數到 1 本書](camera-detect.png)

畫面角落的 FPS 是整個流程每秒顯示幾張畫面，包括等相機、縮放、推論和畫框，所以比只看推論時間換算出來的少很多。

鎖定後的實際錄影見[鎖定之後的畫面](https://github.com/kahlali/kahlali-container/blob/main/README.zh-TW.md#鎖定之後的畫面)。

Kahlali 目前是**預覽版**：我們提供免費的容器映像讓你評估，另外還有開源的工具、SDK 和範例應用程式。請從 [kahlali-container](https://github.com/kahlali/kahlali-container/blob/main/README.zh-TW.md) 開始。

| repo | 是什麼 |
|---|---|
| [kahlali-container](https://github.com/kahlali/kahlali-container/blob/main/README.zh-TW.md) | 從這裡開始。Kahlali 容器映像、主機檢查與執行方式 |
| [kahlali-sdk](https://github.com/kahlali/kahlali-sdk/blob/main/README.zh-TW.md) | 你的應用程式在設備上跟 Kahlali 溝通要用的東西：API stub、REST 用戶端與開發者手冊 |
| [kahlali-sample](https://github.com/kahlali/kahlali-sample/blob/main/README.zh-TW.md) | 一支小小的 Android 應用程式，從應用程式的角度展示平台 |
| [kahlali-porting-kit](https://github.com/kahlali/kahlali-porting-kit/blob/main/README.zh-TW.md) | 把 Linux 上的 Python 程式轉成由 Kahlali 管理的 Android 應用程式（APK） |

**在哪裡跑。** 要在板子上評估，用 **RUBIK Pi 3** 或 **Raspberry Pi 5**（以容器執行）；要在電腦上試用，用 **x86_64 Linux 電腦**或 **Apple silicon 的 Mac**。板子上的 Kahlali 是展示與試用，沒有固定的更新時程。產品要用、需要持續維護的話，請寫信到 **contact@kahlali.org** 談合作。預覽版不會在接上的螢幕（HDMI、DisplayPort）顯示畫面。它的螢幕是虛擬的，你要從電腦用 scrcpy 看。細節與目前狀態見[詳細說明](https://github.com/kahlali/kahlali-container/blob/main/docs/details.zh-TW.md#平台)。

**合作與支援。** 問題請到 [Discussions](https://github.com/kahlali/kahlali-container/discussions/categories/q-a)，bug 開在相關 repo 的 issue，安全問題照 [SECURITY.zh-TW.md](https://github.com/kahlali/.github/blob/main/SECURITY.zh-TW.md) 私下通報；另見 [CONTRIBUTING.zh-TW.md](https://github.com/kahlali/.github/blob/main/CONTRIBUTING.zh-TW.md) 與[行為準則](https://github.com/kahlali/.github/blob/main/CODE_OF_CONDUCT.zh-TW.md)。Kahlali 由 Hsin-Hsien Lee 發起並維護。想合作，或需要商業部署授權，請寫信到 **contact@kahlali.org**。我們不保證回覆時間。支援方式見 [SUPPORT](https://github.com/kahlali/.github/blob/main/SUPPORT.zh-TW.md)。設備商與代理商可以先從[短試用](https://github.com/kahlali/kahlali-container/blob/main/docs/quick-trial.zh-TW.md)開始。

Kahlali 名稱與標誌不在程式碼授權範圍內，見 [Kahlali 品牌素材使用規範](https://github.com/kahlali/.github/blob/main/BRANDING.zh-TW.md)。Android 是 Google LLC 的商標。Raspberry Pi 是 Raspberry Pi Ltd 的商標。RUBIK Pi 是 Thundercomm 的商標。

The Kahlali name and logo are not covered by the code licenses; see the [Kahlali Brand Asset Policy](https://github.com/kahlali/.github/blob/main/BRANDING.md). Android is a trademark of Google LLC. Raspberry Pi is a trademark of Raspberry Pi Ltd. RUBIK Pi is a trademark of Thundercomm. Other names (Docker, GitHub …) belong to their owners. We use them only to identify the hardware and software Kahlali runs on or works with. No affiliation or endorsement is implied.
