# 🎓 الطالب المميز

> منصة تعليمية عربية لطلاب الصف الثاني الثانوي في مصر

## ✨ المميزات
- 📚 دروس تعليمية شاملة
- 📝 امتحانات إلكترونية بتصحيح تلقائي
- 📊 متابعة النتائج والدرجات
- 📱 تصميم متجاوب (موبايل/تابلت/كمبيوتر)
- 🔐 نظام تسجيل ودخول آمن

## 🛠️ التقنيات
React • Node.js • Express • MongoDB • Tailwind CSS

## 🚀 التشغيل

### Backend
```bash
cd backend
npm install
npm run dev
cd frontend
npm install
npm run dev

---

# 📄 2. `.gitignore` (في الجذر)

```gitignore
node_modules/
.env
.env.local
dist/
build/
*.log
.vscode/
.idea/
.DS_Store
Thumbs.db
MIT License

Copyright (c) 2024 El-Talib El-Momayaz

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
{
  "name": "el-talib-backend",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  },
  "dependencies": {
    "bcryptjs": "^2.4.3",
    "cors": "^2.8.5",
    "dotenv": "^16.3.1",
    "express": "^4.18.2",
    "jsonwebtoken": "^9.0.2",
    "mongoose": "^8.0.0"
  },
  "devDependencies": {
    "nodemon": "^3.0.1"
  }
}
PORT=5000
MONGO_URI=mongodb+srv://USERNAME:PASSWORD@cluster0.xxxxx.mongodb.net/eltalib
JWT_SECRET=change_this_to_a_long_random_secret_key_2024
const express = require('express');
const mongoose = require('mongoose');
const cors = require('cors');
require('dotenv').config();

const app = express();
app.use(cors());
app.use(express.json());

app.use('/api/auth', require('./routes/auth'));
app.use('/api/lessons', require('./routes/lessons'));
app.use('/api/exams', require('./routes/exams'));
app.use('/api/results', require('./routes/results'));

app.get('/', (req, res) => {
  res.json({ message: 'منصة الطالب المميز - API يعمل ✅' });
});

mongoose.connect(process.env.MONGO_URI)
  .then(() => console.log('✅ Database connected'))
  .catch(err => console.error('❌ DB Error:', err));

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => console.log(`🚀 Server running on port ${PORT}`));
const jwt = require('jsonwebtoken');

const auth = (req, res, next) => {
  const token = req.header('Authorization')?.replace('Bearer ', '');
  if (!token) return res.status(401).json({ message: 'غير مصرح' });
  try {
    req.user = jwt.verify(token, process.env.JWT_SECRET);
    next();
  } catch {
    res.status(401).json({ message: 'توكن غير صالح' });
  }
};

auth.adminOnly = (req, res, next) => {
  if (req.user.role !== 'admin')
    return res.status(403).json({ message: 'صلاحيات الأدمن فقط' });
  next();
};

module.exports = auth;
const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
  name: { type: String, required: true },
  email: { type: String, required: true, unique: true },
  password: { type: String, required: true },
  role: { type: String, enum: ['student', 'admin'], default: 'student' }
}, { timestamps: true });

module.exports = mongoose.model('User', userSchema);
const mongoose = require('mongoose');

const lessonSchema = new mongoose.Schema({
  title: { type: String, required: true },
  description: String,
  videoUrl: String,
  content: String,
  order: { type: Number, default: 0 }
}, { timestamps: true });

module.exports = mongoose.model('Lesson', lessonSchema);
const mongoose = require('mongoose');

const questionSchema = new mongoose.Schema({
  question: { type: String, required: true },
  options: [String],
  correctAnswer: { type: Number, required: true }
});

const examSchema = new mongoose.Schema({
  title: { type: String, required: true },
  description: String,
  duration: { type: Number, default: 30 },
  questions: [questionSchema],
  isActive: { type: Boolean, default: true }
}, { timestamps: true });

module.exports = mongoose.model('Exam', examSchema);
const mongoose = require('mongoose');

