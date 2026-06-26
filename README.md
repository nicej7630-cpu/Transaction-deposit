import { useState, useEffect, useRef } from "react";

// ─── Demo credentials ───────────────────────────────────────────────
const USERS = [
  { username: "admin", password: "admin123", role: "Super Admin", avatar: "SA" },
  { username: "manager", password: "manager123", role: "Manager", avatar: "MG" },
];

// ─── Data ────────────────────────────────────────────────────────────
const CARRIERS = [
  { id: 1, name: "UPS", category: "shipping", color: "#8B4513", enabled: true, urlPattern: "https://www.ups.com/track?tracknum={id}", icon: "📦", generated: 1482 },
  { id: 2, name: "FedEx", category: "shipping", color: "#FF6600", enabled: true, urlPattern: "https://www.fedex.com/fedextrack/?trknbr={id}", icon: "✈️", generated: 1209 },
  { id: 3, name: "USPS", category: "shipping", color: "#004B87", enabled: true, urlPattern: "https://tools.usps.com/go/TrackConfirmAction?tLabels={id}", icon: "🦅", generated: 987 },
  { id: 4, name: "DHL", category: "shipping", color: "#FFCC00", enabled: true, urlPattern: "https://www.dhl.com/en/express/tracking.html?AWB={id}", icon: "🌐", generated: 743 },
  { id: 5, name: "Amazon Logistics", category: "shipping", color: "#FF9900", enabled: true, urlPattern: "https://track.amazon.com/tracking/{id}", icon: "🛒", generated: 634 },
  { id: 6, name: "OnTrac", category: "shipping", color: "#E31837", enabled: false, urlPattern: "https://www.ontrac.com/tracking/?number={id}", icon: "🚚", generated: 211 },
  { id: 7, name: "LaserShip", category: "shipping", color: "#0033A0", enabled: false, urlPattern: "https://www.lasership.com/track/{id}", icon: "📮", generated: 98 },
  { id: 8, name: "Bitcoin", category: "blockchain", color: "#F7931A", enabled: true, urlPattern: "https://www.blockchain.com/btc/tx/{id}", icon: "₿", generated: 892 },
  { id: 9, name: "Ethereum", category: "blockchain", color: "#627EEA", enabled: true, urlPattern: "https://etherscan.io/tx/{id}", icon: "⟠", generated: 765 },
  { id: 10, name: "Litecoin", category: "blockchain", color: "#A6A9AA", enabled: true, urlPattern: "https://blockchair.com/litecoin/transaction/{id}", icon: "Ł", generated: 312 },
  { id: 11, name: "Solana", category: "blockchain", color: "#9945FF", enabled: true, urlPattern: "https://solscan.io/tx/{id}", icon: "◎", generated: 445 },
  { id: 12, name: "TRON", category: "blockchain", color: "#EF0027", enabled: false, urlPattern: "https://tronscan.org/#/transaction/{id}", icon: "⚡", generated: 134 },
  { id: 13, name: "XRP", category: "blockchain", color: "#00AAE4", enabled: true, urlPattern: "https://xrpscan.com/tx/{id}", icon: "✕", generated: 289 },
];

const RECENT_LOGS = [
  { id: "L001", service: "UPS", trackingId: "1Z999AA10123456784", time: "2 min ago", status: "generated", ip: "192.168.1.1" },
  { id: "L002", service: "Bitcoin", trackingId: "a1b2c3d4e5f6...890", time: "5 min ago", status: "generated", ip: "10.0.0.45" },
  { id: "L003", service: "FedEx", trackingId: "789330136339922", time: "11 min ago", status: "generated", ip: "172.16.0.12" },
  { id: "L004", service: "Ethereum", trackingId: "0xabc123...def456", time: "18 min ago", status: "generated", ip: "192.168.2.8" },
  { id: "L005", service: "USPS", trackingId: "9400111899223390901", time: "22 min ago", status: "generated", ip: "10.0.1.99" },
  { id: "L006", service: "DHL", trackingId: "3318153117", time: "31 min ago", status: "generated", ip: "192.168.3.55" },
  { id: "L007", service: "Solana", trackingId: "5KJvsngHeMpm...YQQP", time: "45 min ago", status: "generated", ip: "10.0.2.77" },
  { id: "L008", service: "Amazon Logistics", trackingId: "TBA123456789000", time: "1 hr ago", status: "generated", ip: "172.31.0.4" },
];

