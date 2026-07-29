# CropVeda 🌿 - Plant Disease Detection System

CropVeda is a comprehensive Plant Disease Detection System that helps users identify and manage plant diseases. Originally built with PHP and MySQL, this project has been modernized and migrated to a powerful FastAPI (Python) backend and a responsive React frontend, backed by MongoDB.

## 🚀 Features

- **User Authentication**: Secure JWT-based registration and login system with Role-Based Access Control (Admin/User).
- **Disease Detection**: Submit plant images for disease detection and analysis.
- **Admin Verification**: Administrators can review, approve, or reject user-submitted disease detections with comments.
- **Plant Library & Gallery**: Browse a comprehensive library of plants, diseases, and a gallery of user submissions.
- **Feedback & Weather Tips**: Users can provide feedback and view localized weather tips for crop management.
- **Admin Dashboard**: Full CRUD management for Plants, Diseases, and Users. Includes aggregate reports and site settings (e.g., maintenance mode).

## 🛠️ Tech Stack

**Backend:**
- **Framework**: FastAPI (Python)
- **Database**: MongoDB (via `motor` and `pymongo`)
- **Authentication**: JWT, bcrypt (`passlib`, `python-jose`)
- **Machine Learning**: Scikit-Learn, XGBoost, OpenCV, Pillow (for image processing/ML tasks)

**Frontend:**
- **Framework**: React 18
- **Build Tool**: Vite
- **Routing**: React Router DOM
- **HTTP Client**: Axios
- **Styling**: Vanilla CSS

## 📁 Project Structure

```
crop-veda-python/
│
├── backend/                  # FastAPI Application
│   ├── app/                  # Application core (routers, models, DB setup)
│   ├── ml/                   # Machine learning models and scripts
│   ├── uploads/              # Uploaded user images
│   ├── requirements.txt      # Python dependencies
│   └── load_test.py / test_api.py # Testing scripts
│
├── frontend/                 # React Frontend
│   ├── src/                  # React components, pages, api, context
│   ├── public/               # Static assets
│   ├── index.html            # Main HTML file
│   ├── package.json          # Node dependencies
│   └── vite.config.js        # Vite configuration
│
├── migrate_data.py           # Migration script (MySQL to MongoDB)
└── CHANGELOG.md              # Details of the PHP to Python migration
```

## ⚙️ Setup and Installation

### Prerequisites
- Python 3.9+
- Node.js 18+
- MongoDB (Running locally or via Atlas)

### 1. Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Create and activate a virtual environment (optional but recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Set up environment variables (if required, check for a `.env` file in the `backend` directory).
5. Start the FastAPI server:
   ```bash
   uvicorn app.main:app --reload
   ```
   *The backend will run at `http://127.0.0.1:8000`. You can view the interactive API documentation at `http://127.0.0.1:8000/docs`.*

### 2. Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
   *The frontend will run at `http://localhost:5173`.*

## 🔄 Data Migration

If you are migrating from the old PHP+MySQL version:
1. Ensure your MySQL database is running and accessible.
2. Run the migration script located in the root directory:
   ```bash
   python migrate_data.py
   ```
   *This script safely merges plant tables and transfers users, diseases, and detections to MongoDB while maintaining password hash compatibility (no forced password resets).*
