# 🌿 CropVeda — Plant Disease Detection System

A web-based platform that helps farmers and students detect, log, and learn about plant diseases. Users can upload plant images, select the plant and disease type, and have their submissions reviewed by administrators.

---

## 📸 Features

### 👤 User
- Register and login securely (passwords are bcrypt-hashed)
- Submit plant disease detections with image upload
- Browse the **Plant Library** with disease information
- View a **Gallery** of submitted plant images
- Submit **Feedback**
- Check **Weather Tips** for crop care

### 🛠️ Admin
- Admin Dashboard with full oversight
- Verify and approve/reject submitted detections with comments
- Manage plants, diseases, and users
- View detailed reports
- Configure site settings

---

## 🗂️ Project Structure

```
plant_diseases_detection/
├── index.php               # Landing/home page
├── login.php               # Login for users and admins
├── register.php            # User & admin registration
├── dashboard.php           # User dashboard
├── detection.php           # Plant disease submission form
├── submit_detection.php    # Handles detection form submission
├── gallery.php             # Image gallery of detections
├── library.php             # Plant disease knowledge library
├── feedback.php            # User feedback form
├── weather_tips.php        # Weather-based crop tips
├── view_reports.php        # View detection reports
├── verify_diseases.php     # Admin: approve/reject detections
├── admin_dashboard.php     # Admin control panel
├── manage_diseases.php     # Admin: manage disease records
├── manage_plants.php       # Admin: manage plant records
├── manage_users.php        # Admin: manage users
├── site_settings.php       # Admin: site configuration
├── logout.php              # Session logout
├── db.php                  # Database connection
├── uploads/                # Uploaded plant images
└── plant_disease_system.sql # MySQL database schema & seed data
```

---

## 🛠️ Tech Stack

| Layer     | Technology          |
|-----------|---------------------|
| Frontend  | HTML, CSS, JavaScript |
| Backend   | PHP (procedural)    |
| Database  | MySQL / MariaDB     |
| Server    | Apache (XAMPP/LAMP) |
| Icons     | Font Awesome 6      |
| Fonts     | Google Fonts (Poppins) |

---

## ⚙️ Installation & Setup

### Prerequisites
- [XAMPP](https://www.apachefriends.org/) or any LAMP/WAMP stack
- PHP 8.x
- MySQL / MariaDB

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/cropveda.git
   ```

2. **Move files to your server root**
   ```bash
   # For XAMPP (Windows)
   cp -r cropveda/ C:/xampp/htdocs/plant_diseases_detection/

   # For XAMPP (Linux/macOS)
   cp -r cropveda/ /opt/lampp/htdocs/plant_diseases_detection/
   ```

3. **Import the database**
   - Open **phpMyAdmin** → Create a new database named `plant_disease_system`
   - Click **Import** → select `plant_disease_system.sql` → click **Go**

4. **Configure database credentials**

   Open `db.php` and update with your local credentials:
   ```php
   $host = "localhost";
   $user = "root";
   $pass = "your_password";
   $db   = "plant_disease_system";
   ```

5. **Start Apache & MySQL** in XAMPP and visit:
   ```
   http://localhost/plant_diseases_detection/
   ```

---

## 🔐 Default Admin Credentials

> ⚠️ Change these immediately after setup.

| Field    | Value                     |
|----------|---------------------------|
| Email    | *(set during registration)* |
| Role     | `admin`                   |

To create an admin, use the registration page and select **Admin** as the role.

---

## 🗃️ Database Tables

| Table        | Description                              |
|--------------|------------------------------------------|
| `users`      | Registered users                         |
| `admins`     | Admin accounts                           |
| `plants`     | Plant types (tomato, rice, wheat, etc.)  |
| `diseases`   | Disease records linked to plants         |
| `detections` | User-submitted detections with status    |
| `feedback`   | User feedback submissions                |

### Detection Status Flow
```
Submitted → pending → approved / rejected (with admin comment)
```

---

## 🌱 Supported Plants (Sample)

Apple · Banana · Chilli · Coconut · Corn · Cotton · Grapes · Mango · Onion · Papaya · Pomegranate · Potato · Rice · Sugarcane · Tomato · Wheat

---

## 📋 Known Limitations

- Disease detection is **manual** (admin-verified), not AI-based
- No email verification on registration
- Hardcoded DB credentials in `db.php` — use environment variables for production
- No CSRF protection on forms currently

---

## 🚀 Future Improvements

- [ ] Integrate ML model for automated disease prediction
- [ ] Email notifications for detection status updates
- [ ] Mobile-responsive design improvements
- [ ] REST API for mobile app integration
- [ ] Role-based middleware for cleaner access control

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you'd like to change.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 👨‍💻 Author

Built by **Vivaan** — © 2025 CropVeda
