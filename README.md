# 🎁 Up and Down The Christmas Gifts

An active 3D movement-and-voice Christmas game built for **Healthy Games for Kids** — jump in front of your camera to power the snowy holiday scene while using your voice to steer Santa's gift car up and down!

- **Play Online:** https://funnyone7436.github.io/Up-and-down-The-Christmas-Gifts/
- **More Healthy Games:** https://funnyone7436.github.io/HealthyGameMainpage/

---

## 🎮 How to Play

1. **Allow Camera & Microphone Access**
   - Grant both **camera** (for jump/movement detection) and **microphone** (for `"Up"` / `"Down"` voice commands) permissions when prompted.
2. **Jump to Move & Score**
   - Jump and move in front of the camera to drive **Santa**, **Santa's Car**, and **falling snow**, building your **Score** while the holiday song plays.
3. **Say "Up" or "Down" Loudly**
   - Say **"Up"** to raise Santa's gift car higher in the sky, or **"Down"** to bring it lower!
4. **Finish the Song**
   - When the first song loop completes, **`✨ FINISHED! ✨`** appears beside your final score.

---

## 🔐 Privacy & Kid-Safe Guarantee

- **100% On-Device Camera & Voice Processing:** Pose detection (MediaPipe Pose) and `"Up"` / `"Down"` speech command recognition (TensorFlow.js Speech Commands) run **locally inside your browser**. **No video, photos, or audio recordings are ever saved, stored, or uploaded.**
- **Ad-Free & Virus-Free:** No ads, no tracking, no accounts, and no in-app purchases.
- **Open Source:** Families can inspect the full source code on GitHub.

---

## 💻 Run Locally

```bash
npm install
npm run dev
```

- Opens on `http://localhost:42703/Up-and-down-The-Christmas-Gifts/` (with LAN/Wi-Fi access enabled for phone testing).
- Build for production: `npm run build`
- Deploy to GitHub Pages: `npm run deploy`
