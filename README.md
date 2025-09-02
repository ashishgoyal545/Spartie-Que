# CWRU Game Zone Checkout System

This project implements a simple web-based system for managing game check-ins and check-outs at the CWRU Game Zone. It allows students to borrow games, tracks active sessions, manages a waitlist for unavailable games, and keeps a history of all completed sessions.

## Features

*   **Game Check-in/Check-out:** Students can check in and check out games using their Student ID.
*   **Active Sessions:** Displays a list of currently checked-out games with student ID, game name, and check-in time.
*   **Waitlist Management:** If a game is unavailable, students can be added to a waitlist. When a game becomes available, the next student on the waitlist is automatically checked in.
*   **Session History:** Keeps a record of all past game sessions, including check-in time, check-out time, and duration.
*   **Local Storage:** All session data, waitlist, and history are persisted using the browser's local storage.
*   **Responsive Design:** Styled with Tailwind CSS for a clean and responsive user interface.
*   **Session Summary Modal:** Provides a summary of a session upon check-out.
*   **Waitlist Notification Modal:** Notifies users when they are added to a waitlist or when a game becomes available and they are checked in.

## Technologies Used

*   **HTML5:** For the structure of the web application.
*   **Tailwind CSS:** For utility-first styling and responsive design.
*   **JavaScript:** For all interactive functionality, data management, and DOM manipulation.

## How to Use

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/ashishgoyal545/Spartie-Que.git
    ```
2.  **Navigate to the project directory:**
    ```bash
    cd Spartie-Que
    ```
3.  **Open `index.html`:**
    Simply open the `index.html` file in your web browser. No server-side setup is required as it's a client-side application.

## Functionality

### Check-in a Game

1.  Enter the **Student ID** in the provided input field.
2.  Select the desired **Game Name** from the dropdown list. The dropdown shows the number of available instances for each game.
3.  Click the **"Check In"** button.
    *   If the game is available, it will be added to "Active Sessions".
    *   If the game is not available, the student will be added to the "Waitlist", and a notification will appear.

### Check-out a Game

1.  In the "Active Sessions" table, find the session you wish to end.
2.  Click the **"Check Out"** button next to the session.
3.  A "Session Summary" modal will appear, showing details of the completed session, including duration.
4.  If there are students on the waitlist for that specific game, the next student will be automatically checked in, and a notification will appear.

### View Sessions

*   **Active Sessions:** Shows games currently checked out.
*   **Waitlist:** Shows students waiting for games that are currently unavailable.
*   **Session History:** Displays all previously completed game sessions.

## Game Definitions

The system includes predefined game instances:

*   Ping Pong: 2 instances
*   Pool: 1 instance
*   Skew Ball: 1 instance
*   Star Wars: 1 instance
*   UNO: 2 instances
*   Catan: 1 instance

These definitions are managed in the JavaScript code and their availability is tracked dynamically.

## Data Persistence

All active sessions, waitlist entries, and session history are stored in the browser's `localStorage`, meaning the data will persist even if the browser tab is closed and reopened.
