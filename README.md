# 🎮🎤 Voice-Controlled Tetris Game

A **voice-enabled Tetris game** developed using **Python and Pygame** as part of my **MCA college mini project**.  
The game allows players to control Tetris blocks using **voice commands** in addition to traditional keyboard controls, demonstrating the integration of **game development, speech recognition, and multi-threading**.

---

## 🎓 Academic Context

This project was developed as a **Mini Project for the MCA program**, with the objective of applying programming concepts and exploring practical use cases of:
- Real-time application development
- Voice-based human–computer interaction
- Multi-threaded execution in Python

---

## 📌 Project Overview

The Voice-Controlled Tetris Game extends the classic Tetris gameplay by enabling voice-based control of block movements.  
Speech input is processed asynchronously to ensure smooth gameplay without interrupting the main game loop.

---

## ✨ Key Features

- 🎮 Classic Tetris gameplay mechanics  
- 🎤 Voice-based controls using microphone input  
- 🌐 Multi-language voice command support:
  - English  
  - Telugu  
  - Hindi  
- ⌨️ Keyboard controls for debugging and fallback  
- 🧵 Multi-threaded voice recognition to avoid UI freezing  
- 🧾 Score tracking and next-piece preview  
- ⚡ Increasing game speed over time  

---

## 🛠️ Technologies Used

- **Python**
- **Pygame** – game rendering, input handling, and game loop  
- **SpeechRecognition** – converting speech to text  
- **PyAudio** – microphone access  
- **Threading** – background voice listener  
- **Google Web Speech API** – speech recognition engine  

---

## 🎯 How the Project Works (High-Level)

1. The **main game loop** runs continuously using Pygame.
2. A **background daemon thread** listens for voice commands via the microphone.
3. Recognized speech is converted into text and matched against predefined command keywords.
4. Valid voice commands trigger game actions such as movement, rotation, and drop.
5. Keyboard input is always available as a fallback and for testing.

---

## 🧱 Core Components

### 1️⃣ Game Engine (`Tetris` class)
- Manages the game grid, score, and state.
- Handles collision detection, line clearing, and piece movement.

### 2️⃣ Piece Representation (`Piece` class)
- Represents individual Tetris blocks with shape, position, and color.

### 3️⃣ Voice Listener (`listen()` function)
- Runs in a separate thread.
- Adjusts for ambient noise.
- Supports multi-language speech recognition.
- Continuously updates recognized commands.

### 4️⃣ Voice Command Handler (`handle_voice()`)
- Maps recognized text to game actions.
- Uses flexible keyword matching to tolerate recognition errors.
- Prevents repeated command execution.

### 5️⃣ Main Game Loop (`main()`)
- Controls timing, gravity, rendering, and event handling.
- Integrates keyboard and voice input smoothly.

---

## 🗣️ Supported Voice Commands

| Action | Example Commands |
|------|----------------|
| Move Left | left, edama, baayen |
| Move Right | right, kudi, daayan |
| Rotate | rotate, thirugu, ghumao |
| Move Down | down, kinda, neeche |
| Drop | drop, vadalandi, chhodo |

---

## ⌨️ Keyboard Controls (Fallback)

- **Left Arrow** – Move Left  
- **Right Arrow** – Move Right  
- **Up Arrow** – Rotate  
- **Down Arrow** – Step Down  
- **Space** – Drop  

---

## 🚀 How to Run the Project

### 1️⃣ Install dependencies
```bash
pip install -r requirements.txt
