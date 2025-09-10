# 8mbets-mvp-auth-wallet

**MVP: User Authentication + Wallet (Bangla UI)**  
এটি একটি মিনিমাম ভায়েবল প্রোডাক্ট (MVP) প্রজেক্ট যেখানে ব্যবহারকারীরা:
- নতুন অ্যাকাউন্ট রেজিস্টার করতে পারবে ✅  
- লগইন / লগআউট করতে পারবে ✅  
- তাদের ওয়ালেট ব্যালেন্স দেখতে পারবে ✅  
- ডিপোজিট / উইথড্র (সিমুলেটেড) করতে পারবে ✅  

---

## 🚀 টেক স্ট্যাক

- **Backend:** Node.js (Express), PostgreSQL, JWT Authentication  
- **Frontend:** Next.js (React), Tailwind CSS, Bangla UI  
- **Database:** PostgreSQL  
- **Containerization:** Docker + docker-compose  
- **Deployment Ready:** Render (Backend) + Vercel (Frontend)  

---

## 📂 ফোল্ডার স্ট্রাকচার

8mbets-mvp-auth-wallet/ │── backend/              # Node.js + Express + PostgreSQL │   │── src/ │   │   ├── index.js │   │   ├── routes/ │   │   ├── controllers/ │   │   ├── models/ │   │   └── migrations/ │   │── package.json │   │── Dockerfile │ │── frontend/             # Next.js + Tailwind Bangla UI │   │── pages/ │   │── components/ │   │── public/ │   │── package.json │   │── next.config.js │   │── Dockerfile │ │── docker-compose.yml    # Backend + Frontend + PostgreSQL │── README.md             # প্রজেক্ট ডকুমেন্টেশন │── .gitignore │── .github/ │   └── workflows/ │       └── ci.yml        # GitHub Actions CI/CD

---

## ⚙️ লোকাল সেটআপ

### 1. রিপো ক্লোন করুন
```bash
git clone https://github.com/SiteAiofficebd/8mbets-mvp-auth-wallet.git
cd 8mbets-mvp-auth-wallet

2. .env ফাইল তৈরি করুন

Backend (backend/.env)

DATABASE_URL=postgres://postgres:postgres@db:5432/mvp
JWT_SECRET=your_jwt_secret
PORT=4000

Frontend (frontend/.env.local)

NEXT_PUBLIC_API_URL=http://localhost:4000

3. Docker দিয়ে রান করুন

docker-compose up --build

4. মাইগ্রেশন চালান (প্রথমবারের জন্য)

docker exec -it backend npm run migrate


---

🌐 অ্যাপ রান হলে

Frontend → http://localhost:3000

Backend → http://localhost:4000

PostgreSQL → localhost:5432



---

📌 ডেভেলপমেন্ট কমান্ড

Backend

cd backend
npm install
npm run dev

Frontend

cd frontend
npm install
npm run dev


---

✅ ফিচার লিস্ট (MVP)

[x] User Registration (Bangla form)

[x] User Login (JWT authentication)

[x] Wallet Balance view

[x] Deposit (সিমুলেটেড)

[x] Withdraw (সিমুলেটেড)

[ ] OTP Login (পরের ধাপে যোগ হবে)

[ ] Real Payment Gateway (পরের ধাপে যোগ হবে)

[ ] Admin Dashboard (পরের ধাপে যোগ হবে)



---

🤖 GitHub Actions (CI/CD)

.github/workflows/ci.yml → CI pipeline

Backend build + test

Frontend build



---

🔮 Future Roadmap

OTP login (SMS integration)

Payment Gateway (bKash / Nagad / Stripe)

Admin Panel (user management, wallet transactions)

Production Deploy (Render + Vercel)



---

👨‍💻 Maintainer

SiteAiOfficeBD
GitHub: SiteAiofficebd

---

আপনি এই `README.md` সরাসরি রিপোতে পেস্ট করলে সব সুন্দরভাবে সাজানো থাকবে।  

👉 চাইলে আমি এখনই **`.gitignore` + `docker-compose.yml` + GitHub Actions (ci.yml)** ফাইলও তৈরি করে দিতে পারি। আপনি কি সেটা চান?