const WEEKLY_DATA = [
  { day: "Mon", links: 312 }, { day: "Tue", links: 489 }, { day: "Wed", links: 401 },
  { day: "Thu", links: 567 }, { day: "Fri", links: 623 }, { day: "Sat", links: 298 }, { day: "Sun", links: 187 },
];

// ─── Global styles ───────────────────────────────────────────────────
const STYLES = `
  @import url('https://fonts.googleapis.com/css2?family=DM+Mono:wght@300;400;500&family=Syne:wght@700;800;900&display=swap');
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  body { background: #07070e; }
  ::-webkit-scrollbar { width: 4px; }
  ::-webkit-scrollbar-track { background: #0a0a0f; }
  ::-webkit-scrollbar-thumb { background: #2a2a3a; border-radius: 2px; }

  /* Login */
  .login-wrap { min-height: 100vh; background: #07070e; display: flex; align-items: center; justify-content: center; position: relative; overflow: hidden; font-family: 'DM Mono', monospace; }
  .login-grid { position: absolute; inset: 0; background-image: linear-gradient(#1a1a2e18 1px, transparent 1px), linear-gradient(90deg, #1a1a2e18 1px, transparent 1px); background-size: 40px 40px; }
  .login-glow { position: absolute; width: 600px; height: 600px; border-radius: 50%; background: radial-gradient(circle, #7eb8ff0a 0%, transparent 70%); top: 50%; left: 50%; transform: translate(-50%, -50%); pointer-events: none; }
  .login-card { position: relative; z-index: 2; width: 420px; background: #0d0d16; border: 1px solid #1e1e32; border-radius: 16px; padding: 40px; box-shadow: 0 40px 80px #00000088, 0 0 0 1px #ffffff04; }
  .login-logo { display: flex; align-items: center; gap: 12px; margin-bottom: 36px; }
  .login-logo-icon { width: 40px; height: 40px; background: #7eb8ff; border-radius: 10px; display: flex; align-items: center; justify-content: center; font-size: 20px; color: #07070e; font-weight: 900; flex-shrink: 0; }
  .login-logo-text { font-family: 'Syne', sans-serif; font-weight: 900; font-size: 18px; color: #e8e8f0; letter-spacing: 0.02em; }
  .login-logo-sub { font-size: 10px; color: #444; letter-spacing: 0.12em; margin-top: 1px; }
  .login-title { font-family: 'Syne', sans-serif; font-weight: 800; font-size: 26px; color: #e8e8f0; margin-bottom: 6px; }
  .login-subtitle { font-size: 12px; color: #555; margin-bottom: 32px; letter-spacing: 0.04em; }
  .field-label { font-size: 11px; color: #666; letter-spacing: 0.1em; margin-bottom: 7px; display: block; }
  .field-wrap { position: relative; margin-bottom: 18px; }
  .field-input { width: 100%; background: #0a0a12; border: 1px solid #1e1e32; border-radius: 8px; padding: 11px 40px 11px 14px; color: #e8e8f0; font-family: 'DM Mono', monospace; font-size: 13px; outline: none; transition: border-color 0.15s, box-shadow 0.15s; }
  .field-input:focus { border-color: #7eb8ff; box-shadow: 0 0 0 3px #7eb8ff14; }
  .field-input.error { border-color: #ff5555; box-shadow: 0 0 0 3px #ff555514; }
  .field-icon { position: absolute; right: 12px; top: 50%; transform: translateY(-50%); font-size: 14px; color: #444; cursor: pointer; user-select: none; }
  .login-btn { width: 100%; padding: 13px; background: #7eb8ff; border: none; border-radius: 8px; color: #07070e; font-family: 'DM Mono', monospace; font-size: 13px; font-weight: 500; letter-spacing: 0.06em; cursor: pointer; transition: background 0.15s, transform 0.1s; margin-top: 8px; }
  .login-btn:hover { background: #9dcbff; }
  .login-btn:active { transform: scale(0.98); }
  .login-btn:disabled { background: #2a2a3a; color: #555; cursor: not-allowed; transform: none; }
  .login-error { background: #2a0e0e; border: 1px solid #ff444433; border-radius: 8px; padding: 10px 14px; font-size: 12px; color: #ff7777; margin-bottom: 16px; display: flex; align-items: center; gap: 8px; }
  .login-hint { margin-top: 24px; padding-top: 20px; border-top: 1px solid #1a1a28; }
  .hint-row { display: flex; align-items: center; justify-content: space-between; margin-bottom: 6px; }
  .hint-label { font-size: 10px; color: #444; letter-spacing: 0.08em; }
  .hint-cred { font-size: 11px; color: #555; background: #0a0a12; border: 1px solid #1a1a28; border-radius: 4px; padding: 3px 8px; cursor: pointer; transition: border-color 0.15s; }
  .hint-cred:hover { border-color: #7eb8ff; color: #7eb8ff; }
  .login-spinner { display: inline-block; width: 14px; height: 14px; border: 2px solid #07070e44; border-top-color: #07070e; border-radius: 50%; animation: spin 0.6s linear infinite; margin-right: 8px; vertical-align: middle; }
  @keyframes spin { to { transform: rotate(360deg); } }
  @keyframes fadeIn { from { opacity: 0; transform: translateY(12px); } to { opacity: 1; transform: translateY(0); } }
  .fade-in { animation: fadeIn 0.35s ease forwards; }
  @keyframes shake { 0%,100% { transform: translateX(0); } 20%,60% { transform: translateX(-6px); } 40%,80% { transform: translateX(6px); } }
  .shake { animation: shake 0.4s ease; }

  /* Dashboard shared */
  .dash { font-family: 'DM Mono', monospace; background: #07070e; min-height: 100vh; color: #e8e8f0; display: flex; }
  .nav-item { display: flex; align-items: center; gap: 10px; padding: 10px 16px; border-radius: 8px; cursor: pointer; transition: all 0.15s; color: #555; font-size: 13px; letter-spacing: 0.04em; }
  .nav-item:hover { background: #16161f; color: #e8e8f0; }
  .nav-item.active { background: #1a1a28; color: #7eb8ff; border-left: 2px solid #7eb8ff; }
  .card { background: #0d0d16; border: 1px solid #1e1e2e; border-radius: 12px; }
  .btn { padding: 8px 16px; border-radius: 8px; border: none; cursor: pointer; font-family: 'DM Mono', monospace; font-size: 12px; letter-spacing: 0.06em; transition: all 0.15s; }
  .btn-primary { background: #7eb8ff; color: #07070e; font-weight: 500; }
  .btn-primary:hover { background: #9dc8ff; }
  .btn-ghost { background: transparent; border: 1px solid #2a2a3a; color: #888; }
  .btn-ghost:hover { border-color: #444; color: #ccc; }
  .btn-danger { background: transparent; border: 1px solid #ff4444; color: #ff4444; }
  .btn-danger:hover { background: #ff444418; }
  .toggle { width: 40px; height: 22px; border-radius: 11px; border: none; cursor: pointer; position: relative; transition: background 0.2s; flex-shrink: 0; }
  .toggle-on { background: #7eb8ff; } .toggle-off { background: #2a2a3a; }
  .toggle::after { content: ''; position: absolute; top: 3px; width: 16px; height: 16px; border-radius: 50%; background: white; transition: left 0.2s; }
  .toggle-on::after { left: 21px; } .toggle-off::after { left: 3px; }
  .tag { padding: 2px 8px; border-radius: 4px; font-size: 11px; letter-spacing: 0.06em; }
  .tag-ship { background: #1a2a3a; color: #7eb8ff; border: 1px solid #2a3a4a; }
  .tag-chain { background: #2a1a3a; color: #b87eff; border: 1px solid #3a2a4a; }
  .dinput { background: #07070e; border: 1px solid #2a2a3a; border-radius: 8px; padding: 8px 12px; color: #e8e8f0; font-family: 'DM Mono', monospace; font-size: 13px; outline: none; transition: border 0.15s; }
  .dinput:focus { border-color: #7eb8ff; }
  .row-hover:hover { background: #0f0f1a; }
  .modal-overlay { position: fixed; inset: 0; background: #00000099; display: flex; align-items: center; justify-content: center; z-index: 100; }
  .toast { position: fixed; bottom: 24px; right: 24px; padding: 12px 20px; border-radius: 8px; font-size: 13px; z-index: 200; animation: fadeIn 0.2s ease; font-family: 'DM Mono', monospace; }
  .toast-success { background: #0e2a0e; border: 1px solid #2a5a2a; color: #7aff7a; }
  .toast-error { background: #2a0e0e; border: 1px solid #5a2a2a; color: #ff7a7a; }
  select.dinput option { background: #0d0d16; }
`;

