# AR Gesture Gun - Pigeon Hunt

這是一個基於 Web 的單檔案擴增實境 (AR) 手勢射擊遊戲。玩家可以使用靈魂之筆（手勢）來瞄準並擊落出現在螢幕上的飛盤。

## 遊戲功能

- **手勢控制**：使用「比手槍」的手勢 (☝️) 進行瞄準，收縮拇指 (👍→👌) 即可發射。
- **磁力準星輔助**：當準星靠近飛盤時，會自動吸引並鎖定目標，提升射擊手感。
- **即時回饋**：包含雷射瞄準線、擊中/未擊中的漂浮文字特效以及合成音效。
- **穩定性保障**：使用特定版本的 MediaPipe Hands (0.4.1646424915) 配合同步載入機制，確保在各平台運行穩定不崩潰。
- **流暢體驗**：AI 偵測頻率經過最佳化，在維持 60 FPS 渲染的同時降低 CPU 負載。

## 如何運行

1. 確保您的裝置配備攝像頭（Webcam）。
2. 直接在瀏覽器中打開 `index.html`。
3. 允許瀏覽器訪問攝影機使用權限。
4. 等待模型載入完成（出現 "Camera Ready" 提示）。
5. 開始狩獵！

---

# AR Gesture Gun - Pigeon Hunt (English)

A single-file, web-based Augmented Reality (AR) gesture shooting game. Players use hand gestures to aim and shoot down flying discs.

## Features

- **Gesture Control**: Aim using a "Pistol" gesture (Index finger points ☝️), and pull your thumb (👍→👌) to fire.
- **Magnetic Aim Assist**: The crosshair automatically snaps/attracts to nearby targets for a premium gameplay feel.
- **Real-time Feedback**: Includes a laser aiming line, floating "HIT/MISS" text VFX, and synthesized sound effects.
- **Anti-Crash Architecture**: Hard-pinned to MediaPipe Hands version `0.4.1646424915` with crash-safe loading logic and `try-catch` loops.
- **Performance Optimized**: Throttled AI detection logic to ensure smooth 60 FPS rendering and low thermal impact.

## How to Play

1. Use a device with a functional webcam.
2. Open `index.html` in any modern web browser.
3. Grant camera permissions when prompted.
4. Wait for the "Neural Engine" to initialize (displays "Camera Ready").
5. Start shooting!

## Technical Stack

- **Rendering**: Three.js (WebGL)
- **AI/CV**: MediaPipe Hands (v0.4.1646424915)
- **Audio**: Web Audio API (Synthesized SFX)
- **Language**: Pure Vanilla JavaScript / HTML5 / CSS3