const resultSchema = new mongoose.Schema({
  student: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
  exam: { type: mongoose.Schema.Types.ObjectId, ref: 'Exam', required: true },
  answers: [Number],
  score: { type: Number, required: true },
  totalQuestions: Number,
  percentage: Number,
  submittedAt: { type: Date, default: Date.now }
});

module.exports = mongoose.model('Result', resultSchema);
const express = require('express');
const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');
const User = require('../models/User');
const router = express.Router();

router.post('/register', async (req, res) => {
  try {
    const { name, email, password } = req.body;
    const exists = await User.findOne({ email });
    if (exists) return res.status(400).json({ message: 'البريد مسجل بالفعل' });

    const hashed = await bcrypt.hash(password, 10);
    const user = await User.create({ name, email, password: hashed });

    const token = jwt.sign(
      { id: user._id, role: user.role, name: user.name },
      process.env.JWT_SECRET,
      { expiresIn: '7d' }
    );

    res.status(201).json({
      token,
      user: { id: user._id, name: user.name, email: user.email, role: user.role }
    });
  } catch (err) {
    res.status(500).json({ message: 'خطأ في التسجيل', error: err.message });
  }
});

router.post('/login', async (req, res) => {
  try {
    const { email, password } = req.body;
    const user = await User.findOne({ email });
    if (!user) return res.status(400).json({ message: 'بيانات غير صحيحة' });

    const valid = await bcrypt.compare(password, user.password);
    if (!valid) return res.status(400).json({ message: 'بيانات غير صحيحة' });

    const token = jwt.sign(
      { id: user._id, role: user.role, name: user.name },
      process.env.JWT_SECRET,
      { expiresIn: '7d' }
    );

    res.json({
      token,
      user: { id: user._id, name: user.name, email: user.email, role: user.role }
    });
  } catch (err) {
    res.status(500).json({ message: 'خطأ في الدخول', error: err.message });
  }
});

module.exports = router;
const express = require('express');
const Lesson = require('../models/Lesson');
const auth = require('../middleware/auth');
const router = express.Router();

router.get('/', auth, async (req, res) => {
  const lessons = await Lesson.find().sort('order');
  res.json(lessons);
});

router.get('/:id', auth, async (req, res) => {
  const lesson = await Lesson.findById(req.params.id);
  if (!lesson) return res.status(404).json({ message: 'الدرس غير موجود' });
  res.json(lesson);
});

router.post('/', auth, auth.adminOnly, async (req, res) => {
  const lesson = await Lesson.create(req.body);
  res.status(201).json(lesson);
});

router.put('/:id', auth, auth.adminOnly, async (req, res) => {
  const lesson = await Lesson.findByIdAndUpdate(req.params.id, req.body, { new: true });
  res.json(lesson);
});

router.delete('/:id', auth, auth.adminOnly, async (req, res) => {
  await Lesson.findByIdAndDelete(req.params.id);
  res.json({ message: 'تم الحذف' });
});

module.exports = router;
const express = require('express');
const Exam = require('../models/Exam');
const Result = require('../models/Result');
const auth = require('../middleware/auth');
const router = express.Router();

router.get('/', auth, async (req, res) => {
  const exams = await Exam.find({ isActive: true });
  res.json(exams.map(e => ({
    _id: e._id, title: e.title, description: e.description,
    duration: e.duration, totalQuestions: e.questions.length
  })));
});

router.get('/:id', auth, async (req, res) => {
  const exam = await Exam.findById(req.params.id);
  if (!exam) return res.status(404).json({ message: 'الامتحان غير موجود' });
  res.json({
    _id: exam._id, title: exam.title, duration: exam.duration,
    questions: exam.questions.map(q => ({
      _id: q._id, question: q.question, options: q.options
    }))
  });
});

router.post('/:id/submit', auth, async (req, res) => {
  try {
    const exam = await Exam.findById(req.params.id);
    if (!exam) return res.status(404).json({ message: 'الامتحان غير موجود' });

    const { answers } = req.body;
    let score = 0;
    exam.questions.forEach((q, i) => { if (answers[i] === q.correctAnswer) score++; });
    const percentage = Math.round((score / exam.questions.length) * 100);

    const result = await Result.create({
      student: req.user.id, exam: exam._id, answers,
      score, totalQuestions: exam.questions.length, percentage
    });

    res.json({
      resultId: result._id, score,
      totalQuestions: exam.questions.length, percentage,
      correctAnswers: exam.questions.map(q => q.correctAnswer)
    });
  } catch (err) {
    res.status(500).json({ message: 'خطأ في التسليم', error: err.message });
  }
});

