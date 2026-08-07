# Mobidesk

Wireless desktop mode client and docking system for Android devices.

Mobidesk turns your Android phone into a **true desktop-style extended display** using **wireless ADB + scrcpy**. It is designed to provide an ultra-low-cost, high-performance docking station experience for thin clients.

---

## 📥 Downloads & Executables

All pre-compiled executable files for the project are stored directly within the repository under the `Executables/` directory.

### 📱 Android
*   **Location**: [`Executables/Android/`](file:///Executables/Android)
*   **Files**:
    *   [`mobidesk.apk`](file:///Executables/Android/mobidesk.apk): Main Mobidesk docking companion app.
    *   [`DexController.apk`](file:///Executables/Android/DexController.apk): Desktop view launcher and input controller helper.
*   **How to Install**:
    1. Transfer the `.apk` files to your Android phone.
    2. Open a file manager on your phone and tap/double-click the `.apk` files to install them. (You may need to enable "Install from Unknown Sources" in your browser/file manager settings).

### 🐧 Raspberry Pi (Linux ARM64)
*   **Location**: [`Executables/Linux_RaspberryPi/`](file:///Executables/Linux_RaspberryPi)
*   **Files**:
    *   [`mobidesk.AppImage`](file:///Executables/Linux_RaspberryPi/mobidesk.AppImage): Self-contained executable package for Linux ARM64 systems.
*   **How to Run**:
    1. Copy the `.AppImage` file to your Raspberry Pi.
    2. Make the file executable. You can do this via GUI (Right-click -> Properties -> Permissions -> "Allow executing file as program") or via the terminal:
       ```bash
       chmod +x mobidesk.AppImage
       ```
    3. Double-click the file to launch, or run it from the terminal:
       ```bash
       ./mobidesk.AppImage
       ```

---

## 🛠️ What It Does

Mobidesk creates a high-performance **scrcpy virtual display** on your desktop host and streams it wirelessly to your Android device, orchestrating standard input, keyboard, mouse, and audio mirroring.

- Uses **scrcpy virtual display** rendering
- Works over high-speed **wireless ADB** connections
- Restructures the Android layout into a desktop-style workspace
- Runs securely without root access requirements

---

## ✨ Feature Highlights

- Wireless ADB connection  
- Virtual display via scrcpy  
- Desktop controller app (Windows & Linux ARM64)
- Separate Android helper apps  
- Low-latency desktop interaction  

---

## 📋 Prerequisites

- Android **11+**
- Phone and host machine on the **same Wi-Fi network**
- **Developer Options → Wireless Debugging** enabled
- Required helper files (packaged in the release):
  - `All helper/platform-tools/adb.exe`
  - `All helper/scrwin64/scrcpy.exe`
  - `All helper/AndroidDex.apk`
  - `All helper/DexController.apk`

---

## 🔄 End-to-End Flow (How It Works)

1. **Tool check**  
   Verifies `adb` and `scrcpy` binaries exist in the helper folder.  
   Source: [`lib/services/scrcpy_service.dart`](file:///lib/services/scrcpy_service.dart)

2. **ADB connection**  
   Connects using `adb connect <ip:port>` and validates the device.  
   Source: [`lib/services/scrcpy_service.dart`](file:///lib/services/scrcpy_service.dart)

3. **App prerequisites**   
   - Checks `com.example.androiddex` and `com.example.dexcontroller`
   - Shows install dialog with separate install buttons
   - Installs APKs from helper folder  
   Source: [`lib/screens/home_screen.dart`](file:///lib/screens/home_screen.dart)

4. **Accessibility enablement**  
   Enables required accessibility service via ADB.  
   Source: [`lib/services/scrcpy_service.dart`](file:///lib/services/scrcpy_service.dart)

5. **Start scrcpy session**  
   - scrcpy virtual display
   - Fullscreen mode
   - Auto-launches Android DEX app
   - Applies user-configured flags  
   Source: [`lib/screens/scrcpy_config.dart`](file:///lib/screens/scrcpy_config.dart)

---

## ⚙️ scrcpy Settings (Desktop App)

Open **Settings** from the title bar:

- **Max FPS**: `30 / 60 / 90 / 120` → `--max-fps=<value>`
- **Video codec**: `h264` / `h265` → `--video-codec=<value>`
- **Destroy content toggle** → `--no-vd-destroy-content`

Settings are saved using **Shared Preferences** and applied on session start.  

---

## 🌟 Credits

- [Mobidesk Team.](https://github.com/SudheendraSripada/College-project)
- [scrcpy](https://github.com/Genymobile/scrcpy)
- [Android Debug Bridge (ADB)](https://developer.android.com/tools/adb)
- [Flutter](https://flutter.dev/)
