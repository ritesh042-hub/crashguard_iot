# CrashGuard - AI Emergency Response System

CrashGuard is a React-based accident alert and emergency response system. It detects/simulates accident situations, gives the driver a short countdown to confirm safety, and automatically sends an SOS alert if the driver does not respond.

The system includes:

* Driver App
* Admin Rescue Dashboard
* Hospital Emergency Dashboard
* Firebase Realtime Database integration
* Live accident alert monitoring
* Google Maps location links
* Nearest hospital route support
* Voice alert using Web Speech API

---

## Project Overview

CrashGuard helps in sending emergency accident alerts quickly. When an accident is detected or simulated, the driver gets 15 seconds to respond by clicking **I AM SAFE**. If the driver does not respond, the system sends an SOS alert to the backend along with live GPS location.

The alert is then displayed in:

1. Admin Dashboard
2. Hospital Dashboard

---

## Features

### Driver App

* Start driving mode
* Simulate accident
* 15-second safety countdown
* Voice warning message
* "I AM SAFE" button to cancel alert
* Sends live GPS location
* Sends emergency contact number
* Sends accident details to backend

### Admin Dashboard

* Shows live rescue alerts
* Displays victim name
* Displays severity level
* Displays accident location
* Opens live location in Google Maps
* Shows hospital information
* Shows emergency contact
* Shows alert status and time
* Provides AI first-aid guidance

### Hospital Dashboard

* Shows hospital emergency alerts
* Highlights latest accident alert
* Displays victim details
* Displays accident location
* Displays nearest hospital name
* Displays hospital phone number
* Displays distance
* Opens accident location in Google Maps
* Opens fastest route in Google Maps

---

## Technologies Used

* React.js
* Firebase Realtime Database
* Axios
* Google Maps
* Browser Geolocation API
* Web Speech API
* Node.js / Express backend

---

## Folder Structure

```txt
crashguard/
│
├── src/
│   ├── App.js
│   ├── Dashboard.js
│   ├── HospitalDashboard.js
│   └── index.js
│
├── package.json
└── README.md
```

---

## Firebase Configuration

The project uses Firebase Realtime Database.

Firebase services used:

* Firebase App
* Realtime Database

Database paths used:

```txt
alerts
hospitalAlerts
```

`alerts` is used for admin rescue alerts.

`hospitalAlerts` is used for hospital emergency alerts.

---

## Installation Steps

### 1. Create React App

```bash
npx create-react-app crashguard
```

### 2. Go to Project Folder

```bash
cd crashguard
```

### 3. Install Required Packages

```bash
npm install firebase axios
```

### 4. Add Project Files

Create or update these files inside the `src` folder:

```txt
App.js
Dashboard.js
HospitalDashboard.js
```

Paste the respective code into each file.

---

## Running the Frontend

Start the React app using:

```bash
npm start
```

The app will run at:

```txt
http://localhost:3000
```

---

## Backend Requirement

The frontend sends SOS data to:

```txt
http://localhost:5000/create-alert
```

So the backend should be running on port `5000`.

The backend should accept accident data and store alerts in Firebase under:

```txt
alerts
hospitalAlerts
```

Example alert data sent from frontend:

```json
{
  "victim": "Demo Driver",
  "severity": "Critical",
  "location": "Lat: 12.9716, Lng: 77.5946",
  "lat": 12.9716,
  "lng": 77.5946,
  "emergencyContact": "7004964397"
}
```

---

## How the System Works

1. User opens the Driver App.
2. User clicks **Start Driving Mode**.
3. User clicks **Simulate Accident** for testing.
4. A 15-second countdown starts.
5. Voice alert asks the driver to confirm safety.
6. If the driver clicks **I AM SAFE**, the alert is cancelled.
7. If the driver does not respond, SOS is sent.
8. Live GPS location is collected.
9. Accident data is sent to backend.
10. Backend saves alert data in Firebase.
11. Admin Dashboard displays the rescue alert.
12. Hospital Dashboard displays emergency details and route.

---

## Important Components

### App.js

Main component of the project.

It contains:

* Driver view
* Admin dashboard view
* Hospital dashboard view
* Accident simulation logic
* Countdown logic
* GPS location fetching
* SOS sending logic

### Dashboard.js

Admin rescue dashboard.

It reads data from Firebase path:

```txt
alerts
```

It displays accident details and first-aid guidance.

### HospitalDashboard.js

Hospital emergency dashboard.

It reads data from Firebase path:

```txt
hospitalAlerts
```

It displays accident location, hospital details, distance, and fastest route.

---

## Google Maps Links

The project uses Google Maps links for:

* Live accident location
* Nearest hospital location
* Fastest route to accident spot

Example route format:

```txt
https://www.google.com/maps/dir/?api=1&destination=LAT,LNG&travelmode=driving
```

---

## First-Aid Guidance Included

The dashboard displays basic first-aid steps:

1. Stay calm and check surroundings.
2. Check if the victim is breathing.
3. Do not move the person if neck or back injury is suspected.
4. Apply pressure if there is bleeding.
5. Call emergency services and wait for help.

---

## Security Note

The Firebase configuration is currently written directly inside the frontend files.

For production use, it is better to store Firebase keys in an `.env` file instead of directly writing them in code.

Example:

```txt
REACT_APP_FIREBASE_API_KEY=your_api_key
REACT_APP_FIREBASE_DATABASE_URL=your_database_url
```

---

## Future Enhancements

* Real accident detection using mobile sensors
* Automatic SMS alert to emergency contact
* Ambulance dashboard
* Hospital availability checking
* Real-time ambulance tracking
* User login system
* Separate driver, admin, and hospital authentication
* Alert status update system
* Push notifications
* AI-based severity prediction

---

## Project Title

CrashGuard - AI Emergency Response System

---

## Conclusion

CrashGuard is an emergency response system designed to reduce accident response time. It sends live accident alerts to rescue teams and hospitals, provides location details through Google Maps, and helps hospitals reach the accident spot faster.