router.post('/', auth, auth.adminOnly, async (req, res) => {
  const exam = await Exam.create(req.body);
  res.status(201).json(exam);
});

router.delete('/:id', auth, auth.adminOnly, async (req, res) => {
  await Exam.findByIdAndDelete(req.params.id);
  res.json({ message: 'تم الحذف' });
});

module.exports = router;
const express = require('express');
const Result = require('../models/Result');
const auth = require('../middleware/auth');
const router = express.Router();

router.get('/my', auth, async (req, res) => {
  const results = await Result.find({ student: req.user.id })
    .populate('exam', 'title').sort('-submittedAt');
  res.json(results);
});

router.get('/all', auth, auth.adminOnly, async (req, res) => {
  const results = await Result.find()
    .populate('student', 'name email')
    .populate('exam', 'title')
    .sort('-submittedAt');
  res.json(results);
});

module.exports = router;
{
  "name": "el-talib-frontend",
  "private": true,
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "axios": "^1.6.0",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^6.20.0"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.2.0",
    "autoprefixer": "^10.4.16",
    "postcss": "^8.4.32",
    "tailwindcss": "^3.3.6",
    "vite": "^5.0.0"
  }
}
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  server: { port: 3000 }
});
export default {
  content: ["./index.html", "./src/**/*.{js,jsx}"],
  theme: {
    extend: {
      colors: { primary: '#1e40af', accent: '#f59e0b' },
      fontFamily: { arabic: ['Cairo', 'sans-serif'] }
    }
  },
  plugins: []
};
export default {
  plugins: { tailwindcss: {}, autoprefixer: {} }
};
<!DOCTYPE html>
<html lang="ar" dir="rtl">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>الطالب المميز</title>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700&display=swap" rel="stylesheet">
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
import React from 'react';
import ReactDOM from 'react-dom/client';
import { BrowserRouter } from 'react-router-dom';
import { AuthProvider } from './context/AuthContext';
import App from './App';
import './index.css';

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <BrowserRouter>
      <AuthProvider>
        <App />
      </AuthProvider>
    </BrowserRouter>
  </React.StrictMode>
);
@tailwind base;
@tailwind components;
@tailwind utilities;

body {
  font-family: 'Cairo', sans-serif;
  direction: rtl;
}
import axios from 'axios';

const API = axios.create({ baseURL: 'http://localhost:5000/api' });

API.interceptors.request.use(config => {
  const token = localStorage.getItem('token');
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

export default API;
import { Routes, Route, Navigate } from 'react-router-dom';
import { useAuth } from './context/AuthContext';
import Navbar from './components/Navbar';
import Home from './pages/Home';
import Register from './pages/Register';
import Login from './pages/Login';
import Dashboard from './pages/Dashboard';
import Lessons from './pages/Lessons';
import Exams from './pages/Exams';
import Results from './pages/Results';
import Admin from './pages/Admin';

function ProtectedRoute({ children }) {
  const { user, loading } = useAuth();
  if (loading) return <div className="p-8 text-center">جاري التحميل...</div>;
  return user ? children : <Navigate to="/login" />;
}

function AdminRoute({ children }) {
  const { user, loading } = useAuth();
  if (loading) return <div className="p-8 text-center">جاري التحميل...</div>;
  if (!user) return <Navigate to="/login" />;
  if (user.role !== 'admin') return <Navigate to="/dashboard" />;
  return children;
}

export default function App() {
  return (
    <div className="min-h-screen bg-gray-50">
      <Navbar />
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/register" element={<Register />} />
        <Route path="/login" element={<Login />} />
        <Route path="/dashboard" element={<ProtectedRoute><Dashboard /></ProtectedRoute>} />
        <Route path="/lessons" element={<ProtectedRoute><Lessons /></ProtectedRoute>} />
        <Route path="/exams" element={<ProtectedRoute><Exams /></ProtectedRoute>} />
        <Route path="/results" element={<ProtectedRoute><Results /></ProtectedRoute>} />
        <Route path="/admin" element={<AdminRoute><Admin /></AdminRoute>} />
      </Routes>
    </div>
  );
}
import { createContext, useContext, useState, useEffect } from 'react';

const AuthContext = createContext();

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const saved = localStorage.getItem('user');
    const token = localStorage.getItem('token');
    if (saved && token) setUser(JSON.parse(saved));
    setLoading(false);
  }, []);

  const login = (userData, token) => {
    localStorage.setItem('token', token);
    localStorage.setItem('user', JSON.stringify(userData));
    setUser(userData);
  };

  const logout = () => {
    localStorage.clear();
    setUser(null);
  };

  return (
    <AuthContext.Provider value={{ user, login, logout, loading }}>
      {children}
    </AuthContext.Provider>
  );
}

