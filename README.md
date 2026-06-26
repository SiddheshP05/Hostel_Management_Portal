<h1 align="center">🏨 Hostel Mate</h1>

<p align="center">
A Web-Based <b>Hostel Admission & Management Portal</b> for educational institutions
</p>

<p align="center">

![Java](https://img.shields.io/badge/Backend-Java-orange)
![JSP](https://img.shields.io/badge/Technology-JSP-blue)
![MySQL](https://img.shields.io/badge/Database-MySQL-green)
![HTML](https://img.shields.io/badge/Frontend-HTML5-red)
![CSS](https://img.shields.io/badge/Style-CSS3-purple)
![JavaScript](https://img.shields.io/badge/Script-JavaScript-yellow)

</p>

---

# 📌 Overview

**Hostel Mate** is a full-stack web application designed to **digitize and automate the hostel admission process** in educational institutions.

The system replaces manual paperwork with a **secure and transparent digital portal** where:

### 👨‍🎓 Students

* Apply for hostel accommodation
* Track application status
* Pay hostel fees
* View room allocation
* Download payment receipts

### 👨‍💼 Administrators

* Review hostel applications
* Approve / reject requests
* Allocate rooms
* Monitor hostel occupancy
* Manage student records

---

# 🏗 System Architecture

The portal follows a **3-Tier Architecture**.

```
Client (Browser)
      │
      ▼
Frontend (HTML, CSS, JavaScript)
      │
      ▼
Backend (JSP + Java + Apache Tomcat)
      │
      ▼
Database (MySQL)
```

This architecture improves:

✔ Security
✔ Maintainability
✔ Scalability

---

# ⚙️ Technologies Used

| Technology    | Purpose                |
| ------------- | ---------------------- |
| HTML5         | Page structure         |
| CSS3          | UI styling             |
| JavaScript    | Client-side validation |
| JSP           | Backend web pages      |
| Java          | Business logic         |
| JDBC          | Database connectivity  |
| MySQL         | Database               |
| Apache Tomcat | Web Server             |

---

# 📂 Project Structure

```text
HostelManagementPortal/
│
├── nbproject/                # NetBeans configuration
│
├── src/
│   └── conf/                 # Server configuration files
│
├── web/
│   ├── admin_pages/          # Admin JSP pages
│   ├── student_pages/        # Student JSP pages
│   └── jsp_files/            # Common JSP files
│
├── build.xml                 # Build configuration
├── .gitignore
└── README.md
```

---

# 🗄 Database

The system uses a **MySQL relational database**.

Main tables:

* `student_auth`
* `student_profiles`
* `applications`
* `room`
* `room_allocations`
* `fees`
* `hostels`
* `rector`

Database script available in:

```
Database.txt
```

---

# 🖥 Admin Portal

<p align="center">
<img src="images/Admin_Dashboard.png" width="45%" />
<img src="images/admin_applications.png" width="45%" />
</p>

<p align="center">
<img src="images/admin_rooms.png" width="45%" />
<img src="images/admin_StudentList.png" width="45%" />
</p>

<p align="center">
<img src="images/adminview_studentdetails.png" width="70%" />
</p>

---

# 👨‍🎓 Student Portal

<p align="center">
<img src="images/Student_dashboard.png" width="45%" />
<img src="images/student_apply.png" width="45%" />
</p>

<p align="center">
<img src="images/Student_AppStatus.png" width="45%" />
<img src="images/Student_payment.png" width="45%" />
</p>

---

# 🔧 Setup Instructions

### 1️⃣ Clone Repository

```
git clone https://github.com/OmkarP1919/HostelManagementPortal.git
```

---

### 2️⃣ Import Database

Run the SQL script in MySQL:

```
Database.txt
```

---

### 3️⃣ Configure Database

Update database credentials inside your JSP connection file.

Example:

```
String url = "jdbc:mysql://localhost:3306/hamp";
String user = "root";
String password = "yourpassword";
```

---

### 4️⃣ Deploy Project

1. Open project in **NetBeans / Eclipse**
2. Configure **Apache Tomcat Server**
3. Run the project

Open in browser:

```
http://localhost:8080/HostelManagementPortal
```

---

# 📖 Author

**Omkar Potangale**

🔗 Portfolio
https://omkarpotangale.tech

📧 Email
[omkarpotangale@gmail.com](mailto:omkarpotangale@gmail.com)

🔗 LinkedIn
https://www.linkedin.com/in/omkarpotangale/

---

<p align="center">
© 2026 Omkar Potangale
</p>
