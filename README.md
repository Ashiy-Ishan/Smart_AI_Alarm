# Smart AI Alarm System

**Wake Smarter. Sleep Better. Start Your Day Right.**

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?logo=arduino&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-LightGBM-green)
![IoT](https://img.shields.io/badge/IoT-Enabled-blue)

## Overview

The **Smart AI Alarm System** is an intelligent, IoT-enabled alarm solution that combines artificial intelligence, mobile application development, cloud computing, and embedded hardware.

Unlike traditional alarm clocks that rely on fixed wake-up times, this system uses machine learning and real-world information to recommend adjusted wake-up times based on traffic conditions, weather, scheduled events, and historical sleep patterns.

The system connects a mobile application, an AI-powered backend, and a physical ESP32-based alarm clock to provide a more personalized waking experience.

## Project Objectives

- Improve daily time management through intelligent alarm scheduling.
- Reduce the risk of being late due to unexpected traffic or weather conditions.
- Provide personalized wake-up recommendations using machine learning.
- Integrate digital calendars with daily alarm schedules.
- Connect mobile applications with physical IoT devices.
- Provide a convenient and interactive alarm management experience.

## Key Features

### Intelligent Alarm Management

- AI-powered wake-up time predictions.
- Personalized alarm scheduling.
- Weather-based alarm adjustments.
- Traffic-aware wake-up recommendations.
- Historical sleep pattern analysis.
- Stop and snooze controls.

### Smart Calendar Integration

- Google Calendar synchronization.
- Schedule-based alarm recommendations.
- Integration with upcoming events and appointments.

### Mobile Application

- Alarm creation and management.
- Sleep insights and historical information.
- Real-time synchronization with connected hardware.
- Bluetooth-based device configuration.
- Location search and autocomplete.
- Firebase-powered authentication.

### IoT Smart Alarm Clock

- ESP32-powered physical alarm device.
- Temperature and humidity monitoring.
- Motion detection.
- OLED display.
- Physical alarm control buttons.
- Hard Wake button mechanism.
- Wireless connectivity.
- Bluetooth Low Energy configuration.
- Firebase Realtime Database synchronization.

### Artificial Intelligence

- LightGBM-based prediction model.
- Personalized wake-up buffer predictions.
- Environmental data integration.
- Historical user data analysis.
- Secure storage of user-specific models.

## How It Works

1. The user creates an alarm or synchronizes an upcoming event from Google Calendar.
2. The backend retrieves relevant traffic, weather, and historical user information.
3. The machine learning model predicts an appropriate additional wake-up time buffer.
4. The system uses the prediction to determine an adjusted wake-up time.
5. The mobile application and connected IoT alarm clock synchronize through the backend services.
6. The user interacts with the alarm using the mobile application or physical hardware.

## System Architecture

```text
                 SMART AI ALARM SYSTEM
                          |
        +-----------------+-----------------+
        |                 |                 |
   Mobile App         AI Backend        IoT Device
   Flutter/Dart       Python/Flask        ESP32
        |                 |                 |
        |            ML - LightGBM          |
        |                 |                 |
        +-------- Firebase Realtime -------+
        |                 |
        |              MongoDB
        |                 |
        +---------- External APIs
                          |
                +---------+---------+
                |         |         |
              Weather   Traffic   Calendar
```

The system consists of three major components that work together to deliver the complete smart alarm experience.

| Component | Description |
|---|---|
| Mobile Application | User interface, alarm management, authentication, and device configuration |
| AI Backend | Machine learning predictions, external API communication, and user model management |
| IoT Hardware | Physical alarm controls, environmental sensors, display, and real-time synchronization |

## Technology Stack

| Technology | Purpose |
|---|---|
| Flutter | Cross-platform mobile application development |
| Dart | Mobile application programming |
| Python | Backend development and machine learning |
| Flask | REST API development |
| LightGBM | Intelligent wake-up time prediction |
| MongoDB Atlas | User data and model storage |
| Firebase Authentication | User authentication |
| Firebase Realtime Database | Real-time data synchronization |
| ESP32 | Embedded IoT hardware |
| Arduino | Embedded firmware development |
| Bluetooth Low Energy | Wireless device configuration |
| Google Calendar API | Calendar synchronization |
| Google Maps API | Traffic and travel information |
| OpenWeatherMap | Weather information |
| Geoapify | Location search and autocomplete |
| Fernet | Data encryption |

## Project Structure

```text
Smart-AI-Alarm-System/
│
├── fontend/
│   └── alarm_frontend/
│       └── Flutter mobile application
│
├── backend/
│   └── ai_alarm_sytem/
│       ├── main.py
│       ├── requirements.txt
│       └── .env
│
├── arduino/
│   └── Smart_Alarm_System/
│       └── SmartAlarmSystem/
│           ├── SmartAlarmSystem.ino
│           └── Config.h
│
└── README.md
```

## Hardware Components

| Component | Purpose |
|---|---|
| ESP32 Development Board | Main microcontroller and wireless connectivity |
| OLED Display | Displays alarm and system information |
| DHT Sensor | Temperature and humidity monitoring |
| Motion Sensor | Detects movement |
| Physical Buttons | Alarm interaction and Hard Wake controls |
| Alarm Output | Provides the physical wake-up alert |
| Power Supply | Powers the hardware system |

## Getting Started

### 1. Prerequisites

Before setting up the project, make sure the following tools are available:

- Flutter SDK
- Dart SDK
- Python 3
- Android Studio or VS Code
- Arduino IDE
- Git
- ESP32 development board
- Firebase account
- MongoDB Atlas account
- Google Cloud account

For iOS development, a macOS environment with Xcode is required.

## Environment Configuration

For security reasons, sensitive credentials, API keys, database connection strings, and passwords are not included in this public repository.

You must configure your own credentials before running the system.

### 1. Backend Configuration

Create or update the following file:

```text
backend/ai_alarm_sytem/.env
```

| Environment Variable | Description |
|---|---|
| `MONGO_URI` | MongoDB Atlas connection string |
| `DB_ENCRYPTION_KEY` | Fernet encryption key |
| `GOOGLE_MAPS_API_KEY` | Google Maps API credentials |
| `GOOGLE_OAUTH_CLIENT_ID` | Google OAuth client ID |
| `SECRET` | Google OAuth client secret |
| `SMTP_PASSWORD` | Google Account application password |

### MongoDB Configuration

1. Create a MongoDB Atlas project.
2. Create a database cluster.
3. Configure a database user.
4. Allow network access from your backend's IP address.
5. Copy the connection string into `MONGO_URI`.

For security, restrict network access to trusted IP addresses whenever possible.

### Generate an Encryption Key

The backend uses Fernet encryption to protect sensitive user data.

Generate a compatible encryption key using Python:

```python
from cryptography.fernet import Fernet

print(Fernet.generate_key().decode())
```

Save the generated value in `DB_ENCRYPTION_KEY`.

Keep this key secure, as losing it may prevent previously encrypted data from being recovered.

### Google Cloud Configuration

Create a Google Cloud project and configure the required services:

- Google Calendar API
- Distance Matrix API
- Directions API
- OAuth 2.0 credentials

Use the API services supported by your Google Cloud project and the existing backend implementation.

Configure OAuth credentials for a web application and add the appropriate authorized redirect URLs.

### Email Configuration

Generate an App Password from your Google Account security settings and configure it as `SMTP_PASSWORD`.

Never use your actual Google Account password in the application.

### 2. Mobile Application Configuration

Create or update:

```text
fontend/alarm_frontend/.env
```

| Environment Variable | Description |
|---|---|
| `API_BASE_URL` | Address of the Python backend |
| `WEATHER_API` | OpenWeatherMap API key |
| `FIREBASE_*` | Firebase project configuration |
| `GEOAPIFY_API_KEY` | Location search API key |

The backend can be accessed through a local network address or a hosted service such as Google Cloud Run.

For temporary development access, a tunneling service such as Ngrok can also be used.

### Firebase Configuration

1. Create a Firebase project.
2. Register the required application platforms.
3. Enable Firebase Authentication.
4. Create a Firebase Realtime Database.
5. Configure database security rules.
6. Add the required Firebase configuration to the Flutter application.

Firebase is responsible for authentication and real-time communication between the application and the IoT device.

### 3. ESP32 Hardware Configuration

Open the following configuration file:

```text
arduino/Smart_Alarm_System/SmartAlarmSystem/Config.h
```

Configure the following values:

| Configuration | Description |
|---|---|
| `API_KEY` | Firebase Web API key |
| `DATABASE_URL` | Firebase Realtime Database URL |

Wi-Fi credentials do not need to be hardcoded into the firmware.

During initial device setup, the Flutter application transfers the required Wi-Fi configuration to the ESP32 using Bluetooth Low Energy (BLE).

## Running the Project

### 1. Start the AI Backend

Navigate to the backend directory:

```bash
cd backend/ai_alarm_sytem
```

Create a Python virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment.

**macOS / Linux**

```bash
source venv/bin/activate
```

**Windows**

```powershell
venv\Scripts\activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Start the Flask server:

```bash
python main.py
```

Ensure that the backend is reachable from the mobile application and that the configured API credentials are valid.

### 2. Start the Mobile Application

Navigate to the Flutter application directory:

```bash
cd fontend/alarm_frontend
```

Install dependencies:

```bash
flutter pub get
```

Connect a supported mobile device or start an emulator.

Run the application:

```bash
flutter run
```

A physical mobile device is recommended when testing Bluetooth communication with the ESP32.

### 3. Upload the ESP32 Firmware

Open the following file in Arduino IDE:

```text
arduino/Smart_Alarm_System/SmartAlarmSystem/SmartAlarmSystem.ino
```

Install the required Arduino libraries:

- ESP32 Board Package
- Firebase ESP Client
- DHT Sensor Library
- Adafruit SSD1306
- Adafruit GFX Library

Select the appropriate ESP32 board and serial port, then compile and upload the firmware.

After uploading:

1. Power on the ESP32 device.
2. Open the mobile application.
3. Connect to the alarm device using Bluetooth.
4. Configure the Wi-Fi connection.
5. Verify Firebase connectivity.
6. Test alarm synchronization and physical controls.

## Security and Privacy

The Smart AI Alarm System handles personal information, authentication credentials, and connected hardware operations.

The system uses several security mechanisms:

- Firebase-based authentication.
- Fernet encryption for sensitive user data.
- Google OAuth authentication.
- Environment-based credential management.
- Firebase database access rules.
- Server-side machine learning processing.
- Secure storage of user-specific models.

### Recommended Security Practices

- Never commit `.env` files containing sensitive credentials.
- Never expose database connection strings in the Flutter application.
- Keep private API keys on the backend.
- Restrict client-side API keys where supported.
- Configure Firebase security rules before deployment.
- Restrict MongoDB network access.
- Rotate compromised API keys immediately.
- Use HTTPS for production API communication.
- Protect Bluetooth device provisioning against unauthorized access.

## Testing and Quality Assurance

The following checklist can be used to verify the complete system before deployment.

### Mobile Application

- [ ] User registration and authentication.
- [ ] Alarm creation, editing, and deletion.
- [ ] Alarm scheduling.
- [ ] Stop and snooze operations.
- [ ] Google Calendar synchronization.
- [ ] Location search.
- [ ] Bluetooth device discovery and connection.
- [ ] Wi-Fi credential provisioning.
- [ ] Network failure handling.

### AI Backend

- [ ] API availability.
- [ ] MongoDB connectivity.
- [ ] Weather API integration.
- [ ] Traffic API integration.
- [ ] Machine learning predictions.
- [ ] User model storage and retrieval.
- [ ] Data encryption and decryption.
- [ ] Invalid request handling.

### IoT Hardware

- [ ] ESP32 initialization.
- [ ] Bluetooth communication.
- [ ] Wi-Fi connectivity.
- [ ] Firebase synchronization.
- [ ] OLED display functionality.
- [ ] Temperature and humidity readings.
- [ ] Motion detection.
- [ ] Alarm output.
- [ ] Physical button responsiveness.
- [ ] Hard Wake functionality.
- [ ] Device reconnection after network interruptions.

### System Integration

- [ ] Mobile-to-hardware alarm synchronization.
- [ ] Backend prediction delivery.
- [ ] Physical alarm activation.
- [ ] Alarm dismissal synchronization.
- [ ] Device recovery after restarting.
- [ ] End-to-end alarm scheduling.

## Development Commands

| Command | Description |
|---|---|
| `flutter pub get` | Install Flutter dependencies |
| `flutter run` | Run the mobile application |
| `flutter analyze` | Perform static code analysis |
| `flutter test` | Run available Flutter tests |
| `python -m venv venv` | Create a Python virtual environment |
| `pip install -r requirements.txt` | Install backend dependencies |
| `python main.py` | Start the Flask backend |

## Potential Future Improvements

- Advanced sleep quality analysis.
- Adaptive alarm recommendations.
- Wearable device integration.
- Smart home integration.
- Voice-controlled alarm management.
- Improved offline functionality.
- Over-the-air ESP32 firmware updates.
- Battery-powered portable alarm hardware.
- Multi-device synchronization.
- Advanced sleep and environmental analytics.
- Improved machine learning model evaluation.
- Automated integration testing.

## Developer

**Ashinshana Ishan Hettiarachchi**

Software Developer · IoT Enthusiast · Technology Creator

BSc (Hons) in Computing and Information Systems  
Sabaragamuwa University of Sri Lanka

### Connect With Me

- **Portfolio:** [ashinshanaishan.me](https://ashinshanaishan.me)
- **GitHub:** [Ashiy-Ishan](https://github.com/Ashiy-Ishan)
- **YouTube:** [CURLYmax | OFFICIAL](https://www.youtube.com/@ashiy_ish)

## Feedback and Contributions

Suggestions, improvements, bug reports, and contributions are welcome.

If you are interested in artificial intelligence, IoT, embedded systems, or mobile application development, feel free to explore the project and share your ideas.

If you find this project interesting, consider giving the repository a star.

---

**Smart AI Alarm System**

Bringing Artificial Intelligence, Mobile Technology, and the Internet of Things together.

**Wake Smarter. Sleep Better. Live Better.**