export const useAuth = () => useContext(AuthContext);
import { Link, useNavigate } from 'react-router-dom';
import { useAuth } from '../context/AuthContext';

export default function Navbar() {
  const { user, logout } = useAuth();
  const navigate = useNavigate();

  const handleLogout = () => {
    logout();
    navigate('/');
  };

  return (
    <nav className="bg-white shadow sticky top-0 z-50">
      <div className="max-w-6xl mx-auto px-4 py-3 flex justify-between items-center flex-wrap gap-2">
        <Link to="/" className="text-xl font-bold text-primary">🎓 الطالب المميز</Link>
        <div className="flex items-center gap-3 flex-wrap">
          {user ? (
            <>
              <Link to="/dashboard" className="text-gray-700 hover:text-primary text-sm">لوحتي</Link>
              <Link to="/lessons" className="text-gray-700 hover:text-primary text-sm">الدروس</Link>
              <Link to="/exams" className="text-gray-700 hover:text-primary text-sm">الامتحانات</Link>
              <Link to="/results" className="text-gray-700 hover:text-primary text-sm">نتائجي</Link>
              {user.role === 'admin' && (
                <Link to="/admin" className="text-accent font-bold hover:underline text-sm">لوحة الأدمن</Link>
              )}
              <button onClick={handleLogout} className="bg-red-500 text-white px-4 py-2 rounded-lg hover:bg-red-600 text-sm">خروج</button>
            </>
          ) : (
            <>
              <Link to="/login" className="text-gray-700 hover:text-primary text-sm">دخول</Link>
              <Link to="/register" className="bg-primary text-white px-4 py-2 rounded-lg hover:bg-blue-800 text-sm">سجل</Link>
            </>
          )}
        </div>
      </div>
    </nav>
  );
}
import { Link } from 'react-router-dom';
import { useAuth } from '../context/AuthContext';

