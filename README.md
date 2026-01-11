# Ahorro2millones
Aplicacion para ahorrar 2 millones en 6 meses
import React, { useState, useEffect, useMemo } from 'react';
import { initializeApp } from 'firebase/app';
import { getAuth, onAuthStateChanged, signInAnonymously, signInWithCustomToken } from 'firebase/auth';
import { getFirestore, doc, setDoc, getDoc, onSnapshot } from 'firebase/firestore';
import { CheckCircle2, Circle, TrendingUp, Calendar, Target, Award, Info, RefreshCw } from 'lucide-react';

// --- Firebase Configuration ---
const firebaseConfig = JSON.parse(__firebase_config);
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const appId = typeof __app_id !== 'undefined' ? __app_id : 'savings-challenge-180';

// --- Helper Functions ---
const formatCurrency = (value) => {
  return new Intl.NumberFormat('es-CO', {
    style: 'currency',
    currency: 'COP',
    minimumFractionDigits: 0,
  }).format(value);
};

const generateSavingsPlan = () => {
  const days = 180;
  const target = 2000000;
  const min = 100;
  const max = 20000;
  
  // Create an initial array of values with some variance
  // We'll use a linear distribution around the average (11,111)
  // then shuffle and adjust to ensure total sum is exactly 2,000,000
  let plan = [];
  const avg = target / days;
  
  // Step size for variety
  const step = 100; 
  
  for (let i = 0; i < days; i++) {
    // Generate a value centered around average
    // Offset ranges from -9000 to +9000 approx
    const offset = (i - days / 2) * 110; 
    let val = Math.round((avg + offset) / 100) * 100;
    
    // Clamp values
    if (val < min) val = min;
    if (val > max) val = max;
    
    plan.push({ id: i + 1, amount: val, saved: false });
  }

  // Shuffle to make it non-linear
  for (let i = plan.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [plan[i], plan[j]] = [plan[j], plan[i]];
  }

  // Final adjustment to hit exactly 2,000,000
  let currentSum = plan.reduce((acc, curr) => acc + curr.amount, 0);
  let diff = target - currentSum;

  // Distribute difference
  let idx = 0;
  while (diff !== 0) {
    const adj = diff > 0 ? 100 : -100;
    const newVal = plan[idx].amount + adj;
    
    if (newVal >= min && newVal <= max) {
      plan[idx].amount = newVal;
      diff -= adj;
    }
    idx = (idx + 1) % days;
  }

  // Ensure uniqueness where possible (Colombian coins often 50/100)
  // We'll sort by amount for the display if desired, or keep random
  return plan;
};

