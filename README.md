# 🎮 ZiltrionX-VGC

**ZiltrionX-VGC (Virtual Game Controller)** is a Windows application that allows you to use your Android smartphone as a wireless game controller for PC games.

The application consists of two parts: the Android mobile app and the Windows server. Your phone sends controller inputs over your local Wi-Fi network, while the PC server translates them into virtual game controller inputs.

---

## ✨ Features

- 📱 **Virtual Game Controller:** Use your smartphone as a wireless controller for PC games.
- 🎮 **Game Compatibility:** Emulates an Xbox 360-compatible virtual controller through ViGEmBus.
- 🎯 **Gyro Aiming:** Use your phone's gyroscope to control the in-game camera.
- 🚗 **Gyro Steering:** Tilt your phone like a steering wheel to control vehicles.
- 📳 **Haptic Feedback (Rumble):** Receive vibration feedback on your phone when supported by the application.
- 🖐️ **Smart Touch Buttons:** Custom touch handling helps prevent accidental button releases when your finger moves slightly.
- ⚙️ **Built-in Settings:** Configure the PC IP address and adjust application settings directly from the mobile app.
- 🖥️ **Windows GUI:** A dedicated desktop interface for managing the server.
- 🛠️ **Debug Console:** Monitor incoming controller data and troubleshoot connection problems.
- 🌐 **Wireless Connection:** Communicates over your local Wi-Fi network using UDP.

---

## 🛠️ Installation & Setup

GitHub provides the downloadable files but does not install them automatically. Follow these steps to get started.

### Step 1: Download the Files

Open the **Releases** section of the GitHub repository.

Download:
- `ZiltrionX-VGC_SERVER.exe` – Windows server application.
- `MobileController.apk` – Android application.
- `ViGEmBusSetup_x64.exe` – Required virtual controller driver.

### Step 2: Install ViGEmBus

1. Open the downloaded `ViGEmBusSetup_x64.exe` file.
2. Follow the installation instructions.
3. Restart your PC if required by the installer.

**Important:** The ViGEmBus driver is required for virtual controller emulation.

### Step 3: Start the Windows Server

1. Open `ZiltrionX-VGC_SERVER.exe`.
2. If Windows Firewall asks for permission, allow the application to communicate on your private network.
3. The ZiltrionX-VGC graphical interface should appear.
4. Start the server using the server control in the application.

Keep the application running while using your phone as a controller.

### Step 4: Install the Android App

1. Transfer or download `MobileController.apk` to your phone.
2. Open the APK file.
3. If Android blocks the installation, allow your browser or file manager to install unknown apps.
4. Complete the installation and open the application.

### Step 5: Configure the Connection

Your phone and PC must be connected to the same local Wi-Fi network.

**Find your PC's IP address:**

1. Open Command Prompt on your PC.
2. Enter `ipconfig`.
3. Find the **IPv4 Address** under your active network adapter.

Example: `192.168.0.104`

**Configure the mobile app:**

1. Open the settings menu in the MobileController app.
2. Enter your PC's IPv4 address in the **PC IP Address** field.
3. Save the settings.
4. Return to the main controller screen.

The server uses UDP port `5000`.

### Step 6: Connect and Test

1. Make sure the ZiltrionX-VGC server is running.
2. Enable the Debug Console in the Windows application if you want to monitor incoming data.
3. Use the buttons or analog controls on your phone.
4. Incoming controller data should appear in the Debug Console.

If the data appears correctly, the connection is working!

You can now use your smartphone as a wireless PC game controller.

---

## ⚖️ Intellectual Property & Licensing

ZiltrionX-VGC is a closed-source project.

The compiled software (EXE and APK) is free to download and use. However, the source code, including the Python and Kotlin files, is not publicly distributed.

Reverse-engineering, unauthorized copying, redistribution, or modification of the software is prohibited.

If you discover a bug or have a suggestion, please contact me.

---

## 💡 Future Development

ZiltrionX-VGC aims to provide a free, customizable, and modern alternative to traditional physical controllers.

The project may receive additional features and improvements in future releases, based on testing and community feedback.

---

## 🤝 Share

If you enjoy using ZiltrionX-VGC, feel free to share it with your friends and the gaming community!

Your feedback and support help improve the project.

---

## 📬 Contact & Suggestions

**Contact:** [ziltrionx.dev@gmail.com](mailto:ziltrionx.dev@gmail.com)

Have an idea for a new feature? Found a bug, or simply want to share your experience?

Open a new **Issue** on GitHub or contact me directly.

All constructive feedback is appreciated!

---

## 🤖 AI Assistance Notice

AI tools were used to assist with parts of the development process, including coding, troubleshooting, and documentation. The project concept, direction, decisions, and final implementation are managed by the developer.