export default function Home() {
  const { user } = useAuth();

  return (
    <div>
      <section className="bg-gradient-to-l from-primary to-blue-700 text-white py-20 px-4">
        <div className="max-w-4xl mx-auto text-center">
          <h1 className="text-4xl md:text-6xl font-bold mb-4">منصة الطالب المميز 🎓</h1>
          <p className="text-xl md:text-2xl mb-8 opacity-90">طريقك للتفوق في الصف الثاني الثانوي</p>
          {!user && (
            <div className="flex gap-4 justify-center flex-wrap">
              <Link to="/register" className="bg-accent text-white px-8 py-3 rounded-lg font-bold hover:bg-amber-600 transition">ابدأ الآن</Link>
              <Link to="/login" className="bg-white text-primary px-8 py-3 rounded-lg font-bold hover:bg-gray-100 transition">تسجيل الدخول</Link>
            </div>
          )}
        </div>
      </section>

      <section className="max-w-6xl mx-auto py-16 px-4">
        <h2 className="text-3xl font-bold text-center mb-12">ماذا نقدم؟</h2>
        <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
          {[
            { icon: '📚', title: 'دروس شاملة', desc: 'شرح وافي لكل أجزاء المنهج' },
            { icon: '📝', title: 'امتحانات إلكترونية', desc: 'اختبر نفسك مع تصحيح فوري' },
            { icon: '📊', title: 'متابعة النتائج', desc: 'اعرف مستواك ودرجاتك أول بأول' }
          ].map((f, i) => (
            <div key={i} className="bg-white p-8 rounded-xl shadow-lg hover:shadow-xl transition text-center">
              <div className="text-5xl mb-4">{f.icon}</div>
              <h3 className="text-xl font-bold mb-2">{f.title}</h3>
              <p className="text-gray-600">{f.desc}</p>
            </div>
          ))}
        </div>
      </section>

      <section className="bg-gray-50 py-16 px-4">
        <div className="max-w-lg mx-auto bg-white rounded-2xl shadow-xl p-8 text-center border-4 border-accent">
          <h2 className="text-2xl font-bold mb-4">الاشتراك الشهري</h2>
          <div className="text-5xl font-bold text-primary mb-2">50 <span className="text-2xl">جنيه/شهر</span></div>
          <ul className="text-right my-6 space-y-2">
            <li>✅ كل الدروس</li>
            <li>✅ كل الامتحانات</li>
            <li>✅ متابعة النتائج</li>
            <li>✅ دعم فني</li>
          </ul>
          <Link to="/register" className="block bg-accent text-white py-3 rounded-lg font-bold hover:bg-amber-600 transition">اشترك الآن</Link>
        </div>
      </section>
    </div>
  );
}
import { useState } from 'react';
import { useNavigate, Link } from 'react-router-dom';
import API from '../api';
import { useAuth } from '../context/AuthContext';

export default function Register() {
  const [form, setForm] = useState({ name: '', email: '', password: '' });
  const [error, setError] = useState('');
  const { login } = useAuth();
  const navigate = useNavigate();

  const submit = async (e) => {
    e.preventDefault();
    try {
      const { data } = await API.post('/auth/register', form);
      login(data.user, data.token);
      navigate('/dashboard');
    } catch (err) {
      setError(err.response?.data?.message || 'حدث خطأ');
    }
  };

  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-50 px-4 py-8">
      <div className="bg-white p-8 rounded-2xl shadow-xl w-full max-w-md">
        <h2 className="text-3xl font-bold text-center mb-6 text-primary">إنشاء حساب</h2>
        {error && <div className="bg-red-100 text-red-700 p-3 rounded mb-4">{error}</div>}
        <form onSubmit={submit} className="space-y-4">
          <input type="text" placeholder="الاسم الكامل" required
            className="w-full border rounded-lg px-4 py-3 focus:outline-none focus:border-primary"
            onChange={e => setForm({...form, name: e.target.value})} />
          <input type="email" placeholder="البريد الإلكتروني" required
            className="w-full border rounded-lg px-4 py-3 focus:outline-none focus:border-primary"
            onChange={e => setForm({...form, email: e.target.value})} />
          <input type="password" placeholder="كلمة المرور" required minLength={6}
            className="w-full border rounded-lg px-4 py-3 focus:outline-none focus:border-primary"
            onChange={e => setForm({...form, password: e.target.value})} />
          <button className="w-full bg-primary text-white py-3 rounded-lg font-bold hover:bg-blue-800 transition">تسجيل</button>
        </form>
        <p className="text-center mt-4 text-gray-600">
          عندك حساب؟ <Link to="/login" className="text-primary font-bold">دخول</Link>
        </p>
      </div>
    </div>
  );
}
import { useState } from 'react';
import { useNavigate, Link } from 'react-router-dom';
import API from '../api';
import { useAuth } from '../context/AuthContext';

