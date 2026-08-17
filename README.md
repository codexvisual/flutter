# # 🦋 FLUTTER MASTER GUIDE
## 🚀 Beginner → Advanced → Professional Mobile App Development Roadmap

<div align="center">

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Android](https://img.shields.io/badge/Android-34A853?style=for-the-badge&logo=android&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-000000?style=for-the-badge&logo=ios&logoColor=white)

### 📱 Build Android • iOS • Web • Windows • macOS • Linux From One Codebase

</div>

---

# 📖 What is Flutter?

### 🇺🇸 English

Flutter is Google's open-source UI framework used to build beautiful, fast, and cross-platform applications from a single codebase.

### 🇧🇩 বাংলা

Flutter হলো Google-এর তৈরি Cross Platform UI Framework যার মাধ্যমে একটি কোডবেস ব্যবহার করে Android, iOS, Web, Windows, macOS এবং Linux Application তৈরি করা যায়।

---

# 🎯 Why Flutter?

✅ Single Codebase

✅ Native Performance

✅ Hot Reload

✅ Beautiful UI

✅ Fast Development

✅ Strong Community

✅ High Salary Job Market

✅ Startup Friendly

---

# 🛠️ REQUIRED SOFTWARE

| Software | Purpose |
|----------|----------|
| Flutter SDK | Flutter Development |
| Dart SDK | Programming Language |
| Android Studio | Android Emulator |
| VS Code | Coding |
| Git | Version Control |
| Firebase CLI | Backend Integration |

---

# ⚙️ INSTALLATION

## Check Flutter Installation

```bash
flutter doctor
```

---

## Flutter Version

```bash
flutter --version
```

---

## Upgrade Flutter

```bash
flutter upgrade
```

---

## Available Devices

```bash
flutter devices
```

---

## Connected Device Check

```bash
adb devices
```

---

# 🚀 CREATE PROJECT

## New Project

```bash
flutter create my_app
```

---

## Open Folder

```bash
cd my_app
```

---

## Run Application

```bash
flutter run
```

---

## Run Specific Device

```bash
flutter run -d chrome
```

---

## Hot Restart

```bash
R
```

---

## Hot Reload

```bash
r
```

---

# 📁 PROFESSIONAL FOLDER STRUCTURE

```text
lib/
│
├── core/
│   ├── constants/
│   ├── themes/
│   ├── services/
│   ├── network/
│   └── utils/
│
├── features/
│   ├── auth/
│   ├── home/
│   ├── profile/
│   └── settings/
│
├── widgets/
├── routes/
├── models/
├── providers/
├── repositories/
│
└── main.dart
```

---

# 🟢 BEGINNER LEVEL

## Hello World

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: Center(
          child: Text("Hello Flutter"),
        ),
      ),
    );
  }
}
```

---

# 📦 MOST USED WIDGETS

## Text

```dart
Text("Hello Flutter")
```

---

## Button

```dart
ElevatedButton(
  onPressed: () {},
  child: Text("Click"),
)
```

---

## Container

```dart
Container(
  padding: EdgeInsets.all(20),
)
```

---

## Image

```dart
Image.network(url)
```

---

## Card

```dart
Card(
  child: Text("Card Widget")
)
```

---

## ListTile

```dart
ListTile(
  title: Text("User Name"),
)
```

---

# 📐 LAYOUT SYSTEM

## Column

```dart
Column(
 children:[]
)
```

---

## Row

```dart
Row(
 children:[]
)
```

---

## Stack

```dart
Stack(
 children:[]
)
```

---

## Expanded

```dart
Expanded(
 child: Container()
)
```

---

# 🔄 NAVIGATION

## Navigate Page

```dart
Navigator.push(
 context,
 MaterialPageRoute(
 builder: (_) => HomePage(),
 ),
);
```

---

## Back Page

```dart
Navigator.pop(context);
```

---

# 🟡 INTERMEDIATE LEVEL

# 📝 FORMS

```dart
TextFormField(
 decoration: InputDecoration(
   labelText: "Name",
 ),
)
```

---

# ✅ VALIDATION

```dart
validator: (value){
 if(value!.isEmpty){
   return "Required";
 }
 return null;
}
```

---

# 📋 LISTVIEW

```dart
ListView.builder(
 itemCount: items.length,
 itemBuilder:(context,index){
   return Text(items[index]);
 }
)
```

---

# 🌐 REST API

## Install HTTP Package

```bash
flutter pub add http
```

---

## GET Request

```dart
final response =
await http.get(
 Uri.parse(url)
);
```

---

## JSON Decode

```dart
jsonDecode(response.body);
```

---

# 💾 LOCAL STORAGE

## Shared Preferences

```bash
flutter pub add shared_preferences
```

---

```dart
prefs.setString(
 "name",
 "Rahat"
);
```

---

# 🧠 STATE MANAGEMENT

# Provider

Install

```bash
flutter pub add provider
```

---

# Riverpod

Install

```bash
flutter pub add flutter_riverpod
```

---

# Bloc

Install

```bash
flutter pub add flutter_bloc
```

---

# GetX

Install

```bash
flutter pub add get
```

---

# 🟠 ADVANCED LEVEL

# 🔥 FIREBASE

Install Firebase CLI

```bash
dart pub global activate flutterfire_cli
```

---

Configure Project

```bash
flutterfire configure
```

---

Packages

```bash
flutter pub add firebase_core
flutter pub add firebase_auth
flutter pub add cloud_firestore
flutter pub add firebase_storage
```

---

# 🔐 AUTHENTICATION

Supported Methods

- Email & Password
- Google Login
- Facebook Login
- OTP Login
- Apple Login

---

# 🗄️ DATABASE

## SQLite

```bash
flutter pub add sqflite
```

---

## Hive

```bash
flutter pub add hive
```

---

## Isar

```bash
flutter pub add isar
```

---

# 💉 DEPENDENCY INJECTION

```bash
flutter pub add get_it
```

---

# 🏗️ CLEAN ARCHITECTURE

```text
Presentation
      ↓
