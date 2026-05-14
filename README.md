# 💸 Smart Expense Tracker

An Android app to track daily expenses with category-wise breakdowns, visual charts, and a clean intuitive UI.

---

## 🚀 Features

- Add, view, and delete expenses by category
- Visual charts showing spending breakdown (MPAndroidChart)
- Local data storage using Gson (JSON serialization)
- Multiple screens with smooth navigation
- MVVM architecture with ViewModel & LiveData
- Clean, responsive UI with Material Design

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Kotlin | Core language |
| Android Studio | Development environment |
| MVVM Architecture | ViewModel + LiveData |
| Navigation Component | Multi-screen navigation |
| MPAndroidChart | Expense charts & graphs |
| Gson | Local data persistence |
| RecyclerView | Expense list display |
| Material Design | UI components |

---

## 📁 Project Structure

```
ExpenseTrackerApp/
│
├── app/src/main/java/com.example.expensetrackerapp/
│   ├── MainActivity.kt
│   ├── fragments/         # UI screens
│   ├── viewmodel/         # ViewModel classes
│   ├── model/             # Data models
│   └── adapter/           # RecyclerView adapters
│
├── app/src/main/res/
│   ├── layout/            # XML UI layouts
│   └── navigation/        # Navigation graph
│
└── README.md
```

---

## ⚙️ How to Run

1. Clone the repository
```bash
git clone https://github.com/Arnav979/smart-expense-tracker.git
```
2. Open in **Android Studio**
3. Let Gradle sync complete
4. Run on an emulator or physical Android device (min SDK 24)



## 🔮 Future Plans

- Firebase integration for cloud sync and multi-device support
- Firebase Authentication for user login
- Budget limits and overspending alerts
- Export expenses as PDF or CSV

---

## 👥 Team

Built as a team project at RV University, Bangalore.  
**Role:** Team Lead

---