export default function Login() {
  const [form, setForm] = useState({ email: '', password: '' });
  const [error, setError] = useState('');
  const { login } = useAuth();
  const navigate = useNavigate();

  const submit = async (e) => {
    e.preventDefault();
    try {
      const { data } = await API.post('/auth/login', form);
      login(data.user, data.token);
      navigate(data.user.role === 'admin' ? '/admin' : '/dashboard');
    } catch (err) {
      setError(err.response?.data?.message || 'بيانات خاطئة');
    }
  };

  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-50 px-4 py-8">
      <div className="bg-white p-8 rounded-2xl shadow-xl w-full max-w-md">
        <h2 className="text-3xl font-bold text-center mb-6 text-primary">تسجيل الدخول</h2>
        {error && <div className="bg-red-100 text-red-700 p-3 rounded mb-4">{error}</div>}
        <form onSubmit={submit} className="space-y-4">
          <input type="email" placeholder="البريد الإلكتروني" required
            className="w-full border rounded-lg px-4 py-3 focus:outline-none focus:border-primary"
            onChange={e => setForm({...form, email: e.target.value})} />
          <input type="password" placeholder="كلمة المرور" required
            className="w-full border rounded-lg px-4 py-3 focus:outline-none focus:border-primary"
            onChange={e => setForm({...form, password: e.target.value})} />
          <button className="w-full bg-primary text-white py-3 rounded-lg font-bold hover:bg-blue-800 transition">دخول</button>
        </form>
        <p className="text-center mt-4 text-gray-600">
          ماعندكش حساب؟ <Link to="/register" className="text-primary font-bold">سجل الآن</Link>
        </p>
      </div>
    </div>
  );
}
import { useEffect, useState } from 'react';
import { Link } from 'react-router-dom';
import API from '../api';
import { useAuth } from '../context/AuthContext';

export default function Dashboard() {
  const { user } = useAuth();
  const [results, setResults] = useState([]);

  useEffect(() => {
    API.get('/results/my').then(res => setResults(res.data)).catch(() => {});
  }, []);

  return (
    <div className="max-w-6xl mx-auto p-4 md:p-8">
      <h1 className="text-3xl font-bold mb-2">أهلاً، {user?.name} 👋</h1>
      <p className="text-gray-600 mb-8">ابدأ رحلتك التعليمية</p>

      <div className="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
        <Link to="/lessons" className="bg-gradient-to-l from-primary to-blue-700 text-white p-6 rounded-xl shadow-lg hover:shadow-xl transition">
          <div className="text-4xl mb-2">📚</div>
          <h3 className="text-xl font-bold">الدروس</h3>
          <p className="opacity-90">تصفح كل الدروس</p>
        </Link>
        <Link to="/exams" className="bg-gradient-to-l from-accent to-amber-600 text-white p-6 rounded-xl shadow-lg hover:shadow-xl transition">
          <div className="text-4xl mb-2">📝</div>
          <h3 className="text-xl font-bold">الامتحانات</h3>
          <p className="opacity-90">اختبر نفسك</p>
        </Link>
        <Link to="/results" className="bg-gradient-to-l from-green-600 to-green-700 text-white p-6 rounded-xl shadow-lg hover:shadow-xl transition">
          <div className="text-4xl mb-2">📊</div>
          <h3 className="text-xl font-bold">نتائجي</h3>
          <p className="opacity-90">{results.length} امتحان</p>
        </Link>
      </div>

      <div className="bg-white p-6 rounded-xl shadow">
        <h2 className="text-xl font-bold mb-4">آخر النتائج</h2>
        {results.length === 0 ? (
          <p className="text-gray-500">لم تقدم أي امتحان بعد</p>
        ) : (
          <div className="space-y-2">
            {results.slice(0, 5).map(r => (
              <div key={r._id} className="flex justify-between p-3 bg-gray-50 rounded">
                <span>{r.exam?.title}</span>
                <span className="font-bold text-primary">{r.percentage}%</span>
              </div>
            ))}
          </div>
        )}
      </div>
    </div>
  );
}
import { useEffect, useState } from 'react';
import API from '../api';

export default function Lessons() {
  const [lessons, setLessons] = useState([]);
  const [selected, setSelected] = useState(null);

  useEffect(() => {
    API.get('/lessons').then(res => setLessons(res.data));
  }, []);

  if (selected) {
    return (
      <div className="max-w-4xl mx-auto p-4 md:p-8">
        <button onClick={() => setSelected(null)} className="text-primary mb-4 font-bold">← رجوع</button>
        <h1 className="text-3xl font-bold mb-4">{selected.title}</h1>
        {selected.videoUrl && (
          <div className