Domain
      ↓
Data
```

Folder Structure

```text
features/
│
├── data/
├── domain/
└── presentation/
```

---

# 🔴 EXPERT LEVEL

# API ARCHITECTURE

```text
UI
 ↓
State Management
 ↓
Repository
 ↓
API Service
 ↓
Backend
 ↓
Database
```

---

# CI/CD BUILD COMMANDS

## Android APK

```bash
flutter build apk
```

---

## Android App Bundle

```bash
flutter build appbundle
```

---

## iOS

```bash
flutter build ios
```

---

## Web

```bash
flutter build web
```

---

## Windows

```bash
flutter build windows
```

---

## Linux

```bash
flutter build linux
```

---

# 🧹 IMPORTANT COMMANDS

## Clean Project

```bash
flutter clean
```

---

## Get Dependencies

```bash
flutter pub get
```

---

## Upgrade Dependencies

```bash
flutter pub upgrade
```

---

## Analyze Code

```bash
flutter analyze
```

---

## Run Tests

```bash
flutter test
```

---

## Build Release APK

```bash
flutter build apk --release
```

---

# 📦 MOST IMPORTANT PACKAGES

## Networking

```bash
http
dio
retrofit
```

---

## State Management

```bash
provider
riverpod
flutter_bloc
get
```

---

## Database

```bash
sqflite
hive
isar
```

---

## UI

```bash
lottie
cached_network_image
flutter_screenutil
```

---

## Firebase

```bash
firebase_core
firebase_auth
cloud_firestore
firebase_storage
```

---

# 🏗️ REAL PROJECT IDEAS

## Beginner

- Calculator App
- Notes App
- ToDo App
- Weather App

---

## Intermediate

- Expense Tracker
- Quiz App
- Blog App
- Chat App

---

## Advanced

- Food Delivery App
- E-Commerce App
- ERP Mobile App
- CRM Application
- Ride Sharing App
- Learning Management System

---

# 🧠 LEARNING ROADMAP

## Month 1

✅ Dart Basics

✅ Widgets

✅ Layout

✅ Navigation

---

## Month 2

✅ Forms

✅ API Integration

✅ State Management

---

## Month 3

✅ Firebase

✅ Authentication

✅ Local Database

---

## Month 4+

✅ Clean Architecture

✅ Testing

✅ CI/CD

✅ Production Deployment

---

# 💡 PROFESSIONAL TIPS

✔ Learn Dart deeply first

✔ Master StatelessWidget & StatefulWidget

✔ Practice REST API integration

✔ Learn Provider or Riverpod

✔ Follow Clean Architecture

✔ Use Git & GitHub daily

✔ Write reusable widgets

✔ Optimize app performance

✔ Secure API keys

✔ Build real projects

---

# 🔥 BEST BACKEND FOR FLUTTER

- PHP Laravel API
- Node.js + Express API
- Django REST API
- ASP.NET Core API
- Firebase Backend

---

# 👨‍💻 Developer

### Md. Moklasur Rahman Rahat

🚀 Full Stack Developer

📱 Flutter Mobile App Developer

⚡ API Integration Specialist

☁️ SaaS & ERP Solution Builder

GitHub: codexvisual

---

## ⭐ Support

If this repository helps you learn Flutter, don't forget to give it a **Star ⭐**

Happy Coding 🚀

---

## Installation

### Prerequisites
- [Git](https://git-scm.com/)
- The appropriate runtime/toolchain for this project

### Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/codexvisual/flutter.git
   cd flutter
   ```
2. Follow the project-specific setup (dependencies, environment variables, database, etc.).
3. Build and run the project using its standard commands.
