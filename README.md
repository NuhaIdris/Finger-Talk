# 🤟 Finger Talk

### An Interactive American Sign Language Learning Game

**Learn • Practice • Test Yourself**

Finger Talk is an interactive educational game designed to teach players the letters and numbers of American Sign Language (ASL) through fun and engaging activities.

The application combines interactive learning activities, quizzes, colorful graphics, audio effects, and challenges to make learning sign language more enjoyable.

---

## ✨ Features

| Feature | Description |
|:---|:---|
| 👤 **User Registration** | Create an account to access the game. |
| 🔐 **User Login** | Log in using your account credentials. |
| 🔤 **Learn Letters** | Explore ASL signs for letters A–Z. |
| 🔢 **Learn Numbers** | Explore ASL signs for numbers 0–9. |
| 🟢 **Beginner Level** | Identify signs by selecting the correct answer from three choices. |
| 🔴 **Advanced Level** | Identify signs by typing the correct answer. |
| 🏆 **Score Tracking** | Earn points by answering questions correctly. |
| 📊 **Progress Tracking** | Store player information and game progress. |
| 💡 **Help and Support** | Access information about sign language and instructions on how to play. |
| 🔊 **Audio Effects** | Receive sound feedback for correct and incorrect answers. |
| 🔇 **Mute Option** | Mute the game's sounds. |
| 🎞️ **Animated Messages** | Display animated error messages during registration and login. |

---

## 🎮 Gameplay

The game includes two difficulty levels:

### 🟢 Beginner Level

- Covers letters A–M and numbers 0–4.
- Displays a sign with three possible answers.
- Players must select the correct answer to proceed to the next sign.
- Feedback is displayed for correct and incorrect answers.

### 🔴 Advanced Level

- Covers letters N–Z and numbers 5–9.
- Displays a sign and a text field for entering the answer.
- Players must type the correct answer to proceed to the next sign.
- Feedback is provided after submitting an answer.

---

## 🔄 Application Flow

1. The player starts at the **Welcome Screen**.
2. New players create an account, while existing players log in.
3. The main menu provides four options:
   - Learn
   - Test Yourself
   - Help and Support
   - Exit
4. In the learning section, players choose between letters and numbers.
5. In the testing section, players choose between Beginner and Advanced levels.
6. Players complete the challenges and earn points for correct answers.

---

## 🖥️ Application Screenshots

Explore the application's interfaces and follow the user journey from the welcome screen to the interactive challenges.

### 1. 👋 Welcome Screen

![Welcome Screen1](screenshots/welcome1.png)
![Welcome Screen2](screenshots/welcome2.png)

### 2. 📝 Sign Up Screen

![Sign Up Screen](screenshots/signup.png)

### 3. 🔐 Login Screen

![Login Screen](screenshots/login.png)

### 4. 🏠 Home Screen

![Home Screen](screenshots/home.png)

### 5. 🔤 Letters Learning

![Letters Learning](screenshots/letters.png)

### 6. 🔢 Numbers Learning

![Numbers Learning](screenshots/numbers.png)

### 7. 🎯 Test Yourself – Select Levels

![Select Levels](screenshots/select-level.png)

### 8. 🟢 Beginner Level

![Beginner Level](screenshots/beginner.png)

### 9. 🔴 Advanced Level

![Advanced Level](screenshots/advanced.png)

---

## 🛠️ Technologies Used

| Technology | Description |
|:---|:---|
| ☕ **Java** | Application development |
| 🔗 **Hibernate ORM** | Object-relational mapping |
| 🎨 **Scene Builder** | User interface design |
| 🗄️ **Relational Database** | Data storage |

---

## ⚙️ Technical Implementation

### 🖥️ Graphical User Interface

The application contains **49 interfaces** covering registration, login, learning, testing, and help and support.

### ⚡ Event-Driven Programming

The application implements approximately **65 events**, including keyboard, mouse, and action events, to handle user interactions and navigation.

### 🗄️ Database Management

The application uses two related database tables:

| Table | Stored Information | Keys |
|:---|:---|:---|
| **USER** | Email, username, password, and gender | Email (Primary Key) |
| **GAME** | Email, game ID, game level, game date, game count, and points | Game ID (Primary Key), Email (Foreign Key) |

Hibernate ORM is used to connect the application's object model with the relational database.

### 🏗️ Model-View-Controller (MVC)

The application follows the MVC architectural pattern:

- **Model:** Uses POJOs to carry application data.
- **View:** Interfaces are designed using Scene Builder.
- **Controller:** Seven controllers handle events and manage communication between the model and the view.

### 🎵 Multimedia and Animation

Audio effects provide feedback during gameplay, including error and correct-answer sounds. A mute option allows players to control the sounds.

Animations are used in the registration and login interfaces to display error messages when incorrect or missing information is entered.

---

## 🎯 Project Purpose

Finger Talk was developed to make learning American Sign Language letters and numbers more interactive through a game-based experience.

---

<p align="center">
  🤟 <strong>Finger Talk</strong>
  <br>
  <em>Making Sign Language Learning More Interactive!</em>
</p>