// ─── LOGIN PAGE ──────────────────────────────────────────────────────
function LoginPage({ onLogin }) {
  const [username, setUsername] = useState("");
  const [password, setPassword] = useState("");
  const [showPass, setShowPass] = useState(false);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState("");
  const [shake, setShake] = useState(false);
  const cardRef = useRef(null);

  const handleLogin = async () => {
    if (!username || !password) { setError("Please enter your credentials."); return; }
    setLoading(true); setError("");
    await new Promise(r => setTimeout(r, 1100));
    const user = USERS.find(u => u.username === username && u.password === password);
    if (user) {
      onLogin(user);
    } else {
      setLoading(false);
      setError("Invalid username or password.");
      setShake(true);
      setTimeout(() => setShake(false), 500);
    }
  };

  const fillCred = (u, p) => { setUsername(u); setPassword(p); setError(""); };

  return (
    <div className="login-wrap">
      <div className="login-grid" />
      <div className="login-glow" />
      <div className={`login-card fade-in ${shake ? "shake" : ""}`} ref={cardRef}>
        <div className="login-logo">
          <div className="login-logo-icon">⊛</div>
          <div>
            <div className="login-logo-text">TRACK ADMIN</div>
            <div className="login-logo-sub">tracklinkgen-zbz6mwuq.manus.space</div>
          </div>
        </div>

        <div className="login-title">Welcome back</div>
        <div className="login-subtitle">Sign in to access the admin panel</div>

        {error && (
          <div className="login-error">
            <span>⚠</span> {error}
          </div>
        )}

        <div>
          <label className="field-label">USERNAME</label>
          <div className="field-wrap">
            <input
              className={`field-input ${error ? "error" : ""}`}
              placeholder="admin"
              value={username}
              onChange={e => { setUsername(e.target.value); setError(""); }}
              onKeyDown={e => e.key === "Enter" && handleLogin()}
              autoComplete="username"
            />
            <span className="field-icon">◈</span>
          </div>

          <label className="field-label">PASSWORD</label>
          <div className="field-wrap">
            <input
              className={`field-input ${error ? "error" : ""}`}
              type={showPass ? "text" : "password"}
              placeholder="••••••••"
              value={password}
              onChange={e => { setPassword(e.target.value); setError(""); }}
              onKeyDown={e => e.key === "Enter" && handleLogin()}
              autoComplete="current-password"
            />
            <span className="field-icon" onClick={() => setShowPass(!showPass)}>
              {showPass ? "◎" : "◉"}
            </span>
          </div>

          <button className="login-btn" onClick={handleLogin} disabled={loading}>
            {loading ? <><span className="login-spinner" />Authenticating...</> : "Sign In →"}
          </button>
        </div>

        {/* Demo credential hints */}
        <div className="login-hint">
          <div className="hint-label" style={{ marginBottom: 10 }}>DEMO CREDENTIALS — click to fill</div>
          {USERS.map(u => (
            <div key={u.username} className="hint-row">
              <span className="hint-label" style={{ color: "#3a3a5a" }}>{u.role}</span>
              <span className="hint-cred" onClick={() => fillCred(u.username, u.password)}>
                {u.username} / {u.password}
              </span>
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}

// ─── DASHBOARD ───────────────────────────────────────────────────────
function Dashboard({ user, onLogout }) {
  const [activeTab, setActiveTab] = useState("overview");
  const [carriers, setCarriers] = useState(CARRIERS);
  const [editingCarrier, setEditingCarrier] = useState(null);
  const [searchTerm, setSearchTerm] = useState("");
  const [filterCat, setFilterCat] = useState("all");
  const [showAddModal, setShowAddModal] = useState(false);
  const [newCarrier, setNewCarrier] = useState({ name: "", category: "shipping", urlPattern: "", icon: "📦", color: "#333333" });
  const [toast, setToast] = useState(null);
  const [sidebarOpen, setSidebarOpen] = useState(true);
  const [showUserMenu, setShowUserMenu] = useState(false);
  const [settings, setSettings] = useState({ siteName: "TrackLink Gen", allowPublicAccess: true, requireCaptcha: false, logLinks: true, maxPerHour: 100, adminEmail: "admin@tracklink.io" });

  const showToast = (msg, type = "success") => { setToast({ msg, type }); setTimeout(() => setToast(null), 3000); };

  const totalGenerated = carriers.reduce((a, c) => a + c.generated, 0);
  const enabledCount = carriers.filter(c => c.enabled).length;
  const shippingCount = carriers.filter(c => c.category === "shipping").length;
  const blockchainCount = carriers.filter(c => c.category === "blockchain").length;
  const maxLinks = Math.max(...WEEKLY_DATA.map(d => d.links));

  const toggleCarrier = id => { setCarriers(p => p.map(c => c.id === id ? { ...c, enabled: !c.enabled } : c)); showToast("Carrier status updated"); };
  const deleteCarrier = id => { setCarriers(p => p.filter(c => c.id !== id)); showToast("Carrier removed", "error"); };
  const saveEdit = () => { setCarriers(p => p.map(c => c.id === editingCarrier.id ? editingCarrier : c)); setEditingCarrier(null); showToast("Carrier saved"); };
  const addCarrier = () => {
    if (!newCarrier.name || !newCarrier.urlPattern) return showToast("Fill all fields", "error");
    setCarriers(p => [...p, { ...newCarrier, id: Date.now(), enabled: true, generated: 0 }]);
    setNewCarrier({ name: "", category: "shipping", urlPattern: "", icon: "📦", color: "#333333" });
    setShowAddModal(false); showToast("Carrier added!");
  };

  const filtered = carriers.filter(c =>
    (filterCat === "all" || c.category === filterCat) &&
    c.name.toLowerCase().includes(searchTerm.toLowerCase())
  );

  const navItems = [
    { id: "overview", label: "Overview", icon: "▦" },
    { id: "carriers", label: "Carriers", icon: "⊞" },
    { id: "logs", label: "Link Logs", icon: "≡" },
    { id: "settings", label: "Settings", icon: "⚙" },
  ];

  return (
    <div className="dash fade-in">
      {/* Sidebar */}
      <div style={{ width: sidebarOpen ? 220 : 60, background: "#0a0a12", borderRight: "1px solid #1a1a28", display: "flex", flexDirection: "column", transition: "width 0.2s", overflow: "hidden", flexShrink: 0 }}>
        <div style={{ padding: "18px 14px", borderBottom: "1px solid #1a1a28", display: "flex", alignItems: "center", gap: 10 }}>
          <div style={{ width: 30, height: 30, background: "#7eb8ff", borderRadius: 7, display: "flex", alignItems: "center", justifyContent: "center", fontSize: 15, flexShrink: 0, color: "#07070e", fontWeight: 900 }}>⊛</div>
          {sidebarOpen && <span style={{ fontFamily: "'Syne', sans-serif", fontWeight: 900, fontSize: 14, color: "#7eb8ff", whiteSpace: "nowrap", letterSpacing: "0.04em" }}>TRACK ADMIN</span>}
        </div>

        {/* User pill */}
        {sidebarOpen && (
          <div style={{ margin: "12px 10px", background: "#12121e", border: "1px solid #1e1e30", borderRadius: 10, padding: "10px 12px", display: "flex", alignItems: "center", gap: 10 }}>
            <div style={{ width: 28, height: 28, borderRadius: 7, background: "#1e2a3e", border: "1px solid #2a3a5a", display: "flex", alignItems: "center", justifyContent: "center", fontSize: 11, color: "#7eb8ff", fontWeight: 500, flexShrink: 0 }}>{user.avatar}</div>
            <div style={{ overflow: "hidden" }}>
              <div style={{ fontSize: 12, whiteSpace: "nowrap", overflow: "hidden", textOverflow: "ellipsis" }}>{user.username}</div>
              <div style={{ fontSize: 10, color: "#555", marginTop: 1 }}>{user.role}</div>
            </div>
          </div>
        )}

        <nav style={{ padding: "8px 8px", flex: 1 }}>
          {navItems.map(item => (
            <div key={item.id} className={`nav-item ${activeTab === item.id ? "active" : ""}`} onClick={() => setActiveTab(item.id)}>
              <span style={{ fontSize: 16, flexShrink: 0 }}>{item.icon}</span>
              {sidebarOpen && <span style={{ whiteSpace: "nowrap" }}>{item.label}</span>}
            </div>
          ))}
        </nav>

        <div style={{ padding: "10px 8px", borderTop: "1px solid #1a1a28" }}>
          {sidebarOpen && (
            <div className="nav-item" onClick={onLogout} style={{ color: "#ff6666" }}>
              <span style={{ fontSize: 15 }}>⏻</span>
         
