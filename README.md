# 📂 FileFlow Finale

**FileFlow Finale** is a modern and intuitive Flutter-based app for transferring files and APKs between devices with ease. Designed for speed, simplicity, and reliability, it supports both send and receive modes, features intelligent animations, and allows for quick save automation.

> 🔗 GitHub Repository: [LahiruZaM/Fileflow_finale](https://github.com/LahiruZaM/Fileflow_finale)

---

## 🚀 Features

- 📤 **Send Files & APKs** – Easily select and share files or apps with others.
- 📥 **Receive Files** – View alias, local IPs, and port. Enable Quick Save or history tracking.
- 🧠 **Quick Save Modes** – Automatically save incoming files or only from favorite devices.
- 🖼️ **Animated UI** – Initial fade transitions, rotating logo animation, and responsive layout.
- 📊 **Advanced Info Panel** – View current alias, IP addresses, and network port.
- 📜 **Receive History** – View your file receive history.
- 📱 **Device App Picker** – List and share installed apps.

---

## 🛠️ Built With

- **Flutter** – Modern UI framework for cross-platform development
- **Refena** – Reactive state management
- **Routerino** – Lightweight routing solution
- **device_apps** – To access and share installed APKs
- **Custom Widgets** – For responsive lists, transitions, and UI polish

---

## 📦 Installation

### Clone the Repository

```bash
git clone https://github.com/LahiruZaM/Fileflow_finale.git
cd Fileflow_finale
```

### Install Dependencies

```bash
flutter pub get
```

### Run the App

```bash
flutter run
```

---

## ⚙️ Android Permissions

Ensure these permissions are included in your `AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

> 🛑 On Android 11+ you may also need to handle scoped storage or request `MANAGE_EXTERNAL_STORAGE`.

---

## 💡 Folder Structure

```bash
lib/
├── pages/              # Screens like APK picker, home, receive history
├── provider/           # State management with Refena
├── util/               # Helper functions and converters
├── widget/             # Reusable UI components
├── main.dart           # App entry point
```

---

