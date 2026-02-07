# SplitPay 📱💸

**SplitPay** is an iOS application designed to solve the awkwardness and inefficiency of shared expenses. It combines expense tracking with instant settlement using India's UPI ecosystem, replacing messy spreadsheets and awkward reminders with a seamless mobile experience.

---

## 📸 App Snapshots

### Authentication & Onboarding
<img src="https://github.com/aayush14280/SplitPay/blob/d5abdaaeaf37aee2b79925ce13da4d0b6a29e578/SplitPay(Auth).png?raw=true" width="300" />

### Main Dashboard & Activity
<img src="https://github.com/aayush14280/SplitPay/blob/d5abdaaeaf37aee2b79925ce13da4d0b6a29e578/SplitPay(Main).png?raw=true" width="300" />

---

## 🛠 Project Info & Tech Stack

### System Requirements
* **Platform:** iOS (Swift 6.2)
* **Framework:** UIKit
* **Architecture:** MVC (Model-View-Controller)

### Key Dependencies
The application uses a strict separation of concerns with the following integrations:

| Component | Technology Used | Purpose |
| :--- | :--- | :--- |
| **Database** | Firebase Firestore | Real-time cloud database for storing users, groups, and expenses. |
| **Auth** | Firebase Auth | Secure login, sign-up, and session management. |
| **Payments** | Razorpay SDK | Integrated for UPI settlement to clear balances directly within the app. |
| **Dependency Manager** | SPM / CocoaPods | Managing external libraries. |

---

## 🚀 Key Features

* **Advanced Split Options:** Capability to split bills by percentage, exact amounts, or shares.
* **Real-time Tracking:** Instantly track who owes whom without manual calculations.
* **UPI Integration:** Powered by **Razorpay** to facilitate secure settlements and deep linking with apps like Google Pay and PhonePe.
* **Group Expenses:** Create groups to manage collective bills (rent, trips, meals).
* **Smart Notifications:** Automated notifications when money is requested or a bill is added.
* **Visual Clarity:** Dashboard indicates financial standing ("You Owe" vs "Owed to you") at a glance.

---

## 🔮 Future Scope

* **Smart Receipt Scanning (OCR):** Scan physical bills to automatically detect items and prices.
* **Recurring Payments:** Support for monthly bills like rent or subscriptions.
* **AI Analytics:** Spending insights to help users manage their budgets better.
