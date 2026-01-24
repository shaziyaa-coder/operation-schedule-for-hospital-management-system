# 🏥 Operation Scheduler For Hospital Management

A comprehensive web-based solution designed to transform static surgical scheduling into a dynamic, efficient system for hospital operating theaters (OT). This application streamlines the complex process of managing surgical schedules, doctor assignments, operating room allocation, and resource management while addressing real-time changes such as emergencies, cancellations, and postponements.

---

## 📸 Demo / Live Link  
🔗 **Live Preview:** https://operationschedule-fd542.web.app/  
📂 **Repository Link:** https://github.com/shaziyaa-coder/operation-scheduler-hospital  

---

## ✨ Features

### Admin Features
- ✅ **Doctor Management**
  - Add, edit, and delete doctor profiles
  - Manage doctor specializations and availability
  - Track working hours per week and preferences
  
- ✅ **Patient Management**
  - Comprehensive patient records system
  - Pre-operative and post-operative tracking
  - Medical history and surgery records
  
- ✅ **Operation Scheduling**
  - Dynamic schedule creation with date and time
  - OT room assignment with availability check
  - Anesthesiologist and anesthesia type assignment
  - Surgeon and assistant surgeon allocation
  - Operating room nurse assignment
  
- ✅ **Resource Management**
  - Track specialized drugs, instruments, and materials
  - Monitor OT room capabilities
  - Resource allocation for planned procedures
  
- ✅ **Schedule Management**
  - Handle new additions and cancellations
  - Manage postponed procedures
  - Emergency surgery integration
  - Real-time schedule updates
  
- ✅ **Documentation & Reporting**
  - Attach surgical reports and transcriptions
  - Patient surgery charts
  - Operative reports and remarks
  - OT activity analytics and efficiency reports

### User Features
- ✅ Secure user registration and login
- ✅ View assigned doctor details
- ✅ Access surgical information and schedules
- ✅ View upcoming and past OT schedules
- ✅ Check operation details and timings
- ✅ Personal dashboard with relevant information

### Monitoring & Analytics
- ✅ Daily OT activity monitoring interface
- ✅ Historical OT schedule viewing
- ✅ Future schedule planning
- ✅ OT efficiency analysis
- ✅ Resource utilization reports
- ✅ Real-time schedule status updates

---

## 🛠️ Tech Stack

| Technology | Used For |
|----------|----------|
| HTML5 | Structure & Semantic Markup |
| CSS3 | Styling & Responsive Design |
| JavaScript (ES6+) | Frontend Logic & Dynamic Features |
| Firebase Authentication | Secure Login System |
| Firebase Firestore | Real-time NoSQL Database |
| Firebase Storage | Document & Report Storage |
| Firebase Hosting | Cloud Deployment |
| Firebase Cloud Functions | Backend Logic & Automation |

---

## 📦 Installation & Setup

```bash
# Clone repository
git clone https://github.com/yourusername/operation-scheduler-hospital.git

# Navigate to project directory
cd operation-scheduler-hospital

# Install dependencies
npm install

# Configure Firebase
# 1. Create a Firebase project at https://console.firebase.google.com
# 2. Enable Authentication (Email/Password)
# 3. Enable Firestore Database
# 4. Enable Firebase Storage
# 5. Set up Firestore security rules
# 6. Copy Firebase config to js/firebase-config.js

# Start development server
npm run dev
# OR
live-server
```

To deploy to production:

```bash
# Install Firebase CLI
npm install -g firebase-tools

# Login to Firebase
firebase login

# Initialize Firebase in project
firebase init

# Deploy to Firebase Hosting
firebase deploy
```

---

## 📁 Folder Structure

```
operation-scheduler-hospital/
 ┣ index.html
 ┗ README.md
```

---


## 🤝 Contribution Guidelines

We welcome contributions! Follow these steps:

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/YourFeatureName
   ```
3. **Make your changes** following coding standards
4. **Test thoroughly** using provided test cases
5. **Commit with clear messages**
   ```bash
   git commit -m "Add: Description of feature"
   ```
6. **Push to your fork**
   ```bash
   git push origin feature/YourFeatureName
   ```
7. **Create Pull Request** with detailed description

### Coding Standards
- Use ES6+ features
- Follow naming conventions (camelCase for variables, PascalCase for classes)
- Comment complex logic
- Maintain modular structure
- Write unit tests for new features
- Update documentation

---

## 🧠 Future Enhancements

- 🔹 **Mobile Application:** React Native or Flutter app for on-the-go access
- 🔹 **AI-Powered Scheduling:** Machine learning for optimal OT allocation
- 🔹 **Push Notifications:** Real-time alerts for schedule changes
- 🔹 **Video Conferencing:** Pre-operative consultations
- 🔹 **Barcode Scanning:** Track instruments and materials
- 🔹 **Voice Commands:** Hands-free schedule updates in OT
- 🔹 **Integration with HIS:** Hospital Information System connectivity
- 🔹 **Predictive Analytics:** Forecast OT utilization trends
- 🔹 **Multi-language Support:** Regional language interfaces
- 🔹 **Offline Mode:** Continue operations during network outages
- 🔹 **Automated Billing:** Generate invoices post-surgery
- 🔹 **Patient Portal:** Direct access for patients to view schedules
- 🔹 **IoT Integration:** Connect with OT equipment sensors
- 🔹 **Blockchain:** Immutable surgical records

---

## 📧 Contact

**Your Name**  
📩 Email: shaziya301006@gmail.com 
🔗 LinkedIn: /shaziya-parveen-ansari-386b572b7 

---

## ⭐ Support

If this project helps improve hospital operations, please ⭐ the repository!

---
