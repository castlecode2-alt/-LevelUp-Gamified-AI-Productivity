# ⚔️ LevelUp: Gamified AI Productivity

Turn your To-Do list into an RPG adventure. **LevelUp** uses **Google AI** to transform boring tasks into epic quests and **Firebase Studio** to sync your progress across all your devices in real-time.

## 🎮 The Premise

Why just "check a box" when you can gain XP? Every task you complete earns you experience points, gold, and level-ups. Fail a deadline, and your character might just lose some HP.

## ✨ Key Features

* **AI Quest Architect:** Powered by **Google Gemini**, the app takes a vague goal (e.g., "Learn Python") and automatically breaks it down into a structured, leveled quest line.
* **Real-time Synchronization:** Built on **Firebase**, ensuring your HP and XP are updated instantly across web and mobile.
* **Dynamic Difficulty:** The AI adjusts your rewards based on the complexity and priority of the task.
* **Streaks & Boss Battles:** Complete daily habits to maintain "combos" and take down "Procrastination Bosses."
* **Leaderboards:** Compete with friends for the top spot on the global hero rankings.

## 🛠️ Tech Stack

* **Brain:** [Google AI (Gemini SDK)](https://ai.google.dev/) — Generates sub-tasks and motivational "Quest Text."
* **Backend:** [Firebase Studio](https://firebase.google.com/)
* **Firestore:** Real-time database for user stats, inventory, and tasks.
* **Auth:** Secure social login (Google/Email).
* **Cloud Functions:** To handle logic like daily resets and streak calculations.


* **Frontend:** [Your Framework, e.g., Flutter / React / Vue]
* **Styling:** [e.g., Tailwind CSS / Material UI]

## 🚀 Installation & Setup

1. **Clone the Repo:**
```bash
git clone https://github.com/your-username/levelup-productivity.git
cd levelup-productivity

```


2. **Install Dependencies:**
```bash
npm install

```


3. **Firebase Configuration:**
Create a `.env` file and add your Firebase and Google AI credentials:
```env
FIREBASE_API_KEY=your_key
GEMINI_API_KEY=your_google_ai_key

```


4. **Run the Game:**
```bash
npm run dev

```



## 🏆 Game Mechanics

| Action | Reward |
| --- | --- |
| Complete Task | +50 XP / +10 Gold |
| Finish AI Quest Line | +500 XP / Rare Item |
| Miss a Deadline | -10 HP |
| 7-Day Streak | "Productivity Paladin" Title |

## 🗺️ Roadmap

* [ ] **Guilds:** Team up with friends to complete shared "Raids."
* [ ] **AI Narrative:** Custom "DM" (Dungeon Master) voices for task reminders.
* [ ] **Avatar Shop:** Spend your earned gold on cosmetic upgrades.

---

**Stop procrastinating. Start adventuring.
