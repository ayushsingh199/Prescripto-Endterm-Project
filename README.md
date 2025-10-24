# 🏥 Doctor Appointment Booking System – **Prescripto**

A complete **Doctor Appointment Booking Platform** built for Patients, Doctors, and Admins. Patients can explore doctors from multiple specializations and book appointments with online payment support. Doctors can manage their schedule and appointments, while Admins can manage doctors and platform data via a dedicated dashboard. The system supports secure authentication, cloud storage, and payment gateway integration.

---

## ✨ Features

### 👨‍⚕️ Patient Portal
- Browse doctors by specialization (Cardiologist, Gynecologist, Dentist, etc.)
- Book appointments with preferred time slots
- Make secure online payments
- Login / Signup with JWT Authentication
- Track appointment status
- Fully responsive UI

### 🩺 Doctor Dashboard
- Login with doctor credentials
- View all booked appointments
- Accept / Reject bookings
- Manage profile details

### 🛠️ Admin Dashboard
- Admin authentication
- Add / Update / Remove doctors
- Manage specializations
- Monitor all appointments
- View platform overview & analytics

---

## 🧰 Tech Stack

| Layer        | Technology |
|-------------|------------|
| **Frontend** | React + Vite |
| **Backend**  | Node.js + Express.js |
| **Database** | MongoDB |
| **Auth**     | JWT (JSON Web Token) |
| **Payments** | Stripe & Razorpay |
| **Storage**  | Cloudinary |

---

## 🔑 API Integrations & Services Used
- **Stripe Payment Gateway**
- **Razorpay Payment Gateway**
- **Cloudinary (for doctor images)**
- **JWT Auth**
- **MongoDB Atlas**

---

## 📌 How It Works (Booking Flow)

1. Patient registers & logs into the portal  
2. Browses doctors by category  
3. Selects doctor → chooses time slot → books an appointment  
4. Completes secure payment (Stripe/Razorpay)  
5. Appointment is confirmed & visible to Doctor  
6. Doctor manages acceptance / status  
7. Admin oversees the platform and doctors  

---

## ⚙️ Environment Variables – **Backend (.env)**

> 📌 These variables are required in your backend folder

CURRENCY = "INR"
JWT_SECRET = "greatstack"

Admin Panel Credentials

ADMIN_EMAIL = "admin@example.com
"
ADMIN_PASSWORD = "ayush123"

MongoDB Setup

MONGODB_URI = "mongodb+srv://ayushsingh0319:ayushsingh0319@cluster0.fdfvhac.mongodb.net"

Cloudinary Setup

CLOUDINARY_NAME = "dqno0khi2"
CLOUDINARY_API_KEY = "683476827446935"
CLOUDINARY_SECRET_KEY = "KecPTLwvos0Oj37-ke8m9xaVjuA"

Razorpay Payment Integration

RAZORPAY_KEY_ID = "------ Razorpay Key Id here ------"
RAZORPAY_KEY_SECRET = "------ Razorpay Key Secret here ------"

Stripe Payment Integration

STRIPE_SECRET_KEY="pk_test_51SLPKVEJ7LGDf5FkLru1WpwJGnJ8HEfy6nVg0E0WfddI8vo8gLjutuWXt1Plk0C8uIm2P2nWKr3FfwsMsXM5HBWY00dT1ctGx9"



---

## ⚙️ Environment Variables – **Frontend (.env)**

> 📌 These variables are required in your frontend folder

VITE_BACKEND_URL = "http://localhost:4000
"

---


---

## 🚀 Installation & Setup


```sh
1. Clone the repo
git clone <repo-url>
cd prescripto

2.Setup Backend
cd backend
npm install
npm start

3. Frontend
cd frontend
npm install
npm run dev

```




# 🧾 Future Improvements 

🩹 Doctor–Patient video consultation

📩 Email / SMS appointment reminders

💬 In-app chat system

⭐ Doctor rating & review system