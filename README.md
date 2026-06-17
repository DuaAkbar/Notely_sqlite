# 📝 Notely

A clean and aesthetic Flutter notes app with local SQLite storage, authentication, and a built-in countries explorer — built as part of the **Qwetrum Technologies Flutter Internship (June 2026 Cohort)**.

---

## ✨ Features

- 🔐 **Login & Registration** with form validation and SharedPreferences
- 📋 **Full CRUD** — Create, Read, Update, Delete notes
- 🎨 **Color-coded notes** with a scrollable pastel color picker
- 🔍 **Real-time search** by title or content
- 📱 **Grid / List view toggle**
- 🌍 **Countries Explorer** — search any country and find its capital via REST API
- 💾 **Local storage** using SQLite (sqflite)
- ⚡ **GetX** for state management and navigation

---

### 🔐 Auth Screens
| Login | Sign Up | Login Error |
|-------|---------|-------------|
| ![Login](Login.png) | ![Sign Up](SignUp%20Page.png) | ![Error](Error%20On%20Login.png) |

### 🏠 Home & Notes
| Home (List View) | Home (Grid View) | Search |
|-----------------|-----------------|--------|
| ![Home](HomeScreen.png) | ![Grid](Grid-List%20Toggle.png) | ![Search](Search%20Functionality.png) |

### 📝 Note Screens
| Add Note | Edit Note | Note Detail |
|----------|-----------|-------------|
| ![Add](AddNotes.png) | ![Edit](EditScreen.png) | ![Detail](NotesScreen.png) |

### 🌍 Countries Explorer
| All Countries | Search |
|--------------|--------|
| ![Countries](Countries%20Screen.png) | ![Search](Countries%20Search.png) |

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| **Flutter** | UI Framework |
| **Dart** | Language |
| **GetX** | State Management & Navigation |
| **sqflite** | Local SQLite Database |
| **SharedPreferences** | Auth persistence |
| **http** | REST API (Countries) |
| **intl** | Date formatting |
| **Nunito & Dancing Script** | Custom fonts |

---

## 📦 Packages Used

```yaml
get: ^4.6.6
sqflite: ^2.3.3
shared_preferences: ^2.3.4
http: ^1.6.0
intl: ^0.19.0
form_validator: ^2.1.1
path: ^1.9.0
```

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/DuaAkbar/Notely_sqlite.git

# Navigate to project
cd Notely_sqlite

# Install dependencies
flutter pub get

# Run the app
flutter run
```

---

## 📁 Project Structure

```
lib/
├── Controllers/        # GetX controllers
├── models/             # Data models
├── services/           # Database & navigation services
├── views/              # All screens
├── utils/              # Colors, helpers
└── theme/              # App theme
```

---

## 👩‍💻 Built By

**Dua Akbar** — Flutter Intern @ [Qwetrum Technologies](https://www.linkedin.com/company/qwetrum-technologies) · June 2026 Cohort

---

> ⭐ This is the **local database version** of Notely. A Firebase version is in progress.
