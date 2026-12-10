StudentHub
A mini student hub mobile application built with React Native and
Expo for the Mobile Application Development practical tutorial.

The project demonstrates navigation, reusable React Native components,
and a simple background-task simulation using a live-updating clock.
Features
- Bottom tab navigation with two tabs:
  - Home -- the student dashboard.
  - Live Clock -- a screen that displays the current time and
    updates automatically.
- Nested stack navigation inside the Home tab:
  - Dashboard
  - My ID Card
- Scrollable dashboard using ScrollView.
- Pressable button with visual feedback when pressed.
- Student ID Card screen showing a profile image and student
  information.
- Live clock simulation using useEffect and setInterval.
- Timer cleanup using clearInterval when the clock screen is
  unmounted.
Technologies Used
- React Native
- Expo
- TypeScript / TSX
- Expo Router
- @expo/vector-icons
- React Hooks (useState and useEffect)
Getting Started
Prerequisites
Install the following before running the project:
- Node.js
- npm (included with Node.js)
- Visual Studio Code
- Expo Go on a compatible mobile device, or
  an Android/iOS emulator
Installation
1. Clone this repository:
   git clone <your-repository-url>
2. Move into the project directory:
   cd StudentHub
3. Install dependencies:
   npm install
4. Install the Expo vector icons package if it is not already
   installed:
   npx expo install @expo/vector-icons
5. Start the Expo development server:
   npx expo start
6. Open the app:
   - Scan the QR code using Expo Go, or
   - Press the appropriate key in the terminal to launch an available
     emulator.
Note: npx create-expo-app StudentHub is used when creating the
project for the first time. npm run reset-project is an optional
starter-template reset step from the practical guide; it is not a
command that needs to be run every time you start the app.

Project Structure
The main application routes follow this structure:
StudentHub/
├── app/
│   ├── _layout.tsx          # Root layout: bottom tab navigation
│   ├── clock.tsx            # Live Clock tab
│   └── (home)/
│       ├── _layout.tsx      # Stack navigator for Home screens
│       ├── index.tsx        # Student dashboard
│       └── details.tsx      # Student ID Card screen
├── assets/
│   └── images/
│       ├── user.png         # Local profile image used on the ID Card
│       └── Screenshots/
│           ├── clock.png
│           ├── ID.png
│           └── dashboard.png
├── package.json
└── README.md
The (home) folder is an Expo Router route group. Parentheses group
related screens under a shared layout without adding home to the URL
path.
Application Navigation
Bottom Tabs
├── Home
│   └── Stack
│       ├── Dashboard (/)
│       └── My ID Card (/details)
└── Live Clock (/clock)
- The root app/_layout.tsx defines the persistent bottom tabs.
- app/(home)/_layout.tsx defines the stack navigation for the
  dashboard and ID Card screens.
- The dashboard's Pressable button navigates to the ID Card screen.
- The Live Clock screen is available from the second bottom tab.
Screens
1. Home -- Student Dashboard
The dashboard welcomes the student and provides a button to open the
digital ID Card. A ScrollView is used for the screen layout, and a
Pressable provides touch feedback.
2. My ID Card
The ID Card screen displays a profile image and student details, such
as:
- Student name
- Student ID
- Course
Replace the example details in the screen with your own information.
Place the profile image at assets/images/user.png and ensure the image
path in the code matches the file location.
3. Live Clock
The Live Clock screen displays the current local time and updates it at
regular intervals. The timer is created inside useEffect with
setInterval, and clearInterval is returned as the cleanup function
to stop the timer when the screen is removed.

This is a foreground screen timer demonstration, not a persistent
operating-system background service.
Output Screenshots
Save screenshots of the completed application in the Output_Screens/
directory.

Suggested screenshots:
- 01-home-dashboard.png
- 02-student-id-card.png
- 03-live-clock.png
Add the screenshots to this folder before pushing the project to GitHub