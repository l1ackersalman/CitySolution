# CitySolution

**CitySolution** is a civic-issue reporting and management Android application built with Java, Firebase, and TensorFlow Lite. It consists of two modules:

* **CitySolution_User** — Citizen-facing app for reporting civic problems (damaged roads, trash, flood, homeless people) with photo capture, AI-powered image classification, and location tagging.
* **CitySolution_Authority** — Authority/admin-facing app for viewing, searching, filtering, and managing reported issues with analytics graphs and QR-code features.

---

## 📱 Screenshots / APKs

Pre-built debug APKs are included:

| Module | APK Path |
|--------|----------|
| Authority | `apk/authority/app-debug.apk` |
| User | `apk/user/app-debug.apk` |

---

## 🏗️ Project Structure

```
CitySolution/
├── apk/
│   ├── authority/app-debug.apk
│   └── user/app-debug.apk
├── CitySolution_Authority/      # Authority/Admin module (package: com.example.safecity)
│   ├── app/
│   │   └── src/main/
│   │       ├── java/com/example/safecity/
│   │       │   ├── MainActivity.java          # Splash screen
│   │       │   ├── LoginActivity.java         # Authority login
│   │       │   ├── SignUpActivity.java        # Authority registration
│   │       │   ├── Authority.java             # Issue list with search & filter
│   │       │   ├── AuthAddActivity.java       # Add new authority
│   │       │   ├── AuthDetails.java           # Authority details view
│   │       │   ├── ProblemActivity1/2.java    # Problem browsing
│   │       │   ├── ProblemDetailsActivity/2.java
│   │       │   ├── CategoryActivity/2.java    # Category browsing
│   │       │   ├── CityActivity.java          # City selection
│   │       │   ├── CityNameActivity.java      # City name entry
│   │       │   ├── NewActivity.java
│   │       │   ├── AdminActivity.java         # Admin panel
│   │       │   ├── Profile.java               # Profile management
│   │       │   ├── GraphActivity1/2/3.java    # Analytics graphs
│   │       │   ├── QRCodeActivity.java        # QR code scanner/generator
│   │       │   ├── ForgotPasswordActivity.java
│   │       │   └── EmailVerificationActivity.java
│   │       └── res/                           # Layouts, drawables, values, fonts
│   ├── build.gradle
│   ├── settings.gradle
│   ├── gradle.properties
│   ├── gradlew / gradlew.bat
│   └── google-services.json
├── CitySolution_User/           # Citizen/User module (package: com.example.usersafecity)
│   ├── app/
│   │   └── src/main/
│   │       ├── java/com/example/usersafecity/
│   │       │   ├── MainActivity.java          # Splash screen
│   │       │   ├── LoginActivity.java         # Citizen login
│   │       │   ├── SignUpActivity.java        # Citizen registration
│   │       │   ├── GetOtpActivity.java        # OTP verification (send)
│   │       │   ├── SendOtpActivity.java       # OTP verification (receive)
│   │       │   ├── EmailVerificationActivity.java
│   │       │   ├── ForgotPasswordActivity.java
│   │       │   ├── UploadActivity.java        # Photo upload + ML classification
│   │       │   ├── LocationActivity.java      # Location tagging for reports
│   │       │   ├── HistoryActivity.java       # View past reports
│   │       │   ├── DetailHistoryActivity.java
│   │       │   ├── ProfileActivity.java       # Profile management
│   │       │   ├── NotificationActivity.java  # Notifications
│   │       │   ├── SettingsActivity.java      # App settings (language, etc.)
│   │       │   ├── AboutActivity.java         # About screen
│   │       │   ├── SelfGraphActivity.java     # Personal analytics
│   │       │   ├── GraphActivity1/2.java      # Graphs
│   │       │   ├── InternetConnectionChecker.java
│   │       │   └── ml/Model.java              # TensorFlow Lite model wrapper
│   │       ├── ml/model.tflite                # Image classification model
│   │       └── res/                           # Layouts, drawables, values, fonts
│   ├── build.gradle
│   ├── settings.gradle
│   ├── gradle.properties
│   ├── gradlew / gradlew.bat
│   └── google-services.json
└── README.md
```

---

## ✨ Features

### Citizen Module (CitySolution_User)
* **Authentication** — Sign up, login, email verification, OTP-based phone verification, password reset.
* **Issue Reporting** — Capture a photo (camera) or select from gallery; upload with AI classification.
* **AI Image Classification** — TensorFlow Lite model classifies images into four categories:
  * Damaged_Road
  * Trash
  * Flood
  * Homeless_people
