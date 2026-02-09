# IQ Sprint 🧠⚡
**Mobile-First IQ Puzzle Game – Project Case Study**

IQ Sprint is a fast-paced mobile IQ game designed to test pattern recognition,
logical reasoning, quick math, and short-term memory under time pressure.

This repository documents the **product design, game logic, scoring system,
and UX decisions** behind the app.

---

## 🎮 Core Gameplay
- 10 questions per level
- 4 question types:
  1. Pattern / Sequence
  2. Quick Math
  3. Logic (Odd one out)
  4. Memory (items shown for 3 seconds)
- 4 multiple-choice options
- Timer per question

---

## ⏱ Difficulty Levels
| Level  | Time / Question | Characteristics |
|------|----------------|----------------|
| Easy | 20s | Simple patterns & math |
| Medium | 15s | Mixed logic & patterns |
| Hard | 10s | Tricky patterns & memory |

---

## 🧮 Scoring System
- +10 → Correct answer
- -2 → Wrong answer
- +5 → Bonus if answered within first 5 seconds
- 0 → Timeout

**Badges**
- 🏎 Fast Thinker → Multiple fast answers
- ⭐ Perfect Round → All correct in a level

---

## 🔓 Progression System
- Level contains 10 questions
- Next level unlocks if score ≥ 70%
- High scores and streaks tracked per difficulty

---

## 🗂 Data Management
- Question bank stored locally in JSON
- User progress tracked per difficulty level
- Best score and streak saved locally

---

## 🧠 Tech & Tools
- Base44 (AI-assisted app builder)
- Local JSON storage
- Mobile-first UI design
- Focus on game logic and UX flow

---

## 📸 Screenshots
| Home | Gameplay | Results |
|------|---------|--------|
| ![](screenshots/home.png) | ![](screenshots/gameplay.png) | ![](screenshots/results.png) |

---

## 📝 Notes
This project was built using AI-assisted tooling to rapidly prototype gameplay.
The primary focus was on **game mechanics, logic design, and user experience**.
