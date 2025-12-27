# Field Ops Offline App

A mobile-first field operations application built with Expo (React Native) that supports **offline data capture**, **automatic sync**, and **alert acknowledgment** once connectivity is restored.

---

## 🔗 Live Artifact

- **Expo App (Expo Go / Mobile):**  
  https://expo.dev/accounts/vaibhav_gt650/projects/field-ops-offline/updates/f2e42696-6fb7-4648-905d-e491724d129e
> Open the link in a browser or scan it using the **Expo Go** app on Android/iOS.

---

## 📦 Tech Stack

- **Frontend:** Expo (React Native)
- **Local Storage:** Expo SQLite
- **Offline Handling:** Local persistence + sync queue
- **State Management:** React Context + Hooks
- **Backend:** REST API (configurable via IP/Port)
- **Sync Updates:** Expo EAS Update

---

## ▶️ How to Run

### Development (Local)

```bash
git clone https://github.com/<your-username>/field-ops-offline.git
cd field-ops-offline
npm install
npx expo start
