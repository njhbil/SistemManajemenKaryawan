# 🏨 Hotel Employee Management System

A desktop **Employee Management System** for hotel staff, built with Python and Tkinter. It covers login by role, attendance, leave requests, work reports, staff data, and payroll, with all data stored in plain text files.

## ✨ Features

### 🔐 Login and roles
- Login with username, staff ID, and password, checked against `Staff.txt`
- Six roles, each a subclass of the abstract `Staff` class
- Role checks on the management and executive menus (see [User Roles](#-user-roles))

### ⏰ Attendance
- Check-in button that records a timestamp in `Attendance.txt`
- Attendance report with a date filter (Manager, HR, Admin)

### 🏖️ Leave management
- Request leave: Annual, Sick, Emergency, or Personal leave, with dates and reason
- Approve or reject pending requests (Manager, HR)

### 📋 Reports
- Submit reports: Daily Report, Weekly Summary, Incident Report, Guest Feedback, Maintenance Report, Special Task Report
- Review reports with a status filter, and mark them Approved, Rejected, or Needs Revision with a note (Manager)

### 👥 Staff management (Manager, HR)
- View the staff list
- Add new staff
- Change role or promote, with salary update, logged to `PromotionLog.txt`

### 💰 Payroll (Manager, HR)
- Payroll table with base salary, role-based bonus, and total
- Bonus: 15% Manager, 12% Marketing, 10% Human Resource, 5% other roles
- Update salary with a reason, logged to `SalaryLog.txt`
- Every user can view their own salary from the main dashboard

### 📊 Login screen
- Live clock
- Summary stats: total staff, today's check-ins, pending reports, pending leave requests

### Not implemented yet
- **Analytics Dashboard** and **Send Notifications** buttons on the Executive tab only show a "Coming Soon" message.

## 🎯 User Roles

Every role sees the same three tabs (Essential Operations, Management, Executive). Access is checked when a menu is opened:

| Menu | Allowed roles |
|------|---------------|
| Check In/Out, View Salary, Request Leave, Submit Report | All roles |
| Attendance Summary | Manager, Human Resource, Admin |
| Manage Staff, Approve Leaves, Payroll Management | Manager, Human Resource |
| Review Reports | Manager |

Role names as stored in `Staff.txt`: `Manager`, `Admin`, `HumanResource`, `Marketing`, `CleaningService`, `Internship`.

## 🚀 Getting Started

### Prerequisites
- Python 3
- Tkinter (bundled with the Windows and macOS installers from python.org; on some Linux distributions install it separately, e.g. `sudo apt install python3-tk`)

### Run

```bash
git clone https://github.com/njhbil/SistemManajemenKaryawan.git
cd SistemManajemenKaryawan
python SistemManajemenKaryawan.py
```

Run the script from the project folder, because the data files are read and written with relative paths.

### Default accounts

If `Staff.txt` is missing or empty, the app creates six default accounts on startup (see `initialize_default_staff()` in `SistemManajemenKaryawan.py`):

| Role | Username | Staff ID |
|------|----------|----------|
| Manager | manager | 1001 |
| Admin | admin | 1002 |
| Human Resource | hr | 1003 |
| Cleaning Service | cleaning | 1004 |
| Marketing | marketing | 1005 |
| Internship | intern | 1006 |

The passwords for these demo accounts are in `Staff.txt` (format `username:id:password:role:salary`). Change them before using the app with real data.

## 📁 File Structure

```
SistemManajemenKaryawan/
├── SistemManajemenKaryawan.py   # Main application (classes and Tkinter UI)
├── Staff.txt                    # Staff accounts: username:id:password:role:salary
├── Attendance.txt               # Check-in records: id:username:role:timestamp
├── Leaves.txt                   # Leave requests and their status
├── Reports.txt                  # Submitted reports and review status
├── SalaryLog.txt                # Salary change log
├── USER_GUIDE.md                # Older user guide
└── README.md
```

`PromotionLog.txt` is created automatically the first time a role change or promotion is saved.

## 🔧 Technical Details

### Key classes
- `Staff` (abstract base class): shared data, check-in, and getters/setters
- `Manager`, `Admin`, `HumanResource`, `CleaningService`, `Marketing`, `Internship`: role subclasses
- `HotelTheme`: colors and fonts for the UI
- `SistemManajemenKaryawan` (`tk.Tk`): main window that switches between pages
- `LoginPage`, `MainMenuPage` (`tk.Frame`): login screen and dashboard

### Data storage
- Plain text files with colon-separated fields
- Passwords are stored as plain text in `Staff.txt` (no hashing or encryption)

## 🔄 Possible Improvements

- Hash stored passwords
- Move data from text files to a database such as SQLite
- Finish the Analytics Dashboard and Notifications features