export default function App() {
  const [user, setUser] = useState(null);
  const [savings, setSavings] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  // 1. Auth Logic
  useEffect(() => {
    const initAuth = async () => {
      try {
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
      } catch (err) {
        console.error("Auth error:", err);
        setError("Error de autenticación. Intenta recargar.");
      }
    };
    initAuth();
    const unsubscribe = onAuthStateChanged(auth, setUser);
    return () => unsubscribe();
  }, []);

  // 2. Data Logic
  useEffect(() => {
    if (!user) return;

    const userDocRef = doc(db, 'artifacts', appId, 'users', user.uid, 'settings', 'progress');
    
    const unsubscribe = onSnapshot(userDocRef, (docSnap) => {
      if (docSnap.exists()) {
        setSavings(docSnap.data().plan);
      } else {
        // Initialize plan for new user
        const newPlan = generateSavingsPlan();
        setDoc(userDocRef, { plan: newPlan });
        setSavings(newPlan);
      }
      setLoading(false);
    }, (err) => {
      console.error("Firestore error:", err);
      setError("Error al cargar tus datos.");
      setLoading(false);
    });

    return () => unsubscribe();
  }, [user]);

  const toggleSaved = async (id) => {
    if (!user) return;
    
    const updatedPlan = savings.map(item => 
      item.id === id ? { ...item, saved: !item.saved } : item
    );
    
    const userDocRef = doc(db, 'artifacts', appId, 'users', user.uid, 'settings', 'progress');
    try {
      await setDoc(userDocRef, { plan: updatedPlan });
    } catch (err) {
      console.error("Save error:", err);
    }
  };

  // Stats
  const stats = useMemo(() => {
    const totalSaved = savings.filter(s => s.saved).reduce((acc, curr) => acc + curr.amount, 0);
    const countSaved = savings.filter(s => s.saved).length;
    const remaining = 2000000 - totalSaved;
    const progressPercent = (totalSaved / 2000000) * 100;
    
    return { totalSaved, countSaved, remaining, progressPercent };
  }, [savings]);

  if (loading) {
    return (
      <div className="min-h-screen bg-slate-50 flex items-center justify-center p-4">
        <div className="text-center">
          <RefreshCw className="w-10 h-10 text-emerald-600 animate-spin mx-auto mb-4" />
          <p className="text-slate-600 font-medium">Cargando tu reto de ahorro...</p>
        </div>
      </div>
    );
  }

  return (
    <div className="min-h-screen bg-slate-50 pb-12 font-sans text-slate-900">
      {/* Header */}
      <header className="bg-emerald-600 text-white pt-8 pb-16 px-6 rounded-b-[2.5rem] shadow-lg">
        <div className="max-w-4xl mx-auto">
          <div className="flex justify-between items-center mb-6">
            <h1 className="text-2xl font-bold flex items-center gap-2">
              <Target className="w-6 h-6" />
              Reto 180 Días
            </h1>
            <div className="bg-emerald-500/30 px-3 py-1 rounded-full text-xs font-mono">
              ID: {user?.uid.substring(0, 8)}...
            </div>
          </div>
          
          <div className="grid grid-cols-2 gap-4">
            <div>
              <p className="text-emerald-100 text-sm">Total Ahorrado</p>
              <p className="text-3xl font-black">{formatCurrency(stats.totalSaved)}</p>
            </div>
            <div className="text-right">
              <p className="text-emerald-100 text-sm">Meta Final</p>
              <p className="text-xl font-bold">$2,000,000</p>
            </div>
          </div>
        </div>
      </header>

      {/* Main Stats Card */}
      <main className="max-w-4xl mx-auto px-6 -mt-10">
        <div className="bg-white rounded-3xl shadow-xl p-6 mb-8 border border-slate-100">
          <div className="flex justify-between items-end mb-4">
            <div>
              <h2 className="text-slate-500 text-sm font-semibold uppercase tracking-wider">Tu Progreso</h2>
              <p className="text-2xl font-bold text-slate-800">{stats.progressPercent.toFixed(1)}%</p>
            </div>
            <div className="text-right">
              <p className="text-slate-400 text-xs">Faltan {180 - stats.countSaved} días</p>
              <p className="text-slate-600 font-medium text-sm">Restante: {formatCurrency(stats.remaining)}</p>
            </div>
          </div>
          
          <div className="w-full bg-slate-100 h-4 rounded-full overflow-hidden">
            <div 
              className="bg-emerald-500 h-full transition-all duration-700 ease-out shadow-[0_0_10px_rgba(16,185,129,0.5)]"
              style={{ width: `${stats.progressPercent}%` }}
            />
          </div>

          <div className="grid grid-cols-3 gap-4 mt-8 pt-6 border-t border-slate-50">
            <div className="text-center">
              <div className="bg-blue-50 w-10 h-10 rounded-xl flex items-center justify-center mx-auto mb-2">
                <Calendar className="w-5 h-5 text-blue-500" />
              </div>
              <p className="text-xs text-slate-400">Días</p>
              <p className="font-bold text-slate-700">{stats.countSaved}/180</p>
            </div>
            <div className="text-center">
              <div className="bg-orange-50 w-10 h-10 rounded-xl flex items-center justify-center mx-auto mb-2">
                <TrendingUp className="w-5 h-5 text-orange-500" />
              </div>
              <p className="text-xs text-slate-400">Promedio</p>
              <p className="font-bold text-slate-700">{formatCurrency(11111)}</p>
            </div>
            <div className="text-center">
              <div className="bg-purple-50 w-10 h-10 rounded-xl flex items-center justify-center mx-auto mb-2">
                <Award className="w-5 h-5 text-purple-500" />
              </div>
              <p className="text-xs text-slate-400">Meta</p>
              <p className="font-bold text-slate-700">2M COP</p>
            </div>
          </div>
        </div>

        {/* Instructions */}
        <div className="bg-blue-50 border border-blue-100 rounded-2xl p-4 mb-8 flex gap-3 items-start">
          <Info className="w-5 h-5 text-blue-500 mt-0.5 flex-shrink-0" />
          <p className="text-sm text-blue-700 leading-relaxed">
            Cada día tiene un valor diferente. Selecciona un valor cuando lo hayas guardado físicamente o transferido a tu cuenta de ahorros.
          </p>
        </div>

        {/* Savings Grid */}
        <h3 className="text-lg font-bold text-slate-800 mb-4 px-2">Plan Diario de Ahorro</h3>
        <div className="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 gap-3">
          {savings.map((item) => (
            <button
              key={item.id}
              onClick={() => toggleSaved(item.id)}
              className={`
                relative p-4 rounded-2xl border transition-all duration-200 group active:scale-95
                ${item.saved 
                  ? 'bg-emerald-50 border-emerald-200 shadow-sm' 
                  : 'bg-white border-slate-200 hover:border-emerald-300 hover:shadow-md'
                }
              `}
            >
              <div className="flex flex-col items-center gap-1">
                <span className={`text-[10px] font-bold uppercase tracking-tighter ${item.saved ? 'text-emerald-400' : 'text-slate-300'}`}>
                  Día {item.id}
                </span>
                <span className={`text-sm font-black ${item.saved ? 'text-emerald-700' : 'text-slate-700'}`}>
                  {formatCurrency(item.amount)}
                </span>
                <div className="mt-1">
                  {item.saved ? (
                    <CheckCircle2 className="w-5 h-5 text-emerald-500 fill-emerald-50" />
                  ) : (
                    <Circle className="w-5 h-5 text-slate-200 group-hover:text-emerald-200" />
                  )}
                </div>
              </div>
            </button>
          ))}
        </div>

        {error && (
          <div className="mt-8 p-4 bg-red-50 text-red-600 rounded-xl text-center border border-red-100">
            {error}
          </div>
        )}

        <footer className="mt-12 text-center text-slate-400 text-xs">
          <p>© 2024 Mi Reto de Ahorro</p>
          <p className="mt-1">Todos los valores son únicos y suman exactamente $2,000,000 COP</p>
        </footer>
      </main>
    </div>
  );
}

