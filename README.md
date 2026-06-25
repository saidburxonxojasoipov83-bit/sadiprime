<!DOCTYPE html>
<html lang="uz">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>SADIPRIME - Boshqaruv</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://unpkg.com/react@18/umd/react.development.js" crossorigin></script>
  <script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js" crossorigin></script>
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
</head>
<body>
  <div id="root"></div>

  <script type="text/babel">
    const { useState, useEffect } = React;

    const SUPER_ADMIN_ID = "boss";
    const SUPER_ADMIN_PASSWORD = "sadiprime_boss_2026";
    const WEEKDAYS = ["Dush", "Sesh", "Chor", "Pay", "Jum", "Shan", "Yak"];
    const STORAGE_KEY = "sadiprime-data-v2";

    function uid() { return Math.random().toString(36).slice(2, 9); }
    function toISO(d) { return d.toISOString().slice(0, 10); }
    function addDays(dateISO, n) {
      const d = new Date(dateISO + "T00:00:00"); d.setDate(d.getDate() + n); return toISO(d);
    }
    function fmtDate(iso) { const [y, m, d] = iso.split("-"); return `${d}.${m}.${y}`; }
    function fmtMoney(n) { return Math.round(n || 0).toLocaleString("ru-RU") + " so'm"; }

    function periodFor(dateISO, joinISO, billingDay) {
      const bd = billingDay || 15;
      const d = new Date(dateISO + "T00:00:00");
      const j = new Date(joinISO + "T00:00:00");
      let endY = d.getFullYear(), endM = d.getMonth();
      if (d.getDate() > bd) { endM += 1; if (endM > 11) { endM = 0; endY += 1; } }
      const end = new Date(endY, endM, bd);
      let startY = endY, startM = endM - 1;
      if (startM < 0) { startM = 11; startY -= 1; }
      let start = new Date(startY, startM, bd + 1);
      if (start < j) start = j;
      const key = `${end.getFullYear()}-${String(end.getMonth() + 1).padStart(2, "0")}`;
      return { key, start, end };
    }

    function daysPresentInPeriod(attendance, potokId, studentId, start, end) {
      const potokAtt = attendance[potokId] || {};
      let count = 0;
      for (const dateStr of Object.keys(potokAtt)) {
        const d = new Date(dateStr + "T00:00:00");
        if (d >= start && d <= end && potokAtt[dateStr] && potokAtt[dateStr][studentId]) count++;
      }
      return count;
    }

    const emptyRoot = { paymentCard: "", centers: [] };

    function App() {
      const [authed, setAuthed] = useState(false);
      const [role, setRole] = useState(null);
      const [activeCenterId, setActiveCenterId] = useState(null);
      const [idInput, setIdInput] = useState("");
      const [pwInput, setPwInput] = useState("");
      const [loginErr, setLoginErr] = useState("");
      const [data, setData] = useState(emptyRoot);
      const [ready, setReady] = useState(false);

      useEffect(() => { load(); }, []);

      function load() {
        try {
          const saved = localStorage.getItem(STORAGE_KEY);
          if (saved) setData(JSON.parse(saved));
        } catch (e) {}
        setReady(true);
      }

      function save(next) {
        setData(next);
        try { localStorage.setItem(STORAGE_KEY, JSON.stringify(next)); } catch (e) {}
      }

      function handleLogin() {
        if (idInput === SUPER_ADMIN_ID && pwInput === SUPER_ADMIN_PASSWORD) {
          setRole("super"); setAuthed(true); setLoginErr(""); return;
        }
        const center = data.centers.find(c => c.loginId === idInput && c.loginPassword === pwInput);
        if (center) {
          setRole("center"); setActiveCenterId(center.id); setAuthed(true); setLoginErr(""); return;
        }
        setLoginErr("ID yoki parol xato");
      }

      function logout() {
        setAuthed(false); setRole(null); setActiveCenterId(null);
        setIdInput(""); setPwInput(""); setLoginErr("");
      }

      if (!ready) return <div className="min-h-screen flex items-center justify-center text-slate-500">Yuklanmoqda...</div>;
      if (!authed) return <LoginScreen idInput={idInput} pwInput={pwInput} setIdInput={setIdInput} setPwInput={setPwInput} loginErr={loginErr} onLogin={handleLogin} />;
      if (role === "super") return <SuperAdminPanel data={data} save={save} onLogout={logout} />;
      
      const center = data.centers.find(c => c.id === activeCenterId);
      if (!center) return <div className="min-h-screen flex items-center justify-center text-slate-500">Markaz topilmadi.</div>;
      
      const today = toISO(new Date());
      const blocked = !center.active || center.subscriptionExpiry < today;
      if (blocked) return <BlockedScreen center={center} data={data} save={save} onLogout={logout} />;
      
      return <CenterApp center={center} data={data} save={save} onLogout={logout} />;
    }

    function LoginScreen({ idInput, pwInput, setIdInput, setPwInput, loginErr, onLogin }) {
      return (
        <div className="min-h-screen bg-slate-100 flex items-center justify-center p-4">
          <div className="bg-white rounded-xl shadow-md p-8 w-full max-w-sm">
            <div className="text-center mb-6">
              <div className="text-2xl font-bold text-slate-800 tracking-tight">SADIPRIME</div>
              <div className="text-sm text-slate-500 mt-1">O'quv markazi boshqaruvi</div>
            </div>
            <input className="w-full border border-slate-300 rounded-lg px-3 py-2 mb-3 text-sm" placeholder="ID" value={idInput} onChange={e => setIdInput(e.target.value)} />
            <input type="password" className="w-full border border-slate-300 rounded-lg px-3 py-2 mb-3 text-sm" placeholder="Parol" value={pwInput} onChange={e => setPwInput(e.target.value)} onKeyDown={e => e.key === "Enter" && onLogin()} />
            {loginErr && <div className="text-rose-600 text-xs mb-3">{loginErr}</div>}
            <button onClick={onLogin} className="w-full bg-slate-800 text-white rounded-lg py-2 text-sm font-medium flex items-center justify-center gap-2 hover:bg-slate-700">🔑 Kirish</button>
          </div>
        </div>
      );
    }

    function BlockedScreen({ center, data, save, onLogout }) {
      function markPaid() {
        const centers = data.centers.map(c => c.id === center.id ? { ...c, paymentPending: true } : c);
        save({ ...data, centers });
      }
      return (
        <div className="min-h-screen bg-slate-100 flex items-center justify-center p-4">
          <div className="bg-white rounded-xl shadow-md p-8 w-full max-w-sm text-center">
            <div className="text-2xl font-bold text-slate-800 mb-1">SADIPRIME</div>
            <div className="text-sm text-rose-600 font-medium mb-4">Obuna muddati tugagan</div>
            <div className="text-sm text-slate-600 mb-4">"{center.name}" uchun oylik to'lovni amalga oshiring, so'ngra pastdagi tugmani bosing.</div>
            <div className="bg-slate-50 border border-slate-200 rounded-lg p-3 mb-4">
              <div className="text-xs text-slate-500">To'lov uchun karta</div>
              <div className="font-mono text-base text-slate-800 mt-1">{data.paymentCard || "Karta hali kiritilmagan"}</div>
            </div>
            {center.paymentPending ? (
              <div className="text-amber-600 text-sm mb-4">To'lovingiz tekshirilmoqda, biroz kuting.</div>
            ) : (
              <button onClick={markPaid} className="w-full bg-emerald-600 text-white rounded-lg py-2 text-sm font-medium mb-3">To'lov qildim</button>
            )}
            <button onClick={onLogout} className="text-xs text-slate-400">🚪 Chiqish</button>
          </div>
        </div>
      );
    }

    function SuperAdminPanel({ data, save, onLogout }) {
      const today = toISO(new Date());
      const [name, setName] = useState("");
      const [loginId, setLoginId] = useState("");
      const [loginPassword, setLoginPassword] = useState("");
      const [cardInput, setCardInput] = useState(data.paymentCard || "");

      function addCenter() {
        if (!name.trim() || !loginId.trim() || !loginPassword.trim()) return;
        if (loginId === SUPER_ADMIN_ID || data.centers.some(c => c.loginId === loginId)) { alert("Bu ID band"); return; }
        const newCenter = {
          id: uid(), name, loginId, loginPassword, billingDay: 15,
          subscriptionExpiry: addDays(today, 30), active: true, paymentPending: false,
          teachers: [], potoks: [], students: [], attendance: {}, paid: {}, payoutFinal: {}
        };
        save({ ...data, centers: [...data.centers, newCenter] });
        setName(""); setLoginId(""); setLoginPassword("");
      }
      function confirmPayment(centerId) {
        const centers = data.centers.map(c => c.id === centerId ? { ...c, subscriptionExpiry: addDays(today, 30), active: true, paymentPending: false } : c);
        save({ ...data, centers });
      }
      function toggleActive(centerId) {
        const centers = data.centers.map(c => c.id === centerId ? { ...c, active: !c.active } : c);
        save({ ...data, centers });
      }
      function removeCenter(centerId) {
        if (!window.confirm("Bu markazni butunlay o'chirmoqchimisiz?")) return;
        save({ ...data, centers: data.centers.filter(c => c.id !== centerId) });
      }
      function saveCard() { save({ ...data, paymentCard: cardInput }); }

      return (
        <div className="min-h-screen bg-slate-50">
          <div className="bg-slate-900 text-white px-4 py-3 flex items-center justify-between">
            <div className="font-bold tracking-tight">SADIPRIME — Boshqaruv</div>
            <button onClick={onLogout} className="text-slate-300 hover:text-white flex items-center gap-1 text-sm">🚪 Chiqish</button>
          </div>
          <div className="p-4 max-w-3xl mx-auto space-y-6">
            <div className="bg-white border border-slate-200 rounded-lg p-4">
              <div className="text-sm font-medium text-slate-700 mb-2">To'lov karta raqami</div>
              <div className="flex gap-2">
                <input value={cardInput} onChange={e => setCardInput(e.target.value)} placeholder="8600 **** **** ****" className="flex-1 border border-slate-300 rounded-lg px-3 py-2 text-sm font-mono" />
                <button onClick={saveCard} className="bg-slate-800 text-white rounded-lg px-4 text-sm">Saqlash</button>
              </div>
            </div>
            <div className="bg-white border border-slate-200 rounded-lg p-4">
              <div className="text-sm font-medium text-slate-700 mb-3">Yangi markaz qo'shish</div>
              <div className="space-y-2">
                <input value={name} onChange={e => setName(e.target.value)} placeholder="Markaz nomi" className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm" />
                <input value={loginId} onChange={e => setLoginId(e.target.value)} placeholder="Login ID" className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm" />
                <input value={loginPassword} onChange={e => setLoginPassword(e.target.value)} placeholder="Parol" className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm" />
                <button onClick={addCenter} className="w-full bg-slate-800 text-white rounded-lg py-2 text-sm font-medium flex items-center justify-center gap-1">➕ Qo'shish</button>
              </div>
            </div>
            <div>
              <div className="text-sm font-medium text-slate-700 mb-3">Markazlar ({data.centers.length})</div>
              <div className="space-y-2">
                {data.centers.map(c => {
                  const blocked = !c.active || c.subscriptionExpiry < today;
                  const daysLeft = Math.ceil((new Date(c.subscriptionExpiry + "T00:00:00") - new Date(today + "T00:00:00")) / 86400000);
                  return (
                    <div key={c.id} className="bg-white border border-slate-200 rounded-lg p-4">
                      <div className="flex justify-between items-start">
                        <div>
                          <div className="font-medium text-sm text-slate-800">{c.name}</div>
                          <div className="text-xs text-slate-500">ID: {c.loginId}</div>
                        </div>
                        <span className={`text-xs px-2 py-1 rounded-full font-medium whitespace-nowrap ${blocked ? "bg-rose-100 text-rose-700" : "bg-emerald-100 text-emerald-700"}`}>
                          {blocked ? "Bloklangan" : `${daysLeft} kun qoldi`}
                        </span>
                      </div>
                      <div className="text-xs text-slate-500 mt-2">Tugaydi: {fmtDate(c.subscriptionExpiry)}</div>
                      {c.paymentPending && <div className="text-xs text-amber-600 mt-1 font-medium">⚠ To'lov kutilmoqda</div>}
                      <div className="flex flex-wrap gap-2 mt-3">
                        <button onClick={() => confirmPayment(c.id)} className="text-xs px-3 py-1.5 rounded-lg font-medium bg-emerald-600 text-white">Tasdiqlash (+30 kun)</button>
                        <button onClick={() => toggleActive(c.id)} className="text-xs px-3 py-1.5 rounded-lg font-medium bg-slate-100 text-slate-600">{c.active ? "Bloklash" : "Chiqarish"}</button>
                        <button onClick={() => removeCenter(c.id)} className="text-rose-500 text-lg">🗑</button>
                      </div>
                    </div>
                  );
                })}
                {data.centers.length === 0 && <Empty text="Hali markaz qo'shilmagan." />}
              </div>
            </div>
          </div>
        </div>
      );
    }

    function CenterApp({ center, data, save, onLogout }) {
      const [tab, setTab] = useState("davomat");
      const [receipt, setReceipt] = useState(null);

      function updateCenter(updated) {
        const centers = data.centers.map(c => c.id === updated.id ? updated : c);
        save({ ...data, centers });
      }

      const tabs = [
        { id: "davomat", label: "📅 Davomat" },
        { id: "tolov", label: "💰 To'lovlar" },
        { id: "oylik", label: "📊 Oylik" },
        { id: "qidiruv", label: "🔍 Qidiruv" },
        { id: "sozlama", label: "⚙️ Sozlama" },
      ];

      return (
        <div className="min-h-screen bg-slate-50 font-sans">
          <div className="bg-slate-800 text-white px-4 py-3 flex items-center justify-between">
            <div>
              <div className="font-bold tracking-tight">SADIPRIME</div>
              <div className="text-xs text-slate-300">{center.name}</div>
            </div>
            <button onClick={onLogout} className="text-slate-300 hover:text-white flex items-center gap-1 text-sm">🚪 Chiqish</button>
          </div>
          <div className="flex overflow-x-auto bg-white border-b border-slate-200 px-2">
            {tabs.map(t => (
              <button key={t.id} onClick={() => setTab(t.id)} className={`px-3 py-3 text-sm whitespace-nowrap border-b-2 ${tab === t.id ? "border-slate-800 text-slate-900 font-medium" : "border-transparent text-slate-500"}`}>
                {t.label}
              </button>
            ))}
          </div>
          <div className="p-4 max-w-3xl mx-auto">
            {tab === "davomat" && <DavomatTab data={center} save={updateCenter} />}
            {tab === "tolov" && <TolovTab data={center} save={updateCenter} setReceipt={setReceipt} />}
            {tab === "oylik" && <OylikTab data={center} save={updateCenter} />}
            {tab === "qidiruv" && <QidiruvTab data={center} />}
            {tab === "sozlama" && <SozlamaTab data={center} save={updateCenter} />}
          </div>
          {receipt && <ReceiptModal r={receipt} onClose={() => setReceipt(null)} />}
        </div>
      );
    }

    function DavomatTab({ data, save }) {
      const [potokId, setPotokId] = useState(data.potoks[0]?.id || "");
      const [date, setDate] = useState(toISO(new Date()));
      const students = data.students.filter(s => s.potokId === potokId && s.active);

      function toggle(studentId) {
        const att = { ...data.attendance };
        att[potokId] = { ...(att[potokId] || {}) };
        att[potokId][date] = { ...(att[potokId][date] || {}) };
        att[potokId][date][studentId] = !att[potokId][date][studentId];
        save({ ...data, attendance: att });
      }

      if (data.potoks.length === 0) return <Empty text="Avval Sozlama bo'limida potok qo'shing." />;

      return (
        <div>
          <div className="flex gap-2 mb-4">
            <select value={potokId} onChange={e => setPotokId(e.target.value)} className="border border-slate-300 rounded-lg px-3 py-2 text-sm flex-1">
              {data.potoks.map(p => <option key={p.id} value={p.id}>{p.name} — {p.subject}</option>)}
            </select>
            <input type="date" value={date} onChange={e => setDate(e.target.value)} className="border border-slate-300 rounded-lg px-3 py-2 text-sm" />
          </div>
          {students.length === 0 && <Empty text="Bu potokda faol o'quvchi yo'q." />}
          <div className="space-y-2">
            {students.map(s => {
              const present = !!(data.attendance[potokId]?.[date]?.[s.id]);
              return (
                <button key={s.id} onClick={() => toggle(s.id)} className={`w-full flex items-center justify-between rounded-lg px-4 py-3 border text-left ${present ? "bg-emerald-50 border-emerald-300" : "bg-white border-slate-200"}`}>
                  <span className="text-sm font-medium text-slate-800">{s.firstName} {s.lastName}</span>
                  {present ? <span className="text-emerald-600 text-xs font-medium">✅ Keldi</span> : <span className="text-slate-400 text-xs">⭕ Kelmadi</span>}
                </button>
              );
            })}
          </div>
        </div>
      );
    }

    function TolovTab({ data, save, setReceipt }) {
      const today = toISO(new Date());
      function setPaid(studentId, periodKey, value) {
        const paid = { ...data.paid };
        paid[studentId] = { ...(paid[studentId] || {}), [periodKey]: value };
        save({ ...data, paid });
      }
      if (data.students.length === 0) return <Empty text="Avval o'quvchi qo'shing." />;
      return (
        <div className="space-y-3">
          {data.students.filter(s => s.active).map(s => {
            const potok = data.potoks.find(p => p.id === s.potokId);
            if (!potok) return null;
            const period = periodFor(today, s.joinDate, data.billingDay);
            const days = daysPresentInPeriod(data.attendance, potok.id, s.id, period.start, period.end);
            const amount = days * (potok.dailyPrice || 0);
            const isPaid = !!(data.paid[s.id]?.[period.key]);
            return (
              <div key={s.id} className="bg-white border border-slate-200 rounded-lg p-4">
                <div className="flex items-center justify-between">
                  <div>
                    <div className="font-medium text-slate-800 text-sm">{s.firstName} {s.lastName}</div>
                    <div className="text-xs text-slate-500">{fmtDate(toISO(period.start))} – {fmtDate(toISO(period.end))}</div>
                  </div>
                  <span className={`text-xs px-2 py-1 rounded-full font-medium ${isPaid ? "bg-emerald-100 text-emerald-700" : "bg-rose-100 text-rose-700"}`}>{isPaid ? "To'langan" : "To'lanmagan"}</span>
                </div>
                <div className="flex items-center justify-between mt-3 text-sm">
                  <div className="text-slate-600">{days} kun × {fmtMoney(potok.dailyPrice)} = <strong>{fmtMoney(amount)}</strong></div>
                </div>
                <div className="flex gap-2 mt-3">
                  <button onClick={() => setPaid(s.id, period.key, !isPaid)} className={`text-xs px-3 py-1.5 rounded-lg font-medium ${isPaid ? "bg-slate-100 text-slate-600" : "bg-emerald-600 text-white"}`}>{isPaid ? "Bekor qilish" : "To'landi"}</button>
                  <button onClick={() => setReceipt({ student: s, potok, period, days, amount })} className="text-xs px-3 py-1.5 rounded-lg font-medium bg-slate-800 text-white">🖨 Chek</button>
                </div>
              </div>
            );
          })}
        </div>
      );
    }

    function ReceiptModal({ r, onClose }) {
      return (
        <div className="fixed inset-0 bg-black/40 flex items-center justify-center p-4 z-50">
          <div className="bg-white rounded-xl p-6 w-full max-w-sm">
            <div className="flex justify-between items-center mb-4">
              <div className="font-bold text-slate-800">SADIPRIME — Chek</div>
              <button onClick={onClose} className="text-slate-400 text-2xl">❌</button>
            </div>
            <div className="text-sm space-y-1.5 text-slate-700">
              <div><strong>O'quvchi:</strong> {r.student.firstName} {r.student.lastName}</div>
              <div><strong>Kurs:</strong> {r.potok.name} ({r.potok.subject})</div>
              <div><strong>Davr:</strong> {fmtDate(toISO(r.period.start))} – {fmtDate(toISO(r.period.end))}</div>
              <div><strong>Kelgan kunlar:</strong> {r.days}</div>
              <div><strong>Kunlik narx:</strong> {fmtMoney(r.potok.dailyPrice)}</div>
              <div className="pt-2 border-t border-slate-200 mt-2 text-base"><strong>Jami: {fmtMoney(r.days * r.potok.dailyPrice)}</strong></div>
            </div>
            <button onClick={() => window.print()} className="w-full mt-5 bg-slate-800 text-white rounded-lg py-2 text-sm font-medium">🖨 Chop etish</button>
          </div>
        </div>
      );
    }

    function OylikTab({ data, save }) {
      const today = toISO(new Date());
      function finalize(teacherId, periodKey, amount, percent) {
        const pf = { ...data.payoutFinal };
        pf[teacherId] = { ...(pf[teacherId] || {}), [periodKey]: { amount, percent, paidOut: false } };
        save({ ...data, payoutFinal: pf });
      }
      function markPaidOut(teacherId, periodKey) {
        const pf = { ...data.payoutFinal };
        pf[teacherId][periodKey] = { ...pf[teacherId][periodKey], paidOut: true };
        save({ ...data, payoutFinal: pf });
      }
      if (data.teachers.length === 0) return <Empty text="Avval o'qituvchi qo'shing." />;
      return (
        <div className="space-y-4">
          {data.teachers.map(t => {
            const potoks = data.potoks.filter(p => p.teacherId === t.id);
            const activeStudents = data.students.filter(s => s.active && potoks.some(p => p.id === s.potokId));
            if (activeStudents.length === 0) return <div key={t.id} className="bg-white border border-slate-200 rounded-lg p-4"><div className="font-medium text-sm text-slate-800">{t.name}</div><div className="text-xs text-slate-400 mt-1">Faol o'quvchi yo'q</div></div>;
            const sample = activeStudents[0];
            const period = periodFor(today, sample.joinDate, data.billingDay);
            const periodKey = period.key;
            let collected = 0, allPaid = true;
            for (const s of activeStudents) {
              const potok = potoks.find(p => p.id === s.potokId);
              const sp = periodFor(today, s.joinDate, data.billingDay);
              const days = daysPresentInPeriod(data.attendance, potok.id, s.id, sp.start, sp.end);
              const due = days * (potok.dailyPrice || 0);
              const isPaid = !!(data.paid[s.id]?.[sp.key]);
              if (!isPaid) allPaid = false; else collected += due;
            }
            const finalRec = data.payoutFinal[t.id]?.[periodKey];
            const liveAmount = collected * (t.percent / 100);
            return (
              <div key={t.id} className="bg-white border border-slate-200 rounded-lg p-4">
                <div className="flex justify-between items-start">
                  <div>
                    <div className="font-medium text-sm text-slate-800">{t.name}</div>
                    <div className="text-xs text-slate-500">{t.percent}%</div>
                  </div>
                  {finalRec ? <span className={`text-xs px-2 py-1 rounded-full font-medium ${finalRec.paidOut ? "bg-emerald-100 text-emerald-700" : "bg-amber-100 text-amber-700"}`}>{finalRec.paidOut ? "Berildi" : "Tayyor"}</span> : <span className="text-xs px-2 py-1 rounded-full font-medium bg-slate-100 text-slate-500">Kutilmoqda</span>}
                </div>
                <div className="text-sm text-slate-600 mt-3">Yig'ilgan: <strong>{fmtMoney(collected)}</strong> · Oylik: <strong>{fmtMoney(finalRec ? finalRec.amount : liveAmount)}</strong></div>
                {!finalRec && allPaid && <button onClick={() => finalize(t.id, periodKey, liveAmount, t.percent)} className="mt-3 text-xs px-3 py-1.5 rounded-lg font-medium bg-slate-800 text-white">Yakunlash</button>}
                {finalRec && !finalRec.paidOut && <button onClick={() => markPaidOut(t.id, periodKey)} className="mt-3 text-xs px-3 py-1.5 rounded-lg font-medium bg-emerald-600 text-white">Berildi deb belgilash</button>}
                {!allPaid && !finalRec && <div className="text-xs text-slate-400 mt-2">Hamma to'lamaguncha yakunlanmaydi.</div>}
              </div>
            );
          })}
        </div>
      );
    }

    function QidiruvTab({ data }) {
      const [tq, setTq] = useState("");
      const [sq, setSq] = useState("");
      const teacherResults = data.teachers.filter(t => t.name.toLowerCase().includes(tq.toLowerCase()));
      const studentResults = data.students.filter(s => `${s.firstName} ${s.lastName}`.toLowerCase().includes(sq.toLowerCase()));
      return (
        <div className="grid gap-6 sm:grid-cols-2">
          <div>
            <div className="text-sm font-medium text-slate-700 mb-2">O'qituvchi</div>
            <input value={tq} onChange={e => setTq(e.target.value)} placeholder="Ism..." className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm mb-3" />
            {tq && teacherResults.map(t => {
              const potoks = data.potoks.filter(p => p.teacherId === t.id);
              return (
                <div key={t.id} className="bg-white border border-slate-200 rounded-lg p-3 mb-2 text-sm">
                  <div className="font-medium">🎓 {t.name}</div>
                  {potoks.map(p => <div key={p.id} className="text-xs text-slate-600 mt-1">{p.subject} — {p.name}</div>)}
                </div>
              );
            })}
          </div>
          <div>
            <div className="text-sm font-medium text-slate-700 mb-2">O'quvchi</div>
            <input value={sq} onChange={e => setSq(e.target.value)} placeholder="Ism..." className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm mb-3" />
            {sq && studentResults.map(s => {
              const potok = data.potoks.find(p => p.id === s.potokId);
              const teacher = potok && data.teachers.find(t => t.id === potok.teacherId);
              return (
                <div key={s.id} className="bg-white border border-slate-200 rounded-lg p-3 mb-2 text-sm">
                  <div className="font-medium">{s.firstName} {s.lastName}</div>
                  {potok ? <><div className="text-xs text-slate-600 mt-1">{potok.subject}</div><div className="text-xs text-slate-500">O'qituvchi: {teacher?.name}</div></> : <div className="text-xs text-slate-400 mt-1">Potok yo'q</div>}
                </div>
              );
            })}
          </div>
        </div>
      );
    }

    function SozlamaTab({ data, save }) {
      const [section, setSection] = useState("markaz");
      return (
        <div>
          <div className="flex gap-2 mb-4 flex-wrap">
            {[["markaz", "Markaz"], ["teachers", "O'qituvchilar"], ["potoks", "Potoklar"], ["students", "O'quvchilar"]].map(([id, label]) => (
              <button key={id} onClick={() => setSection(id)} className={`text-xs px-3 py-1.5 rounded-lg font-medium ${section === id ? "bg-slate-800 text-white" : "bg-slate-100 text-slate-600"}`}>{label}</button>
            ))}
          </div>
          {section === "markaz" && <MarkazSection data={data} save={save} />}
          {section === "teachers" && <TeachersSection data={data} save={save} />}
          {section === "potoks" && <PotoksSection data={data} save={save} />}
          {section === "students" && <StudentsSection data={data} save={save} />}
        </div>
      );
    }

    function MarkazSection({ data, save }) {
      const [billingDay, setBillingDay] = useState(data.billingDay);
      const [newPw, setNewPw] = useState("");
      function saveBillingDay() { save({ ...data, billingDay: Math.min(28, Math.max(1, Number(billingDay) || 15)) }); }
      function changePassword() { if (!newPw.trim()) return; save({ ...data, loginPassword: newPw }); setNewPw(""); }
      return (
        <div className="space-y-4">
          <div className="bg-white border border-slate-200 rounded-lg p-4">
            <div className="text-sm font-medium text-slate-700 mb-2">To'lov kuni (har oy)</div>
            <div className="flex gap-2">
              <input type="number" min="1" max="28" value={billingDay} onChange={e => setBillingDay(e.target.value)} className="w-24 border border-slate-300 rounded-lg px-3 py-2 text-sm" />
              <button onClick={saveBillingDay} className="bg-slate-800 text-white rounded-lg px-4 text-sm">Saqlash</button>
            </div>
          </div>
          <div className="bg-white border border-slate-200 rounded-lg p-4">
            <div className="text-sm font-medium text-slate-700 mb-2">Parolni o'zgartirish</div>
            <div className="flex gap-2">
              <input type="password" value={newPw} onChange={e => setNewPw(e.target.value)} placeholder="Yangi parol" className="flex-1 border border-slate-300 rounded-lg px-3 py-2 text-sm" />
              <button onClick={changePassword} className="bg-slate-800 text-white rounded-lg px-4 text-sm">Saqlash</button>
            </div>
          </div>
        </div>
      );
    }

    function TeachersSection({ data, save }) {
      const [name, setName] = useState("");
      const [phone, setPhone] = useState("");
      const [percent, setPercent] = useState(70);
      function add() {
        if (!name.trim()) return;
        save({ ...data, teachers: [...data.teachers, { id: uid(), name, phone, percent: Number(percent) }] });
        setName(""); setPhone(""); setPercent(70);
      }
      return (
        <div>
          <div className="bg-white border border-slate-200 rounded-lg p-3 mb-4 space-y-2">
            <input value={name} onChange={e => setName(e.target.value)} placeholder="Ism familiya" className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm" />
            <input value={phone} onChange={e => setPhone(e.target.value)} placeholder="Telefon" className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm" />
            <input type="number" value={percent} onChange={e => setPercent(e.target.value)} placeholder="Foiz %" className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm" />
            <button onClick={add} className="w-full bg-slate-800 text-white rounded-lg py-2 text-sm font-medium flex items-center justify-center gap-1">➕ Qo'shish</button>
          </div>
          {data.teachers.map(t => (
            <div key={t.id} className="bg-white border border-slate-200 rounded-lg p-3 mb-2 flex items-center justify-between">
              <div><div className="text-sm font-medium">{t.name}</div><div className="text-xs text-slate-500">{t.phone}</div></div>
              <div className="flex items-center gap-2">
                <input type="number" value={t.percent} onChange={e => save({ ...data, teachers: data.teachers.map(x => x.id === t.id ? { ...x, percent: Number(e.target.value) } : x) })} className="w-16 border border-slate-300 rounded-lg px-2 py-1 text-xs text-center" />
                <span className="text-xs text-slate-400">%</span>
                <button onClick={() => save({ ...data, teachers: data.teachers.filter(x => x.id !== t.id) })} className="text-rose-500 text-lg">🗑</button>
              </div>
            </div>
          ))}
        </div>
      );
    }

    function PotoksSection({ data, save }) {
      const [name, setName] = useState("");
      const [subject, setSubject] = useState("");
      const [dailyPrice, setDailyPrice] = useState("");
      const [teacherId, setTeacherId] = useState(data.teachers[0]?.id || "");
      const [days, setDays] = useState([]);
      function toggleDay(d) { setDays(days.includes(d) ? days.filter(x => x !== d) : [...days, d]); }
      function add() {
        if (!name.trim() || !subject.trim()) return;
        save({ ...data, potoks: [...data.potoks, { id: uid(), name, subject, dailyPrice: Number(dailyPrice) || 0, teacherId, days }] });
        setName(""); setSubject(""); setDailyPrice(""); setDays([]);
      }
      if (data.teachers.length === 0) return <Empty text="Avval o'qituvchi qo'shing." />;
      return (
        <div>
          <div className="bg-white border border-slate-200 rounded-lg p-3 mb-4 space-y-2">
            <input value={name} onChange={e => setName(e.target.value)} placeholder="Potok nomi" className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm" />
            <input value={subject} onChange={e => setSubject(e.target.value)} placeholder="Fan" className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm" />
            <input type="number" value={dailyPrice} onChange={e => setDailyPrice(e.target.value)} placeholder="1 kunlik narx" className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm" />
            <select value={teacherId} onChange={e => setTeacherId(e.target.value)} className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm">
              {data.teachers.map(t => <option key={t.id} value={t.id}>{t.name}</option>)}
            </select>
            <div className="flex flex-wrap gap-1.5">
              {WEEKDAYS.map(d => <button key={d} onClick={() => toggleDay(d)} className={`text-xs px-2.5 py-1 rounded-full ${days.includes(d) ? "bg-slate-800 text-white" : "bg-slate-100 text-slate-600"}`}>{d}</button>)}
            </div>
            <button onClick={add} className="w-full bg-slate-800 text-white rounded-lg py-2 text-sm font-medium flex items-center justify-center gap-1">➕ Qo'shish</button>
          </div>
          {data.potoks.map(p => (
            <div key={p.id} className="bg-white border border-slate-200 rounded-lg p-3 mb-2 flex items-center justify-between">
              <div><div className="text-sm font-medium">{p.name} — {p.subject}</div><div className="text-xs text-slate-500">{data.teachers.find(t=>t.id===p.teacherId)?.name} · {fmtMoney(p.dailyPrice)}/kun</div></div>
              <button onClick={() => save({ ...data, potoks: data.potoks.filter(x => x.id !== p.id) })} className="text-rose-500 text-lg">🗑</button>
            </div>
          ))}
        </div>
      );
    }

    function StudentsSection({ data, save }) {
      const [firstName, setFirstName] = useState("");
      const [lastName, setLastName] = useState("");
      const [phone, setPhone] = useState("");
      const [potokId, setPotokId] = useState(data.potoks[0]?.id || "");
      const [joinDate, setJoinDate] = useState(toISO(new Date()));
      function add() {
        if (!firstName.trim() || !lastName.trim()) return;
        save({ ...data, students: [...data.students, { id: uid(), firstName, lastName, phone, potokId, joinDate, active: true }] });
        setFirstName(""); setLastName(""); setPhone("");
      }
      if (data.potoks.length === 0) return <Empty text="Avval potok qo'shing." />;
      return (
        <div>
          <div className="bg-white border border-slate-200 rounded-lg p-3 mb-4 space-y-2">
            <div className="flex gap-2">
              <input value={firstName} onChange={e => setFirstName(e.target.value)} placeholder="Ism" className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm" />
              <input value={lastName} onChange={e => setLastName(e.target.value)} placeholder="Familiya" className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm" />
            </div>
            <input value={phone} onChange={e => setPhone(e.target.value)} placeholder="Telefon" className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm" />
            <select value={potokId} onChange={e => setPotokId(e.target.value)} className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm">
              {data.potoks.map(p => <option key={p.id} value={p.id}>{p.name} — {p.subject}</option>)}
            </select>
            <input type="date" value={joinDate} onChange={e => setJoinDate(e.target.value)} className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm" />
            <button onClick={add} className="w-full bg-slate-800 text-white rounded-lg py-2 text-sm font-medium flex items-center justify-center gap-1">➕ Qo'shish</button>
          </div>
          {data.students.map(s => (
            <div key={s.id} className="bg-white border border-slate-200 rounded-lg p-3 mb-2 flex items-center justify-between">
              <div><div className="text-sm font-medium">{s.firstName} {s.lastName}</div><div className="text-xs text-slate-500">{data.potoks.find(p=>p.id===s.potokId)?.name}</div></div>
              <div className="flex items-center gap-2">
                <button onClick={() => save({ ...data, students: data.students.map(x => x.id === s.id ? { ...x, active: !x.active } : x) })} className={`text-xs px-2 py-1 rounded-full font-medium ${s.active ? "bg-emerald-100 text-emerald-700" : "bg-slate-100 text-slate-500"}`}>{s.active ? "Faol" : "Yo'q"}</button>
                <button onClick={() => save({ ...data, students: data.students.filter(x => x.id !== s.id) })} className="text-rose-500 text-lg">🗑</button>
              </div>
            </div>
          ))}
        </div>
      );
    }

    function Empty({ text }) {
      return <div className="text-sm text-slate-400 bg-white border border-dashed border-slate-300 rounded-lg p-6 text-center">{text}</div>;
    }

    ReactDOM.createRoot(document.getElementById('root')).render(<App />);
  </script>
</body>
</html>
