Hospital Management System

A web-based Operation Schedule module for a Hospital Management System that helps hospitals efficiently plan, manage, and view operation theater (OT) schedules. This module ensures better coordination between doctors, patients, and operation theaters while reducing conflicts and manual errors.It is designed to streamline hospital operations, manage patients, doctors, and surgery schedules efficiently.

## Demo/Live Link
-**Live Preview:**
** Repository Link:**https://github.com/shaziyaa-coder/operation-schedule-for-hospital-management-system
## Features

###  Roles
- **Admin**: Full access to manage patients, doctors, and operation schedules
- **User**: View doctor details and surgery schedules

### Admin Features
- **Manage Patients**: Add, edit, and delete patient records with details including name, age, gender, contact, email, and medical conditions
- **Manage Doctors**: Maintain doctor profiles with specialization, contact information, qualifications, and experience
- **Operation Schedule**: Create and manage surgery schedules with patient, doctor, surgery type, date, time, and operating theater assignments

### User Features
- **View Doctor Details**: Browse available doctors with their specializations and contact information
- **View Surgery Schedule**: Check upcoming surgeries with complete details including patient, doctor, date, time, and assigned operating theater

## Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript
- **Backend**: Firebase (Authentication & Firestore Database)
- **Icons & Styling**: Custom CSS with gradient backgrounds and modern UI elements

## Installation & Setup

### Prerequisites
- Web browser with JavaScript enabled
- Internet connection (for Firebase)

### Steps

1. **Clone or Download** the project files
2. **Open** `index.html` in your web browser
3. **Firebase Configuration**:
   - The application uses Firebase for authentication and data management
   - Firebase config is already embedded in the code (update with your credentials if needed)
   - Default credentials are configured for the demo project

## User Guide

### Getting Started

1. **Register**: Click "User Register" to create a new account
   - Select your role (User or Admin)
   - Fill in all required fields: Full name, email, phone, and password
   - Confirm your password

2. **Login**: Click "Login" to access the system
   - Select your role
   - Enter your email and password
   - Click "Login"

### For Admins

#### Manage Patients
- Navigate to **Admin Dashboard** → **Manage Patients**
- Fill in the form to add new patients
- View all patients in the table below
- Click **Edit** to modify patient information
- Click **Delete** to remove a patient record

#### Manage Doctors
- Navigate to **Admin Dashboard** → **Manage Doctors**
- Add new doctor with details: name, specialization, contact, email, qualification, and experience
- Edit existing doctor records
- Delete doctor profiles as needed

#### Operation Schedule
- Navigate to **Admin Dashboard** → **Operation Schedule**
- Create new schedules by selecting patient, doctor, surgery type, date, time, and operating theater
- View all scheduled operations
- Edit or delete schedules as required

### For Users

#### View Doctor Details
- Click **View Doctor Details** on the User Portal
- See list of available doctors with specialization and contact information

#### View Surgery Schedule
- Click **View Surgery Schedule** on the User Portal
- Check all upcoming surgeries with patient names, assigned doctors, procedures, dates, times, and operating theaters

## Project Structure

```
index.html
├── Authentication (Login & Register)
├── Admin Dashboard
│   ├── Manage Patients
│   ├── Manage Doctors
│   └── Operation Schedule
├── User Dashboard
│   ├── View Doctor Details
│   └── View Surgery Schedule
└── Firebase Integration
```

## Key Functions

### Authentication
- `handleLogin()`: User login with role-based access
- `handleUserRegister()`: New user registration
- `handleLogout()`: Secure logout

### Patient Management
- `addPatient()`: Add new patient
- `loadPatients()`: Fetch and display patient list
- `openEditPatientModal()`: Open edit dialog
- `saveEditedPatient()`: Update patient information
- `deletePatient()`: Remove patient record

### Doctor Management
- `addDoctor()`: Add new doctor
- `loadDoctors()`: Fetch and display doctor list
- `openEditDoctorModal()`: Open edit dialog
- `saveEditedDoctor()`: Update doctor information
- `deleteDoctor()`: Remove doctor record

### Schedule Management
- `addSchedule()`: Create new operation schedule
- `loadSchedules()`: Fetch and display schedules
- `openEditScheduleModal()`: Open edit dialog
- `saveEditedSchedule()`: Update schedule
- `deleteSchedule()`: Cancel operation schedule
- `loadSurgerySchedule()`: Load surgery schedules for user view

## Database Schema (Firestore)

### Users Collection
```
{
  name: string,
  email: string,
  phone: string,
  role: string (admin/user),
  createdAt: timestamp
}
```

### Patients Collection
```
{
  name: string,
  age: number,
  gender: string,
  contact: string,
  email: string,
  condition: string,
  createdAt: timestamp,
  updatedAt: timestamp
}
```

### Doctors Collection
```
{
  name: string,
  specialization: string,
  contact: string,
  email: string,
  qualification: string,
  experience: number,
  createdAt: timestamp,
  updatedAt: timestamp
}
```

### Schedules Collection
```
{
  patient: string,
  doctor: string,
  surgery: string,
  date: string,
  time: string,
  ot: string,
  createdAt: timestamp,
  updatedAt: timestamp
}
```

## Features Highlights

- ✅ Role-based access control
- ✅ Real-time data synchronization with Firestore
- ✅ Responsive design for desktop and mobile
- ✅ Modal-based editing interface
- ✅ Alert notifications for user actions
- ✅ Data validation before submission
- ✅ Smooth animations and transitions
- ✅ Intuitive user interface with emojis

## Browser Compatibility

- Chrome (recommended)
- Firefox
- Safari
- Edge

## Security Considerations

- Passwords are managed through Firebase Authentication
- Role-based access control ensures data privacy
- Users can only see schedules relevant to them
- Delete operations require confirmation

## Future Enhancements

- SMS/Email notifications for scheduled surgeries
- Doctor availability calendar
- Operating theater resource management
- Patient medical history tracking
- Anesthesia and post-operative notes
- Report generation and analytics
- Multi-language support

## Support & Troubleshooting

### Firebase Connection Issues
- Verify internet connection
- Check Firebase project credentials
- Ensure API keys have proper permissions

### Data Not Loading
- Clear browser cache
- Log out and log back in
- Verify Firestore database rules

### Login Issues
- Confirm email and password are correct
- Check role selection matches registered role
- Reset password if forgotten

## License

This project is provided as-is for hospital management purposes.

## Contact & Support
Shaziya Parveen Ansari
Email-shaziya301006@gmail.com
linkedln:/shaziya-parveenansari-386b572b7
For issues, feature requests, or improvements, please contact me.

---

