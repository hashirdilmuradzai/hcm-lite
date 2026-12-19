# HCM Lite – Human Capital Management System

HCM Lite is a lightweight, browser-based Human Capital Management (HCM) application that helps organizations manage day-to-day HR operations from one place. It brings employee management, attendance tracking, leave requests, payroll calculations, reports, and company settings together in a simple web interface.

The application provides separate experiences for administrators and employees. Administrators manage the company workspace and HR records, while employees can use their own dashboard to record attendance and view their work-related information.

## Live Demo

🚀 **[Open HCM Lite – Live Application](https://ubiquitous-travesseiro-af9c7b.netlify.app/)**

## Walkthrough Video

🎥 **[Watch HCM Lite – Complete Project Demo](http://www.youtube.com/watch?v=SlPScllBBss)**

[![HCM Lite – Complete Project Demo](https://img.youtube.com/vi/SlPScllBBss/hqdefault.jpg)](http://www.youtube.com/watch?v=SlPScllBBss)

A ~9.5-minute walkthrough covering the live application, admin and employee workflows, attendance tracking, leave management, payroll and payslips, camera/GPS checks, analytics, and the Smart HR Helper.

## What Does HCM Lite Do?

## What Does HCM Lite Do?

HCM Lite digitizes common HR tasks that are often handled manually through spreadsheets or paper records.

- Keeps employee profiles and employment information organized.
- Records daily employee check-ins and check-outs.
- Calculates attendance status and working hours.
- Allows employees to submit leave requests.
- Allows administrators to review and process leave requests.
- Calculates monthly salary deductions based on attendance.
- Provides dashboards, charts, and downloadable reports.
- Offers optional camera and GPS-based attendance checks.
- Includes a rule-based Smart HR Helper for common HR questions.

## User Roles

### Administrator

The administrator manages the company workspace and has access to HR management features, including:

- Dashboard with employee and attendance summaries.
- Employee creation, editing, searching, filtering, and status management.
- Leave request review, approval, and rejection.
- Monthly payroll calculations and payslips.
- Attendance reports and CSV export.
- Company settings, working days, holidays, and leave quota.
- Optional camera and GPS attendance verification settings.
- Company announcements and activity records.
- JSON data backup and restore.

### Employee

Employees have access to their own self-service dashboard, where they can:

- Check in and check out.
- View their attendance status and working hours.
- Review attendance history.
- Submit casual or sick leave requests.
- Check leave balances and request statuses.
- View their salary information and payslips.
- Read company announcements.
- Ask the Smart HR Helper questions about their own HR records.

## Main Features

### 1. Employee Management

Administrators can maintain employee records, including personal and employment details.

- Add, update, and remove employee records.
- Store name, email, phone, department, and designation.
- Set joining date and monthly salary.
- Manage active and inactive employee status.
- Search and filter the employee directory.

### 2. Attendance Management

Employees can record their attendance using check-in and check-out actions.

- Records check-in and check-out times.
- Allows one check-in per employee per day.
- Prevents check-out before check-in.
- Calculates total working hours from recorded timestamps.
- Marks late arrivals according to the configured office start time and grace period.
- Marks a completed shift shorter than five hours as a half day.
- Calculates absences for configured working days when no attendance or approved leave is recorded.
- Excludes configured non-working days and company holidays from absence calculations.

The late-arrival flag is stored separately from the attendance status, so late arrival information is retained even if the completed shift is classified as a half day.

### 3. Leave Management

Employees can submit leave applications, and administrators can manage those requests.

- Supports Casual Leave and Sick Leave.
- Records leave type, date range, and reason.
- Calculates leave duration using configured working days.
- Excludes company holidays and non-working days from the leave-day count.
- Prevents overlapping pending or approved leave requests.
- Enforces the annual leave quota configured by the administrator.
- Pending requests do not reduce the available leave balance.
- Approved requests consume leave balance; rejected requests do not.
- Displays the current status of each request.

### 4. Payroll and Payslips

HCM Lite calculates monthly salary using employee salary information and attendance records.

**Calculation**

```text
Per-Day Salary = Monthly Salary / Working Days in Selected Month

Deduction = Per-Day Salary × (Absent Days + 0.5 × Half Days)

Net Salary = Monthly Salary - Deduction
```

- Calculates per-day salary for the selected month.
- Applies deductions for absent days and half days.
- Treats approved leave as paid leave.
- Does not apply a deduction for a late arrival alone.
- Provides an individual monthly payslip.
- Supports printing or saving the payslip as PDF through the browser's print dialog.

### 5. Camera-Based Attendance Check

When enabled by the administrator, the camera verification feature can be used during attendance check-in.

- Requests camera permission from the browser.
- Displays a live camera preview.
- Uses face-detection support when available, with a canvas-based visual analysis fallback.
- Checks for a face-like presence in the camera guide area before allowing the verification flow to continue.

**Important:** This is a face-presence check, not secure biometric identity verification. It does not establish that the person in front of the camera is the employee whose account is being used.

### 6. GPS-Based Office Verification

The GPS verification feature checks whether an employee's device is within the office area configured by the administrator.

- Uses the browser Geolocation API to request device coordinates.
- Allows the administrator to set or capture office coordinates.
- Uses the configured office radius as the allowed distance.
- Calculates the distance between the device and office coordinates using the Haversine formula.
- Checks whether the device is within the configured radius.

GPS verification requires the user to grant location permission. Location accuracy depends on the device, browser, and environment.

### 7. Admin Dashboard and Analytics

The administrator dashboard provides an overview of workforce activity, including:

- Total employees.
- Present, late, absent, and on-leave counts.
- Pending leave requests.
- Attendance summaries and charts.
- Department-level employee information.
- Monthly workforce activity.

Dashboard figures are calculated from the records stored in the current company workspace.

### 8. Smart HR Helper

The application includes a rule-based conversational helper that answers supported questions using the HR data available in the current workspace.

Administrators can ask questions about:

- Employee counts.
- Today's attendance summary.
- Late and absent employees.
- Employees currently on leave.
- Pending leave requests.
- Department-wise employee counts.
- Monthly payroll information.

Employees can ask questions about:

- Their attendance status.
- Their recorded working hours.
- Their leave balance and request status.
- Their monthly attendance.
- Their salary information.

The helper is rule-based; it is not an external AI chatbot. Employee-facing queries are scoped to the signed-in employee's own records.

### 9. Company Settings and Workspace Management

- Create and manage company workspaces.
- Configure company name and office start time.
- Set attendance grace period.
- Configure weekly working days.
- Set annual leave quota.
- Add and manage company holidays.
- Configure office GPS coordinates and radius.
- Enable or disable camera and GPS verification.
- Export workspace data as a JSON backup.
- Restore data from a JSON backup.
- View activity records.

### 10. Reports and Other Interface Features

- Export attendance data to CSV.
- View monthly attendance reports.
- Print attendance reports and payslips.
- Switch between light and dark themes.
- Use the responsive interface on desktop, tablet, and mobile screens.
- View company announcements.

## Technology Stack

| Technology / API               | Usage                                          |
| ------------------------------ | ---------------------------------------------- |
| HTML5                          | Page structure and application screens         |
| CSS3                           | Layout, styling, responsive design, and themes |
| Vanilla JavaScript (ES6+)      | Application logic and interactions             |
| Browser LocalStorage           | Local data persistence                         |
| Chart.js                       | Dashboard charts and data visualization        |
| Web Crypto API                 | SHA-256 password hashing                       |
| MediaDevices API               | Camera access                                  |
| Canvas API                     | Camera image analysis fallback                 |
| Geolocation API                | Device location retrieval                      |
| Haversine formula              | Distance calculation for office geofencing     |
| Blob and browser download APIs | CSV and JSON file exports                      |
| Browser Print API              | Printable payslips and reports                 |

The application is built without a frontend framework or CSS framework.

## How It Works

1. **Create a company workspace:** Open the application and complete the initial setup by creating a company and administrator account.
2. **Add employees:** The administrator creates employee accounts and enters their employment details.
3. **Employee sign-in:** Employees access the application using their accounts and see their own dashboard.
4. **Record attendance:** Employees check in and check out. The application stores timestamps and calculates attendance information.
5. **Manage leave:** Employees submit leave requests. The administrator reviews and approves or rejects them.
6. **Calculate payroll:** The payroll module uses salary, working days, absences, half days, and approved leave records to calculate the monthly amount.
7. **Review reports:** Administrators use dashboard summaries, charts, CSV exports, and printable reports to review workforce activity.

## Project Structure

```text
hcm-lite/
│
├── index.html
│
├── pages/
│   ├── admin.html
│   ├── employee.html
│   ├── employees.html
│   ├── leaves.html
│   ├── payslip.html
│   └── settings.html
│
├── css/
│   ├── components.css
│   ├── print.css
│   ├── responsive.css
│   ├── style.css
│   └── variables.css
│
├── js/
│   ├── announcements.js
│   ├── app.js
│   ├── attendance.js
│   ├── auth.js
│   ├── camera.js
│   ├── charts.js
│   ├── demo_data.js
│   ├── employees.js
│   ├── geolocation.js
│   ├── helper.js
│   ├── leave.js
│   ├── payroll.js
│   ├── reports.js
│   ├── settings.js
│   ├── storage.js
│   └── ui.js
│
├── test_suite.js
└── README.md
```

## Getting Started

### Requirements

- A modern web browser.
- Git (to clone the repository).
- A local development server, such as the VS Code Live Server extension.

### Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/hashirdilmuradzai/hcm-lite.git
   ```

2. Open the project folder:

   ```bash
   cd hcm-lite
   ```

3. Open the folder in Visual Studio Code.

4. Start `index.html` using the Live Server extension or another local HTTP server.

5. Open the local URL shown by your development server in a browser.

6. Complete the initial company and administrator setup.

No package installation or backend server is required for the core application.

## Data Storage and Privacy

HCM Lite stores its application data in the browser's LocalStorage. Company workspaces use separate company-specific storage keys in the same browser.

Stored information can include:

- Company settings and workspace details.
- Administrator and employee records.
- Attendance records.
- Leave requests.
- Announcements and holidays.
- Activity logs.
- Current session and interface preferences.

Because the data is stored locally:

- Data does not automatically sync between different devices or browsers.
- Clearing browser data may permanently remove locally stored records.
- A user opening the application on another device will not automatically see the same records.
- JSON backup and restore are available to move or preserve workspace data.

## Security and Production Considerations

This project is a client-side application intended to demonstrate HR workflows. It should not be treated as a production-ready HR platform for sensitive employee records.

- LocalStorage data is accessible to scripts running in the same browser origin.
- Client-side role checks do not provide the security guarantees of server-side authorization.
- SHA-256 password hashing in the browser does not replace a secure server-side authentication system with an appropriate password-hashing algorithm.
- Camera presence checks are not biometric identity verification.
- Browser geolocation can be affected by device accuracy and should not be treated as tamper-proof proof of physical presence.
- There is no centralized database, server-side audit system, or automatic cross-device synchronization.

For production deployment, add a secure backend, centralized database, server-side authentication and authorization, validated attendance records, and appropriate privacy and data-protection controls.

## Browser Permissions

Some features require explicit browser permissions:

- **Camera:** Required when camera-based attendance verification is enabled.
- **Location:** Required when GPS-based office verification is enabled.

Camera and geolocation access generally require a secure context, such as HTTPS or localhost, and the user must grant the relevant permission.

## Contributing

Suggestions, bug reports, and improvements are welcome. You can open an issue or submit a pull request through the GitHub repository.

## Repository

**GitHub:** [hashirdilmuradzai/hcm-lite](https://github.com/hashirdilmuradzai/hcm-lite)