* **Location Tagging** — Attach GPS location to each report.
* **Report History** — View past submissions with details.
* **Profile & Settings** — Manage profile, change app language (English / Bangla), notifications.
* **Graphs** — View personal usage/activity graphs.

### Authority Module (CitySolution_Authority)
* **Authentication** — Authority sign up, login, email verification, forgot password.
* **Issue Dashboard** — View all reported civic issues in a scrollable list.
* **Search & Filter** — Search by keyword; sort/filter by name or address (ascending/descending).
* **Authority Management** — Add and view authority personnel details.
* **Analytics** — GraphActivity1/2/3 for visualizing report trends.
* **QR Code** — QRCodeActivity for scanning/generating QR codes.
* **Profile** — Manage authority profile.

### Shared / Technical
* **Backend** — Firebase Authentication + Firebase Realtime Database.
* **ML** — TensorFlow Lite (`model.tflite`) for on-device image classification.
* **Permissions** — Camera, location (coarse/fine), internet, Wi-Fi state, SMS (send/read/receive for OTP), external storage.
* **Min SDK** — Target API 31 (Android 12).

---

## 🛠️ Technologies

| Layer | Technology |
|-------|------------|
| Language | Java |
| UI | Android XML layouts, Material Design (Toolbar, DrawerLayout, NavigationView, RecyclerView) |
| Backend | Firebase Authentication, Firebase Realtime Database |
| ML | TensorFlow Lite (`model.tflite`) |
| Build | Gradle (Android Gradle Plugin 7.3.0), Google Services 4.3.x |
| Images | Camera (`MediaStore.ACTION_IMAGE_CAPTURE`), Gallery (`ACTION_PICK`), ThumbnailUtils |

---

## 🚀 Getting Started

### Prerequisites
* Android Studio (latest stable)
* JDK 11 or 17
* A Firebase project with Authentication and Realtime Database enabled
* `google-services.json` for each module (already present in `app/` folders)

### Build & Run
1. Open the project folder `CitySolution` in Android Studio.
2. Choose the module you want to run:
   * `CitySolution_User` — citizen app
   * `CitySolution_Authority` — authority app
3. Sync Gradle dependencies.
4. Connect an Android device or start an emulator (API 21+).
5. Click **Run** ▶️ to install and launch.

### APK Installation
Debug APKs are ready to install:
```
adb install apk/user/app-debug.apk          # Citizen app
adb install apk/authority/app-debug.apk     # Authority app
```

---

## 🔐 Permissions

| Module | Permission | Purpose |
|--------|-----------|---------|
| Both | `INTERNET` | Firebase / network access |
| Both | `ACCESS_COARSE_LOCATION`, `ACCESS_FINE_LOCATION` | GPS tagging for reports |
| Both | `CAMERA` | Photo capture for issue reporting |
| Both | `CHANGE_WIFI_STATE`, `ACCESS_WIFI_STATE`, `CHANGE_WIFI_MULTICAST_STATE` | Wi-Fi state checks |
| User | `SEND_SMS`, `READ_SMS`, `RECEIVE_SMS` | OTP-based phone verification |
| Both | `WRITE_EXTERNAL_STORAGE` | Save captured images |

---

## 📊 Image Classification Classes

The TensorFlow Lite model (`app/src/main/ml/model.tflite`) in the User module classifies uploaded images into:

1. **Damaged_Road** — potholes, broken pavement
2. **Trash** — garbage, litter
3. **Flood** — waterlogging, flooding
4. **Homeless_people** — persons needing assistance

---

## 🔑 Firebase Configuration

Each module includes its own `google-services.json` under `app/`. If you need to reconfigure:

1. Create a project at [Firebase Console](https://console.firebase.google.com/).
2. Enable **Authentication** (Email/Password, Phone) and **Realtime Database**.
3. Download `google-services.json` and place it in each module's `app/` directory.
4. Sync the project in Android Studio.

Database structure (Realtime Database):
```
/AuthorityInfo          # Authority module — registered authorities
/userReports            # User module — submitted civic reports
```

---

## 👤 Author

**l1ackersalman**  
Email: tasinchy12@gmail.com

---

## 📄 License

This project is provided as-is. See the repository for any applicable license information.