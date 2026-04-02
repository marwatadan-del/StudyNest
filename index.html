import { useState, useEffect, useRef } from "react";

// ─── MOCK DATA ────────────────────────────────────────────────────────────────
const MOCK_NOTES = [
  { id: 1, title: "Calculus II — Integration by Parts", subject: "Mathematics", uploader: "Zara Ahmed", avatar: "ZA", uploadDate: "2 days ago", downloads: 342, likes: 87, comments: 14, tags: ["calculus", "integration", "math"], description: "Complete notes covering integration by parts with worked examples from past papers.", pages: 18, fileSize: "2.4 MB", rating: 4.8 },
  { id: 2, title: "Organic Chemistry Reactions", subject: "Chemistry", uploader: "Bilal Rauf", avatar: "BR", uploadDate: "1 week ago", downloads: 518, likes: 134, comments: 28, tags: ["chemistry", "organic", "reactions"], description: "Comprehensive reaction mechanisms with arrow-pushing diagrams and mnemonics.", pages: 32, fileSize: "5.1 MB", rating: 4.9 },
  { id: 3, title: "Macroeconomics: GDP & Inflation", subject: "Economics", uploader: "Nadia Khan", avatar: "NK", uploadDate: "3 days ago", downloads: 201, likes: 56, comments: 9, tags: ["economics", "macro", "gdp"], description: "Clear breakdown of GDP components, CPI, and inflation measurement techniques.", pages: 12, fileSize: "1.8 MB", rating: 4.6 },
  { id: 4, title: "Data Structures & Algorithms", subject: "Computer Science", uploader: "Ali Hassan", avatar: "AH", uploadDate: "5 days ago", downloads: 891, likes: 210, comments: 45, tags: ["cs", "algorithms", "dsa"], description: "Time complexity analysis, sorting algorithms, trees, and graph traversal.", pages: 45, fileSize: "7.2 MB", rating: 4.95 },
  { id: 5, title: "Shakespeare's Hamlet — Analysis", subject: "English Literature", uploader: "Sara Malik", avatar: "SM", uploadDate: "1 day ago", downloads: 127, likes: 34, comments: 7, tags: ["literature", "shakespeare", "hamlet"], description: "Scene-by-scene analysis with thematic breakdowns and character studies.", pages: 24, fileSize: "3.0 MB", rating: 4.7 },
  { id: 6, title: "Thermodynamics Laws & Applications", subject: "Physics", uploader: "Omar Farooq", avatar: "OF", uploadDate: "4 days ago", downloads: 389, likes: 98, comments: 19, tags: ["physics", "thermodynamics", "laws"], description: "All four laws explained with real-world applications and formula derivations.", pages: 28, fileSize: "4.4 MB", rating: 4.75 },
];

const SUBJECTS = ["All", "Mathematics", "Chemistry", "Economics", "Computer Science", "English Literature", "Physics", "Biology", "History"];

const MOCK_COMMENTS = [
  { id: 1, user: "Ayesha B.", avatar: "AB", text: "These notes saved my exam! The examples are so clear.", time: "2 hours ago", likes: 12 },
  { id: 2, user: "Hassan M.", avatar: "HM", text: "Could you add more practice problems? Otherwise amazing resource.", time: "5 hours ago", likes: 7 },
  { id: 3, user: "Priya S.", avatar: "PS", text: "Best notes I've found for this topic. Sharing with my whole class!", time: "1 day ago", likes: 23 },
];

// ─── STYLES ───────────────────────────────────────────────────────────────────
const GlobalStyle = () => (
  <style>{`
    @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;800;900&family=DM+Sans:wght@300;400;500;600&family=DM+Mono:wght@400;500&display=swap');

    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --cream: #FAF7F2;
      --warm-white: #FFFDF9;
      --ink: #1A1410;
      --ink-light: #3D3530;
      --accent: #D4521A;
      --accent-light: #F4C49A;
      --accent-pale: #FDF0E6;
      --sage: #5C7A6A;
      --sage-light: #EAF0EC;
      --gold: #C49A3C;
      --gold-light: #FDF6E3;
      --border: #E8E0D5;
      --shadow: rgba(26,20,16,0.08);
      --shadow-md: rgba(26,20,16,0.14);
    }

    html { scroll-behavior: smooth; }

    body {
      font-family: 'DM Sans', sans-serif;
      background: var(--cream);
      color: var(--ink);
      line-height: 1.6;
      min-height: 100vh;
    }

    ::-webkit-scrollbar { width: 6px; }
    ::-webkit-scrollbar-track { background: var(--cream); }
    ::-webkit-scrollbar-thumb { background: var(--accent-light); border-radius: 3px; }

    .display-font { font-family: 'Playfair Display', serif; }
    .mono { font-family: 'DM Mono', monospace; }

    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(24px); }
      to { opacity: 1; transform: translateY(0); }
    }
    @keyframes fadeIn {
      from { opacity: 0; }
      to { opacity: 1; }
    }
    @keyframes slideIn {
      from { opacity: 0; transform: translateX(-20px); }
      to { opacity: 1; transform: translateX(0); }
    }
    @keyframes pulse-dot {
      0%, 100% { transform: scale(1); opacity: 1; }
      50% { transform: scale(1.4); opacity: 0.7; }
    }
    @keyframes float {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-8px); }
    }
    @keyframes shimmer {
      0% { background-position: -200% 0; }
      100% { background-position: 200% 0; }
    }

    .animate-fade-up { animation: fadeUp 0.6s ease both; }
    .animate-fade-up-2 { animation: fadeUp 0.6s ease 0.1s both; }
    .animate-fade-up-3 { animation: fadeUp 0.6s ease 0.2s both; }
    .animate-fade-up-4 { animation: fadeUp 0.6s ease 0.3s both; }

    button { cursor: pointer; font-family: inherit; }
    input, textarea { font-family: inherit; }

    .btn-primary {
      background: var(--accent);
      color: white;
      border: none;
      padding: 12px 28px;
      border-radius: 8px;
      font-size: 15px;
      font-weight: 600;
      transition: all 0.2s;
      letter-spacing: 0.01em;
    }
    .btn-primary:hover {
      background: #B8441A;
      transform: translateY(-1px);
      box-shadow: 0 4px 16px rgba(212,82,26,0.35);
    }

    .btn-outline {
      background: transparent;
      color: var(--accent);
      border: 1.5px solid var(--accent);
      padding: 11px 26px;
      border-radius: 8px;
      font-size: 15px;
      font-weight: 600;
      transition: all 0.2s;
    }
    .btn-outline:hover {
      background: var(--accent-pale);
      transform: translateY(-1px);
    }

    .btn-ghost {
      background: transparent;
      color: var(--ink-light);
      border: 1.5px solid var(--border);
      padding: 10px 22px;
      border-radius: 8px;
      font-size: 14px;
      font-weight: 500;
      transition: all 0.2s;
    }
    .btn-ghost:hover {
      background: white;
      border-color: var(--accent-light);
      color: var(--ink);
    }

    .card {
      background: white;
      border: 1px solid var(--border);
      border-radius: 16px;
      transition: all 0.25s;
    }
    .card:hover {
      transform: translateY(-3px);
      box-shadow: 0 12px 36px var(--shadow-md);
      border-color: var(--accent-light);
    }

    .badge {
      display: inline-flex;
      align-items: center;
      padding: 3px 10px;
      border-radius: 20px;
      font-size: 12px;
      font-weight: 600;
      letter-spacing: 0.02em;
    }

    .input-field {
      width: 100%;
      padding: 12px 16px;
      border: 1.5px solid var(--border);
      border-radius: 10px;
      font-size: 14px;
      background: white;
      color: var(--ink);
      transition: border-color 0.2s;
      outline: none;
    }
    .input-field:focus {
      border-color: var(--accent);
      box-shadow: 0 0 0 3px rgba(212,82,26,0.1);
    }

    .avatar {
      width: 38px;
      height: 38px;
      border-radius: 50%;
      background: var(--accent);
      color: white;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 13px;
      font-weight: 700;
      flex-shrink: 0;
    }

    .tag {
      background: var(--accent-pale);
      color: var(--accent);
      padding: 3px 10px;
      border-radius: 20px;
      font-size: 11px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.04em;
    }

    .modal-overlay {
      position: fixed;
      inset: 0;
      background: rgba(26,20,16,0.5);
      backdrop-filter: blur(4px);
      z-index: 100;
      display: flex;
      align-items: center;
      justify-content: center;
      animation: fadeIn 0.2s ease;
      padding: 20px;
    }

    .modal {
      background: white;
      border-radius: 20px;
      width: 100%;
      max-width: 520px;
      max-height: 90vh;
      overflow-y: auto;
      animation: fadeUp 0.3s ease;
      box-shadow: 0 24px 64px rgba(0,0,0,0.2);
    }

    .section-label {
      font-size: 11px;
      font-weight: 700;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--accent);
    }

    .star { color: var(--gold); }

    .upload-zone {
      border: 2px dashed var(--border);
      border-radius: 14px;
      padding: 40px;
      text-align: center;
      transition: all 0.2s;
      cursor: pointer;
    }
    .upload-zone:hover, .upload-zone.drag-over {
      border-color: var(--accent);
      background: var(--accent-pale);
    }

    .progress-bar {
      height: 4px;
      background: var(--border);
      border-radius: 2px;
      overflow: hidden;
    }
    .progress-fill {
      height: 100%;
      background: linear-gradient(90deg, var(--accent), var(--gold));
      border-radius: 2px;
      transition: width 0.3s ease;
    }

    .nav-link {
      color: var(--ink-light);
      text-decoration: none;
      font-size: 14px;
      font-weight: 500;
      padding: 6px 12px;
      border-radius: 8px;
      transition: all 0.2s;
      cursor: pointer;
      border: none;
      background: none;
    }
    .nav-link:hover, .nav-link.active {
      color: var(--accent);
      background: var(--accent-pale);
    }

    @media (max-width: 768px) {
      .hide-mobile { display: none !important; }
      .mobile-full { width: 100% !important; }
    }
  `}</style>
);

// ─── ICONS ────────────────────────────────────────────────────────────────────
const Icon = ({ name, size = 18, color = "currentColor" }) => {
  const icons = {
    book: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"/><path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"/></svg>,
    upload: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><polyline points="16 16 12 12 8 16"/><line x1="12" y1="12" x2="12" y2="21"/><path d="M20.39 18.39A5 5 0 0 0 18 9h-1.26A8 8 0 1 0 3 16.3"/></svg>,
    search: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>,
    heart: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"/></svg>,
    download: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>,
    comment: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg>,
    star: <svg width={size} height={size} viewBox="0 0 24 24" fill={color} stroke={color} strokeWidth="1.5"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg>,
    user: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>,
    close: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg>,
    menu: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="18" x2="21" y2="18"/></svg>,
    arrow: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><line x1="5" y1="12" x2="19" y2="12"/><polyline points="12 5 19 12 12 19"/></svg>,
    check: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2.5" strokeLinecap="round" strokeLinejoin="round"><polyline points="20 6 9 17 4 12"/></svg>,
    file: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M13 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V9z"/><polyline points="13 2 13 9 20 9"/></svg>,
    filter: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><polygon points="22 3 2 3 10 12.46 10 19 14 21 14 12.46 22 3"/></svg>,
    trending: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><polyline points="23 6 13.5 15.5 8.5 10.5 1 18"/><polyline points="17 6 23 6 23 12"/></svg>,
    bell: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M18 8A6 6 0 0 0 6 8c0 7-3 9-3 9h18s-3-2-3-9"/><path d="M13.73 21a2 2 0 0 1-3.46 0"/></svg>,
    google: <svg width={size} height={size} viewBox="0 0 24 24"><path fill="#4285F4" d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z"/><path fill="#34A853" d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z"/><path fill="#FBBC05" d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l2.85-2.22.81-.62z"/><path fill="#EA4335" d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z"/></svg>,
    logout: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/><polyline points="16 17 21 12 16 7"/><line x1="21" y1="12" x2="9" y2="12"/></svg>,
    grid: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><rect x="3" y="3" width="7" height="7"/><rect x="14" y="3" width="7" height="7"/><rect x="14" y="14" width="7" height="7"/><rect x="3" y="14" width="7" height="7"/></svg>,
    list: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><line x1="8" y1="6" x2="21" y2="6"/><line x1="8" y1="12" x2="21" y2="12"/><line x1="8" y1="18" x2="21" y2="18"/><line x1="3" y1="6" x2="3.01" y2="6"/><line x1="3" y1="12" x2="3.01" y2="12"/><line x1="3" y1="18" x2="3.01" y2="18"/></svg>,
    share: <svg width={size} height={size} viewBox="0 0 24 24" fill="none" stroke={color} strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><circle cx="18" cy="5" r="3"/><circle cx="6" cy="12" r="3"/><circle cx="18" cy="19" r="3"/><line x1="8.59" y1="13.51" x2="15.42" y2="17.49"/><line x1="15.41" y1="6.51" x2="8.59" y2="10.49"/></svg>,
  };
  return icons[name] || null;
};

// ─── NAVBAR ───────────────────────────────────────────────────────────────────
const Navbar = ({ user, setPage, page, onLoginClick, onLogout, onUploadClick }) => {
  const [mobileOpen, setMobileOpen] = useState(false);

  return (
    <nav style={{ background: "white", borderBottom: "1px solid var(--border)", position: "sticky", top: 0, zIndex: 50, backdropFilter: "blur(12px)" }}>
      <div style={{ maxWidth: 1200, margin: "0 auto", padding: "0 24px", display: "flex", alignItems: "center", justifyContent: "space-between", height: 64 }}>
        {/* Logo */}
        <button onClick={() => setPage("home")} style={{ display: "flex", alignItems: "center", gap: 10, background: "none", border: "none", cursor: "pointer" }}>
          <div style={{ width: 36, height: 36, background: "var(--accent)", borderRadius: 10, display: "flex", alignItems: "center", justifyContent: "center" }}>
            <Icon name="book" size={18} color="white" />
          </div>
          <span className="display-font" style={{ fontSize: 22, fontWeight: 800, color: "var(--ink)", letterSpacing: "-0.02em" }}>StudyNest</span>
        </button>

        {/* Desktop Nav */}
        <div className="hide-mobile" style={{ display: "flex", alignItems: "center", gap: 4 }}>
          <button className={`nav-link ${page === "home" ? "active" : ""}`} onClick={() => setPage("home")}>Home</button>
          <button className={`nav-link ${page === "browse" ? "active" : ""}`} onClick={() => setPage("browse")}>Browse Notes</button>
          <button className={`nav-link ${page === "trending" ? "active" : ""}`} onClick={() => setPage("trending")}>Trending</button>
          {user && <button className={`nav-link ${page === "dashboard" ? "active" : ""}`} onClick={() => setPage("dashboard")}>My Nest</button>}
        </div>

        {/* Right Actions */}
        <div className="hide-mobile" style={{ display: "flex", alignItems: "center", gap: 12 }}>
          {user ? (
            <>
              <button className="btn-primary" onClick={onUploadClick} style={{ display: "flex", alignItems: "center", gap: 8, padding: "9px 20px", fontSize: 14 }}>
                <Icon name="upload" size={15} color="white" /> Share Notes
              </button>
              <div style={{ position: "relative" }}>
                <button onClick={onLogout} style={{ display: "flex", alignItems: "center", gap: 8, background: "var(--cream)", border: "1.5px solid var(--border)", borderRadius: 40, padding: "6px 14px 6px 8px", cursor: "pointer" }}>
                  <div className="avatar" style={{ width: 28, height: 28, fontSize: 11 }}>{user.avatar}</div>
                  <span style={{ fontSize: 13, fontWeight: 600, color: "var(--ink)" }}>{user.name.split(" ")[0]}</span>
                </button>
              </div>
            </>
          ) : (
            <>
              <button className="btn-ghost" onClick={onLoginClick}>Sign In</button>
              <button className="btn-primary" onClick={onLoginClick}>Join Free</button>
            </>
          )}
        </div>

        {/* Mobile menu button */}
        <button onClick={() => setMobileOpen(!mobileOpen)} style={{ display: "none", background: "none", border: "none" }} className="hide-desktop">
          <Icon name="menu" size={22} color="var(--ink)" />
        </button>
      </div>

      {/* Mobile menu */}
      {mobileOpen && (
        <div style={{ background: "white", borderTop: "1px solid var(--border)", padding: "12px 24px 20px" }}>
          {["home", "browse", "trending"].map(p => (
            <button key={p} className="nav-link" style={{ display: "block", width: "100%", textAlign: "left", marginBottom: 4 }} onClick={() => { setPage(p); setMobileOpen(false); }}>
              {p.charAt(0).toUpperCase() + p.slice(1)}
            </button>
          ))}
          <div style={{ marginTop: 12, display: "flex", gap: 10 }}>
            {user ? (
              <button className="btn-primary" onClick={onLogout}>Sign Out</button>
            ) : (
              <button className="btn-primary" onClick={() => { onLoginClick(); setMobileOpen(false); }}>Sign In</button>
            )}
          </div>
        </div>
      )}
    </nav>
  );
};

// ─── STARS ────────────────────────────────────────────────────────────────────
const Stars = ({ rating }) => (
  <span style={{ display: "flex", gap: 2 }}>
    {[1,2,3,4,5].map(i => (
      <span key={i} style={{ color: i <= Math.round(rating) ? "var(--gold)" : "var(--border)", fontSize: 12 }}>★</span>
    ))}
  </span>
);

// ─── NOTE CARD ────────────────────────────────────────────────────────────────
const NoteCard = ({ note, onClick }) => {
  const subjectColors = {
    "Mathematics": { bg: "#EEF2FF", color: "#4F46E5" },
    "Chemistry": { bg: "#FEF3C7", color: "#B45309" },
    "Economics": { bg: "#ECFDF5", color: "#065F46" },
    "Computer Science": { bg: "#F0F9FF", color: "#0369A1" },
    "English Literature": { bg: "#FDF4FF", color: "#7E22CE" },
    "Physics": { bg: "#FFF7ED", color: "#C2410C" },
    "Biology": { bg: "#F0FDF4", color: "#15803D" },
  };
  const sc = subjectColors[note.subject] || { bg: "var(--accent-pale)", color: "var(--accent)" };

  return (
    <div className="card" style={{ padding: 24, cursor: "pointer" }} onClick={onClick}>
      <div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-start", marginBottom: 14 }}>
        <span className="badge" style={{ background: sc.bg, color: sc.color }}>{note.subject}</span>
        <div style={{ display: "flex", alignItems: "center", gap: 4 }}>
          <Stars rating={note.rating} />
          <span style={{ fontSize: 12, color: "var(--ink-light)", fontWeight: 600 }}>{note.rating}</span>
        </div>
      </div>

      <h3 className="display-font" style={{ fontSize: 17, fontWeight: 700, color: "var(--ink)", marginBottom: 8, lineHeight: 1.3 }}>{note.title}</h3>
      <p style={{ fontSize: 13, color: "var(--ink-light)", lineHeight: 1.5, marginBottom: 16, display: "-webkit-box", WebkitLineClamp: 2, WebkitBoxOrient: "vertical", overflow: "hidden" }}>{note.description}</p>

      <div style={{ display: "flex", flexWrap: "wrap", gap: 6, marginBottom: 16 }}>
        {note.tags.slice(0,3).map(t => <span key={t} className="tag">{t}</span>)}
      </div>

      <div style={{ display: "flex", alignItems: "center", justifyContent: "space-between", borderTop: "1px solid var(--border)", paddingTop: 14 }}>
        <div style={{ display: "flex", alignItems: "center", gap: 8 }}>
          <div className="avatar" style={{ width: 30, height: 30, fontSize: 11 }}>{note.avatar}</div>
          <div>
            <div style={{ fontSize: 12, fontWeight: 600, color: "var(--ink)" }}>{note.uploader}</div>
            <div style={{ fontSize: 11, color: "var(--ink-light)" }}>{note.uploadDate}</div>
          </div>
        </div>
        <div style={{ display: "flex", gap: 14 }}>
          <span style={{ fontSize: 12, color: "var(--ink-light)", display: "flex", alignItems: "center", gap: 4 }}>
            <Icon name="download" size={13} color="var(--ink-light)" /> {note.downloads}
          </span>
          <span style={{ fontSize: 12, color: "var(--ink-light)", display: "flex", alignItems: "center", gap: 4 }}>
            <Icon name="heart" size={13} color="var(--ink-light)" /> {note.likes}
          </span>
          <span style={{ fontSize: 12, color: "var(--ink-light)", display: "flex", alignItems: "center", gap: 4 }}>
            <Icon name="comment" size={13} color="var(--ink-light)" /> {note.comments}
          </span>
        </div>
      </div>
    </div>
  );
};

// ─── HOME PAGE ────────────────────────────────────────────────────────────────
const HomePage = ({ setPage, user, onLoginClick, onUploadClick }) => {
  const [searchQuery, setSearchQuery] = useState("");
  const stats = [
    { label: "Notes Shared", value: "24,000+" },
    { label: "Active Students", value: "8,500+" },
    { label: "Universities", value: "120+" },
    { label: "Subjects Covered", value: "400+" },
  ];

  const features = [
    { icon: "upload", title: "Share Your Notes", desc: "Upload PDF, DOCX, or images. Your work helps thousands of fellow students." },
    { icon: "search", title: "Find Anything Fast", desc: "Search by subject, topic, or exam. Filter to find exactly what you need." },
    { icon: "comment", title: "Give & Get Feedback", desc: "Leave detailed reviews. Rate notes and help curate the best content." },
    { icon: "trending", title: "See What's Trending", desc: "Discover the most downloaded and highest-rated notes this week." },
  ];

  return (
    <div>
      {/* Hero */}
      <div style={{ background: "var(--warm-white)", borderBottom: "1px solid var(--border)", padding: "80px 24px 100px", textAlign: "center", position: "relative", overflow: "hidden" }}>
        {/* Decorative blobs */}
        <div style={{ position: "absolute", top: -60, right: -60, width: 300, height: 300, borderRadius: "50%", background: "radial-gradient(circle, rgba(212,82,26,0.08) 0%, transparent 70%)", pointerEvents: "none" }} />
        <div style={{ position: "absolute", bottom: -40, left: -40, width: 240, height: 240, borderRadius: "50%", background: "radial-gradient(circle, rgba(92,122,106,0.08) 0%, transparent 70%)", pointerEvents: "none" }} />

        <div style={{ maxWidth: 760, margin: "0 auto", position: "relative" }}>
          <div className="animate-fade-up" style={{ display: "inline-flex", alignItems: "center", gap: 8, background: "var(--accent-pale)", border: "1px solid var(--accent-light)", borderRadius: 20, padding: "6px 16px", marginBottom: 28 }}>
            <span style={{ width: 8, height: 8, borderRadius: "50%", background: "var(--accent)", animation: "pulse-dot 2s ease infinite" }} />
            <span style={{ fontSize: 13, fontWeight: 600, color: "var(--accent)" }}>Free for all students · No credit card needed</span>
          </div>

          <h1 className="display-font animate-fade-up-2" style={{ fontSize: "clamp(42px, 7vw, 72px)", fontWeight: 900, color: "var(--ink)", lineHeight: 1.1, marginBottom: 24, letterSpacing: "-0.03em" }}>
            Where Students
            <br />
            <span style={{ color: "var(--accent)", position: "relative" }}>
              Share & Shine
              <svg style={{ position: "absolute", bottom: -4, left: 0, right: 0, width: "100%", height: 8 }} viewBox="0 0 300 8"><path d="M0 6 Q75 2 150 6 Q225 10 300 6" stroke="var(--accent)" strokeWidth="2.5" fill="none" strokeLinecap="round"/></svg>
            </span>
          </h1>

          <p className="animate-fade-up-3" style={{ fontSize: "clamp(16px, 2.5vw, 20px)", color: "var(--ink-light)", maxWidth: 560, margin: "0 auto 40px", lineHeight: 1.7 }}>
            Upload your notes, discover study materials from top students, and give feedback that helps everyone learn better.
          </p>

          <div className="animate-fade-up-4" style={{ display: "flex", gap: 12, justifyContent: "center", flexWrap: "wrap", marginBottom: 48 }}>
            {user ? (
              <>
                <button className="btn-primary" onClick={() => setPage("browse")} style={{ fontSize: 16, padding: "14px 32px", display: "flex", alignItems: "center", gap: 8 }}>
                  <Icon name="search" size={18} color="white" /> Browse Notes
                </button>
                <button className="btn-outline" onClick={onUploadClick} style={{ fontSize: 16, padding: "14px 32px" }}>Share Your Notes</button>
              </>
            ) : (
              <>
                <button className="btn-primary" onClick={onLoginClick} style={{ fontSize: 16, padding: "14px 32px" }}>Get Started Free</button>
                <button className="btn-outline" onClick={() => setPage("browse")} style={{ fontSize: 16, padding: "14px 32px" }}>Browse Notes</button>
              </>
            )}
          </div>

          {/* Search bar */}
          <div style={{ maxWidth: 560, margin: "0 auto", position: "relative" }}>
            <div style={{ position: "absolute", left: 16, top: "50%", transform: "translateY(-50%)" }}>
              <Icon name="search" size={18} color="var(--ink-light)" />
            </div>
            <input
              className="input-field"
              style={{ paddingLeft: 48, paddingRight: 120, height: 54, fontSize: 15, borderRadius: 12, boxShadow: "0 4px 20px var(--shadow)" }}
              placeholder="Search notes by subject, topic..."
              value={searchQuery}
              onChange={e => setSearchQuery(e.target.value)}
              onKeyDown={e => e.key === "Enter" && setPage("browse")}
            />
            <button className="btn-primary" style={{ position: "absolute", right: 6, top: 6, height: 42, borderRadius: 8, fontSize: 14 }} onClick={() => setPage("browse")}>
              Search
            </button>
          </div>
        </div>
      </div>

      {/* Stats */}
      <div style={{ background: "var(--ink)", padding: "40px 24px" }}>
        <div style={{ maxWidth: 1000, margin: "0 auto", display: "grid", gridTemplateColumns: "repeat(auto-fit, minmax(180px, 1fr))", gap: 0 }}>
          {stats.map((s, i) => (
            <div key={i} style={{ textAlign: "center", padding: "16px 24px", borderRight: i < stats.length - 1 ? "1px solid rgba(255,255,255,0.1)" : "none" }}>
              <div className="display-font" style={{ fontSize: 36, fontWeight: 900, color: "var(--accent-light)", letterSpacing: "-0.02em" }}>{s.value}</div>
              <div style={{ fontSize: 13, color: "rgba(255,255,255,0.6)", fontWeight: 500, marginTop: 4 }}>{s.label}</div>
            </div>
          ))}
        </div>
      </div>

      {/* Featured Notes */}
      <div style={{ maxWidth: 1200, margin: "0 auto", padding: "72px 24px" }}>
        <div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-end", marginBottom: 40 }}>
          <div>
            <div className="section-label" style={{ marginBottom: 8 }}>★ Top Picks</div>
            <h2 className="display-font" style={{ fontSize: 34, fontWeight: 800, color: "var(--ink)", letterSpacing: "-0.02em" }}>Featured Notes</h2>
          </div>
          <button className="btn-ghost" onClick={() => setPage("browse")} style={{ display: "flex", alignItems: "center", gap: 8 }}>
            View all <Icon name="arrow" size={16} />
          </button>
        </div>
        <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill, minmax(320px, 1fr))", gap: 20 }}>
          {MOCK_NOTES.slice(0, 3).map(note => (
            <NoteCard key={note.id} note={note} onClick={() => {}} />
          ))}
        </div>
      </div>

      {/* How it works */}
      <div style={{ background: "var(--warm-white)", borderTop: "1px solid var(--border)", borderBottom: "1px solid var(--border)", padding: "72px 24px" }}>
        <div style={{ maxWidth: 1100, margin: "0 auto" }}>
          <div style={{ textAlign: "center", marginBottom: 56 }}>
            <div className="section-label" style={{ marginBottom: 8 }}>Simple & Powerful</div>
            <h2 className="display-font" style={{ fontSize: 34, fontWeight: 800, color: "var(--ink)", letterSpacing: "-0.02em" }}>How StudyNest Works</h2>
          </div>
          <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fit, minmax(220px, 1fr))", gap: 32 }}>
            {features.map((f, i) => (
              <div key={i} style={{ textAlign: "center" }}>
                <div style={{ width: 56, height: 56, borderRadius: 16, background: "var(--accent-pale)", display: "flex", alignItems: "center", justifyContent: "center", margin: "0 auto 20px" }}>
                  <Icon name={f.icon} size={24} color="var(--accent)" />
                </div>
                <h3 style={{ fontSize: 17, fontWeight: 700, color: "var(--ink)", marginBottom: 10 }}>{f.title}</h3>
                <p style={{ fontSize: 14, color: "var(--ink-light)", lineHeight: 1.6 }}>{f.desc}</p>
              </div>
            ))}
          </div>
        </div>
      </div>

      {/* CTA */}
      {!user && (
        <div style={{ padding: "80px 24px", textAlign: "center" }}>
          <div style={{ maxWidth: 600, margin: "0 auto" }}>
            <h2 className="display-font" style={{ fontSize: 40, fontWeight: 900, color: "var(--ink)", marginBottom: 16, letterSpacing: "-0.02em" }}>Ready to ace your exams?</h2>
            <p style={{ fontSize: 17, color: "var(--ink-light)", marginBottom: 32 }}>Join 8,500+ students already sharing and discovering notes on StudyNest.</p>
            <button className="btn-primary" onClick={onLoginClick} style={{ fontSize: 17, padding: "16px 40px" }}>Join StudyNest Free</button>
          </div>
        </div>
      )}

      {/* Footer */}
      <footer style={{ background: "var(--ink)", padding: "40px 24px", textAlign: "center" }}>
        <div style={{ display: "flex", alignItems: "center", justifyContent: "center", gap: 10, marginBottom: 16 }}>
          <div style={{ width: 32, height: 32, background: "var(--accent)", borderRadius: 8, display: "flex", alignItems: "center", justifyContent: "center" }}>
            <Icon name="book" size={16} color="white" />
          </div>
          <span className="display-font" style={{ fontSize: 20, fontWeight: 800, color: "white" }}>StudyNest</span>
        </div>
        <p style={{ fontSize: 13, color: "rgba(255,255,255,0.45)" }}>© 2025 StudyNest · Built for students, by students · Free forever</p>
      </footer>
    </div>
  );
};

// ─── BROWSE PAGE ──────────────────────────────────────────────────────────────
const BrowsePage = ({ setPage, setSelectedNote, user, onLoginClick }) => {
  const [search, setSearch] = useState("");
  const [subject, setSubject] = useState("All");
  const [sortBy, setSortBy] = useState("popular");
  const [viewMode, setViewMode] = useState("grid");

  const filtered = MOCK_NOTES.filter(n => {
    const matchSearch = n.title.toLowerCase().includes(search.toLowerCase()) || n.tags.some(t => t.includes(search.toLowerCase()));
    const matchSubject = subject === "All" || n.subject === subject;
    return matchSearch && matchSubject;
  }).sort((a, b) => {
    if (sortBy === "popular") return b.downloads - a.downloads;
    if (sortBy === "likes") return b.likes - a.likes;
    if (sortBy === "rating") return b.rating - a.rating;
    if (sortBy === "recent") return a.id - b.id;
    return 0;
  });

  return (
    <div style={{ maxWidth: 1200, margin: "0 auto", padding: "40px 24px" }}>
      <div style={{ marginBottom: 36 }}>
        <div className="section-label" style={{ marginBottom: 8 }}>Discover</div>
        <h1 className="display-font" style={{ fontSize: 38, fontWeight: 900, color: "var(--ink)", letterSpacing: "-0.02em" }}>Browse Notes</h1>
        <p style={{ fontSize: 15, color: "var(--ink-light)", marginTop: 8 }}>Find study materials from top students across all subjects.</p>
      </div>

      {/* Search + Filters */}
      <div style={{ background: "white", border: "1px solid var(--border)", borderRadius: 16, padding: 20, marginBottom: 28 }}>
        <div style={{ display: "flex", gap: 12, flexWrap: "wrap" }}>
          <div style={{ flex: 1, minWidth: 200, position: "relative" }}>
            <div style={{ position: "absolute", left: 14, top: "50%", transform: "translateY(-50%)" }}>
              <Icon name="search" size={16} color="var(--ink-light)" />
            </div>
            <input className="input-field" style={{ paddingLeft: 42 }} placeholder="Search notes, topics, tags..." value={search} onChange={e => setSearch(e.target.value)} />
          </div>
          <select className="input-field" style={{ width: "auto", minWidth: 160 }} value={subject} onChange={e => setSubject(e.target.value)}>
            {SUBJECTS.map(s => <option key={s}>{s}</option>)}
          </select>
          <select className="input-field" style={{ width: "auto", minWidth: 140 }} value={sortBy} onChange={e => setSortBy(e.target.value)}>
            <option value="popular">Most Downloaded</option>
            <option value="likes">Most Liked</option>
            <option value="rating">Highest Rated</option>
            <option value="recent">Most Recent</option>
          </select>
          <div style={{ display: "flex", gap: 4, border: "1.5px solid var(--border)", borderRadius: 10, padding: 3 }}>
            <button onClick={() => setViewMode("grid")} style={{ padding: "6px 10px", borderRadius: 8, border: "none", background: viewMode === "grid" ? "var(--accent)" : "transparent", color: viewMode === "grid" ? "white" : "var(--ink-light)", transition: "all 0.2s" }}>
              <Icon name="grid" size={16} />
            </button>
            <button onClick={() => setViewMode("list")} style={{ padding: "6px 10px", borderRadius: 8, border: "none", background: viewMode === "list" ? "var(--accent)" : "transparent", color: viewMode === "list" ? "white" : "var(--ink-light)", transition: "all 0.2s" }}>
              <Icon name="list" size={16} />
            </button>
          </div>
        </div>

        <div style={{ display: "flex", gap: 8, flexWrap: "wrap", marginTop: 16 }}>
          {SUBJECTS.map(s => (
            <button key={s} onClick={() => setSubject(s)} style={{
              padding: "5px 14px", borderRadius: 20, border: "1.5px solid", fontSize: 13, fontWeight: 500, cursor: "pointer", transition: "all 0.2s",
              background: subject === s ? "var(--accent)" : "white",
              color: subject === s ? "white" : "var(--ink-light)",
              borderColor: subject === s ? "var(--accent)" : "var(--border)"
            }}>{s}</button>
          ))}
        </div>
      </div>

      <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 20 }}>
        <span style={{ fontSize: 14, color: "var(--ink-light)" }}><b style={{ color: "var(--ink)" }}>{filtered.length}</b> notes found</span>
      </div>

      {viewMode === "grid" ? (
        <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill, minmax(300px, 1fr))", gap: 20 }}>
          {filtered.map(note => (
            <NoteCard key={note.id} note={note} onClick={() => { setSelectedNote(note); setPage("note"); }} />
          ))}
        </div>
      ) : (
        <div style={{ display: "flex", flexDirection: "column", gap: 12 }}>
          {filtered.map(note => (
            <div key={note.id} className="card" style={{ padding: "20px 24px", cursor: "pointer", display: "flex", gap: 20, alignItems: "center" }} onClick={() => { setSelectedNote(note); setPage("note"); }}>
              <div style={{ flex: 1 }}>
                <div style={{ display: "flex", gap: 10, alignItems: "center", marginBottom: 8 }}>
                  <span className="badge" style={{ background: "var(--accent-pale)", color: "var(--accent)", fontSize: 11 }}>{note.subject}</span>
                  <Stars rating={note.rating} />
                  <span style={{ fontSize: 12, fontWeight: 600 }}>{note.rating}</span>
                </div>
                <h3 style={{ fontSize: 16, fontWeight: 700, color: "var(--ink)", marginBottom: 4 }}>{note.title}</h3>
                <p style={{ fontSize: 13, color: "var(--ink-light)" }}>{note.description}</p>
              </div>
              <div style={{ display: "flex", gap: 20, flexShrink: 0 }}>
                <span style={{ fontSize: 13, color: "var(--ink-light)", display: "flex", alignItems: "center", gap: 4 }}><Icon name="download" size={14} /> {note.downloads}</span>
                <span style={{ fontSize: 13, color: "var(--ink-light)", display: "flex", alignItems: "center", gap: 4 }}><Icon name="heart" size={14} /> {note.likes}</span>
              </div>
            </div>
          ))}
        </div>
      )}

      {filtered.length === 0 && (
        <div style={{ textAlign: "center", padding: "80px 24px" }}>
          <div style={{ fontSize: 48, marginBottom: 16 }}>📚</div>
          <h3 style={{ fontSize: 22, fontWeight: 700, color: "var(--ink)", marginBottom: 8 }}>No notes found</h3>
          <p style={{ color: "var(--ink-light)" }}>Try a different search or be the first to upload notes for this topic!</p>
        </div>
      )}
    </div>
  );
};

// ─── NOTE DETAIL PAGE ─────────────────────────────────────────────────────────
const NoteDetailPage = ({ note, setPage, user, onLoginClick }) => {
  const [comments, setComments] = useState(MOCK_COMMENTS);
  const [newComment, setNewComment] = useState("");
  const [liked, setLiked] = useState(false);
  const [rating, setRating] = useState(0);
  const [hoverRating, setHoverRating] = useState(0);
  const [downloaded, setDownloaded] = useState(false);

  if (!note) return null;

  const handleComment = () => {
    if (!user) { onLoginClick(); return; }
    if (!newComment.trim()) return;
    setComments([{ id: Date.now(), user: user.name, avatar: user.avatar, text: newComment, time: "Just now", likes: 0 }, ...comments]);
    setNewComment("");
  };

  return (
    <div style={{ maxWidth: 1100, margin: "0 auto", padding: "40px 24px" }}>
      <button onClick={() => setPage("browse")} style={{ display: "flex", alignItems: "center", gap: 8, background: "none", border: "none", color: "var(--ink-light)", fontSize: 14, fontWeight: 500, cursor: "pointer", marginBottom: 28 }}>
        ← Back to Browse
      </button>

      <div style={{ display: "grid", gridTemplateColumns: "1fr 320px", gap: 28, alignItems: "start" }}>
        {/* Main Content */}
        <div>
          <div style={{ background: "white", border: "1px solid var(--border)", borderRadius: 20, padding: "32px 36px", marginBottom: 24 }}>
            <span className="badge" style={{ background: "var(--accent-pale)", color: "var(--accent)", marginBottom: 16, display: "inline-block" }}>{note.subject}</span>
            <h1 className="display-font" style={{ fontSize: 30, fontWeight: 800, color: "var(--ink)", marginBottom: 12, letterSpacing: "-0.02em", lineHeight: 1.2 }}>{note.title}</h1>
            <p style={{ fontSize: 15, color: "var(--ink-light)", lineHeight: 1.7, marginBottom: 24 }}>{note.description}</p>

            <div style={{ display: "flex", gap: 8, flexWrap: "wrap", marginBottom: 24 }}>
              {note.tags.map(t => <span key={t} className="tag">{t}</span>)}
            </div>

            <div style={{ display: "flex", alignItems: "center", gap: 20, paddingTop: 20, borderTop: "1px solid var(--border)" }}>
              <div style={{ display: "flex", alignItems: "center", gap: 10 }}>
                <div className="avatar">{note.avatar}</div>
                <div>
                  <div style={{ fontSize: 14, fontWeight: 700 }}>{note.uploader}</div>
                  <div style={{ fontSize: 12, color: "var(--ink-light)" }}>Uploaded {note.uploadDate}</div>
                </div>
              </div>
              <div style={{ marginLeft: "auto", display: "flex", gap: 16 }}>
                <span style={{ fontSize: 13, color: "var(--ink-light)", display: "flex", alignItems: "center", gap: 5 }}><Icon name="file" size={14} /> {note.pages} pages</span>
                <span style={{ fontSize: 13, color: "var(--ink-light)", display: "flex", alignItems: "center", gap: 5 }}><Icon name="download" size={14} /> {note.fileSize}</span>
              </div>
            </div>
          </div>

          {/* Preview placeholder */}
          <div style={{ background: "white", border: "1px solid var(--border)", borderRadius: 20, padding: 32, marginBottom: 24 }}>
            <h3 style={{ fontSize: 17, fontWeight: 700, marginBottom: 20 }}>Preview</h3>
            <div style={{ background: "var(--cream)", borderRadius: 12, padding: "60px 40px", textAlign: "center", border: "1px dashed var(--border)" }}>
              <div style={{ fontSize: 48, marginBottom: 16 }}>📄</div>
              <p style={{ color: "var(--ink-light)", fontSize: 14, marginBottom: 20 }}>Preview available after sign in. Download for the full {note.pages}-page document.</p>
              {!user && <button className="btn-primary" onClick={onLoginClick}>Sign in to Preview</button>}
            </div>
          </div>

          {/* Comments */}
          <div style={{ background: "white", border: "1px solid var(--border)", borderRadius: 20, padding: "28px 32px" }}>
            <h3 style={{ fontSize: 18, fontWeight: 700, marginBottom: 24 }}>Feedback & Comments <span style={{ color: "var(--ink-light)", fontWeight: 400, fontSize: 15 }}>({comments.length})</span></h3>

            <div style={{ marginBottom: 24 }}>
              <textarea
                className="input-field"
                style={{ resize: "vertical", minHeight: 90 }}
                placeholder={user ? "Share your feedback about these notes..." : "Sign in to leave feedback..."}
                value={newComment}
                onChange={e => setNewComment(e.target.value)}
                onClick={() => !user && onLoginClick()}
              />
              <div style={{ marginTop: 10, display: "flex", justifyContent: "flex-end" }}>
                <button className="btn-primary" onClick={handleComment} style={{ fontSize: 14, padding: "10px 22px" }}>Post Feedback</button>
              </div>
            </div>

            <div style={{ display: "flex", flexDirection: "column", gap: 20 }}>
              {comments.map(c => (
                <div key={c.id} style={{ display: "flex", gap: 14 }}>
                  <div className="avatar" style={{ flexShrink: 0 }}>{c.avatar}</div>
                  <div style={{ flex: 1 }}>
                    <div style={{ display: "flex", alignItems: "center", gap: 10, marginBottom: 6 }}>
                      <span style={{ fontWeight: 700, fontSize: 14 }}>{c.user}</span>
                      <span style={{ fontSize: 12, color: "var(--ink-light)" }}>{c.time}</span>
                    </div>
                    <p style={{ fontSize: 14, color: "var(--ink-light)", lineHeight: 1.6 }}>{c.text}</p>
                    <button style={{ fontSize: 12, color: "var(--ink-light)", background: "none", border: "none", cursor: "pointer", marginTop: 6, display: "flex", alignItems: "center", gap: 4 }}>
                      <Icon name="heart" size={12} /> {c.likes} Helpful
                    </button>
                  </div>
                </div>
              ))}
            </div>
          </div>
        </div>

        {/* Sidebar */}
        <div style={{ display: "flex", flexDirection: "column", gap: 16 }}>
          {/* Download CTA */}
          <div style={{ background: "white", border: "1px solid var(--border)", borderRadius: 20, padding: 24 }}>
            <div style={{ display: "flex", justifyContent: "center", marginBottom: 12 }}>
              <div style={{ display: "flex", gap: 4 }}>
                <Stars rating={note.rating} />
              </div>
            </div>
            <div style={{ textAlign: "center", marginBottom: 20 }}>
              <span className="display-font" style={{ fontSize: 36, fontWeight: 900, color: "var(--accent)" }}>{note.rating}</span>
              <span style={{ fontSize: 14, color: "var(--ink-light)", marginLeft: 6 }}>/ 5.0</span>
            </div>

            <button
              className={downloaded ? "btn-ghost" : "btn-primary"}
              style={{ width: "100%", display: "flex", alignItems: "center", justifyContent: "center", gap: 8, marginBottom: 12, padding: "14px" }}
              onClick={() => { if (!user) { onLoginClick(); return; } setDownloaded(true); }}
            >
              {downloaded ? <><Icon name="check" size={16} /> Downloaded!</> : <><Icon name="download" size={16} color="white" /> Download Free</>}
            </button>

            <button
              style={{ width: "100%", display: "flex", alignItems: "center", justifyContent: "center", gap: 8, padding: "12px", borderRadius: 10, border: "1.5px solid", fontSize: 14, fontWeight: 600, cursor: "pointer", transition: "all 0.2s",
                background: liked ? "var(--accent-pale)" : "white",
                color: liked ? "var(--accent)" : "var(--ink-light)",
                borderColor: liked ? "var(--accent-light)" : "var(--border)"
              }}
              onClick={() => { if (!user) { onLoginClick(); return; } setLiked(!liked); }}
            >
              <Icon name="heart" size={16} color={liked ? "var(--accent)" : "currentColor"} />
              {liked ? "Liked!" : "Like this note"} · {note.likes + (liked ? 1 : 0)}
            </button>

            <div style={{ marginTop: 20, paddingTop: 20, borderTop: "1px solid var(--border)" }}>
              <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 10 }}>
                <span style={{ fontSize: 13, color: "var(--ink-light)" }}>Downloads</span>
                <span style={{ fontSize: 13, fontWeight: 700 }}>{note.downloads.toLocaleString()}</span>
              </div>
              <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 10 }}>
                <span style={{ fontSize: 13, color: "var(--ink-light)" }}>Pages</span>
                <span style={{ fontSize: 13, fontWeight: 700 }}>{note.pages}</span>
              </div>
              <div style={{ display: "flex", justifyContent: "space-between" }}>
                <span style={{ fontSize: 13, color: "var(--ink-light)" }}>File size</span>
                <span style={{ fontSize: 13, fontWeight: 700 }}>{note.fileSize}</span>
              </div>
            </div>
          </div>

          {/* Rate this */}
          <div style={{ background: "var(--gold-light)", border: "1px solid rgba(196,154,60,0.3)", borderRadius: 20, padding: 24 }}>
            <h4 style={{ fontSize: 15, fontWeight: 700, marginBottom: 4 }}>Rate these notes</h4>
            <p style={{ fontSize: 12, color: "var(--ink-light)", marginBottom: 16 }}>Your rating helps others find quality content.</p>
            <div style={{ display: "flex", gap: 8, justifyContent: "center" }}>
              {[1,2,3,4,5].map(s => (
                <button key={s} onMouseEnter={() => setHoverRating(s)} onMouseLeave={() => setHoverRating(0)}
                  onClick={() => { if (!user) { onLoginClick(); return; } setRating(s); }}
                  style={{ fontSize: 28, background: "none", border: "none", cursor: "pointer", color: s <= (hoverRating || rating) ? "var(--gold)" : "var(--border)", transition: "color 0.15s" }}>★</button>
              ))}
            </div>
            {rating > 0 && <p style={{ textAlign: "center", fontSize: 13, color: "var(--sage)", fontWeight: 600, marginTop: 8 }}>Thanks for rating!</p>}
          </div>

          {/* Share */}
          <div style={{ background: "white", border: "1px solid var(--border)", borderRadius: 20, padding: 20 }}>
            <h4 style={{ fontSize: 14, fontWeight: 700, marginBottom: 14 }}>Share these notes</h4>
            <div style={{ display: "flex", gap: 10 }}>
              {["Copy link", "WhatsApp", "Email"].map(s => (
                <button key={s} style={{ flex: 1, padding: "8px 4px", borderRadius: 8, border: "1.5px solid var(--border)", background: "white", fontSize: 11, fontWeight: 600, cursor: "pointer", color: "var(--ink-light)", transition: "all 0.2s" }}
                  onMouseEnter={e => e.target.style.borderColor = "var(--accent-light)"}
                  onMouseLeave={e => e.target.style.borderColor = "var(--border)"}
                >{s}</button>
              ))}
            </div>
          </div>
        </div>
      </div>
    </div>
  );
};

// ─── TRENDING PAGE ────────────────────────────────────────────────────────────
const TrendingPage = ({ setPage, setSelectedNote }) => {
  const sorted = [...MOCK_NOTES].sort((a, b) => b.downloads - a.downloads);

  return (
    <div style={{ maxWidth: 1200, margin: "0 auto", padding: "40px 24px" }}>
      <div style={{ marginBottom: 40 }}>
        <div className="section-label" style={{ marginBottom: 8 }}>🔥 This Week</div>
        <h1 className="display-font" style={{ fontSize: 38, fontWeight: 900, color: "var(--ink)", letterSpacing: "-0.02em" }}>Trending Notes</h1>
        <p style={{ fontSize: 15, color: "var(--ink-light)", marginTop: 8 }}>The most downloaded and highest-rated notes right now.</p>
      </div>

      {/* Top 3 Hero */}
      <div style={{ display: "grid", gridTemplateColumns: "repeat(3, 1fr)", gap: 20, marginBottom: 40 }}>
        {sorted.slice(0, 3).map((note, i) => (
          <div key={note.id} className="card" style={{ padding: 24, cursor: "pointer", position: "relative", overflow: "hidden" }} onClick={() => { setSelectedNote(note); setPage("note"); }}>
            <div style={{ position: "absolute", top: 16, right: 20, fontSize: 32, fontWeight: 900, color: i === 0 ? "var(--gold)" : i === 1 ? "#9CA3AF" : "#B45309", opacity: 0.15, fontFamily: "serif" }}>
              #{i + 1}
            </div>
            <div style={{ display: "flex", alignItems: "center", gap: 10, marginBottom: 16 }}>
              <span style={{ fontSize: 22, fontWeight: 900, color: i === 0 ? "var(--gold)" : "var(--ink-light)" }}>#{i + 1}</span>
              {i === 0 && <span className="badge" style={{ background: "var(--gold-light)", color: "var(--gold)" }}>🏆 #1 This Week</span>}
            </div>
            <h3 className="display-font" style={{ fontSize: 18, fontWeight: 800, marginBottom: 10, color: "var(--ink)" }}>{note.title}</h3>
            <div style={{ display: "flex", gap: 16 }}>
              <span style={{ fontSize: 13, color: "var(--ink-light)", display: "flex", alignItems: "center", gap: 4 }}><Icon name="download" size={13} /> {note.downloads}</span>
              <span style={{ fontSize: 13, color: "var(--ink-light)", display: "flex", alignItems: "center", gap: 4 }}><Icon name="heart" size={13} /> {note.likes}</span>
            </div>
          </div>
        ))}
      </div>

      {/* Rest list */}
      <div style={{ display: "flex", flexDirection: "column", gap: 12 }}>
        {sorted.slice(3).map((note, i) => (
          <div key={note.id} className="card" style={{ padding: "20px 24px", cursor: "pointer", display: "flex", alignItems: "center", gap: 20 }} onClick={() => { setSelectedNote(note); setPage("note"); }}>
            <span style={{ fontSize: 20, fontWeight: 900, color: "var(--border)", minWidth: 32 }}>#{i + 4}</span>
            <div style={{ flex: 1 }}>
              <div style={{ display: "flex", gap: 8, alignItems: "center", marginBottom: 4 }}>
                <span className="badge" style={{ background: "var(--accent-pale)", color: "var(--accent)", fontSize: 11 }}>{note.subject}</span>
                <Stars rating={note.rating} />
              </div>
              <h3 style={{ fontSize: 15, fontWeight: 700, color: "var(--ink)" }}>{note.title}</h3>
            </div>
            <div style={{ display: "flex", gap: 20, flexShrink: 0 }}>
              <div style={{ display: "flex", alignItems: "center", gap: 6 }}>
                <div className="progress-bar" style={{ width: 80 }}>
                  <div className="progress-fill" style={{ width: `${(note.downloads / 900) * 100}%` }} />
                </div>
                <span style={{ fontSize: 13, color: "var(--ink-light)" }}>{note.downloads}</span>
              </div>
            </div>
          </div>
        ))}
      </div>
    </div>
  );
};

// ─── DASHBOARD PAGE ───────────────────────────────────────────────────────────
const DashboardPage = ({ user, onUploadClick, setPage, setSelectedNote }) => {
  const myNotes = MOCK_NOTES.slice(0, 3);
  const totalDownloads = myNotes.reduce((s, n) => s + n.downloads, 0);
  const totalLikes = myNotes.reduce((s, n) => s + n.likes, 0);

  return (
    <div style={{ maxWidth: 1100, margin: "0 auto", padding: "40px 24px" }}>
      {/* Header */}
      <div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-start", marginBottom: 40, flexWrap: "wrap", gap: 16 }}>
        <div style={{ display: "flex", alignItems: "center", gap: 16 }}>
          <div className="avatar" style={{ width: 56, height: 56, fontSize: 20 }}>{user.avatar}</div>
          <div>
            <h1 className="display-font" style={{ fontSize: 28, fontWeight: 900, color: "var(--ink)", letterSpacing: "-0.02em" }}>My Nest</h1>
            <p style={{ fontSize: 14, color: "var(--ink-light)" }}>Welcome back, {user.name} 👋</p>
          </div>
        </div>
        <button className="btn-primary" onClick={onUploadClick} style={{ display: "flex", alignItems: "center", gap: 8 }}>
          <Icon name="upload" size={16} color="white" /> Upload New Notes
        </button>
      </div>

      {/* Stats */}
      <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fit, minmax(180px, 1fr))", gap: 16, marginBottom: 40 }}>
        {[
          { label: "Notes Shared", value: myNotes.length, icon: "file", color: "var(--accent)" },
          { label: "Total Downloads", value: totalDownloads.toLocaleString(), icon: "download", color: "var(--sage)" },
          { label: "Total Likes", value: totalLikes, icon: "heart", color: "#E91E63" },
          { label: "Avg Rating", value: "4.8 ★", icon: "star", color: "var(--gold)" },
        ].map((s, i) => (
          <div key={i} style={{ background: "white", border: "1px solid var(--border)", borderRadius: 16, padding: 24 }}>
            <div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-start" }}>
              <div>
                <div style={{ fontSize: 28, fontWeight: 900, color: "var(--ink)", letterSpacing: "-0.02em" }}>{s.value}</div>
                <div style={{ fontSize: 13, color: "var(--ink-light)", marginTop: 4 }}>{s.label}</div>
              </div>
              <div style={{ background: "var(--cream)", borderRadius: 12, padding: 10 }}>
                <Icon name={s.icon} size={20} color={s.color} />
              </div>
            </div>
          </div>
        ))}
      </div>

      {/* My Notes */}
      <h2 style={{ fontSize: 20, fontWeight: 700, marginBottom: 20 }}>My Uploaded Notes</h2>
      <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill, minmax(300px, 1fr))", gap: 20, marginBottom: 40 }}>
        {myNotes.map(note => (
          <NoteCard key={note.id} note={note} onClick={() => { setSelectedNote(note); setPage("note"); }} />
        ))}
      </div>

      {/* Saved notes */}
      <div style={{ background: "var(--sage-light)", border: "1px solid rgba(92,122,106,0.2)", borderRadius: 20, padding: 28 }}>
        <h3 style={{ fontSize: 17, fontWeight: 700, color: "var(--sage)", marginBottom: 8 }}>📚 Saved Notes</h3>
        <p style={{ fontSize: 14, color: "var(--ink-light)", marginBottom: 16 }}>You haven't saved any notes yet. Browse and like notes to save them here.</p>
        <button className="btn-ghost" onClick={() => setPage("browse")}>Browse Notes →</button>
      </div>
    </div>
  );
};

// ─── LOGIN MODAL ──────────────────────────────────────────────────────────────
const LoginModal = ({ onClose, onLogin }) => {
  const [mode, setMode] = useState("login");
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");
  const [loading, setLoading] = useState(false);
  const [googleLoading, setGoogleLoading] = useState(false);

  const handleGoogle = () => {
    setGoogleLoading(true);
    setTimeout(() => {
      setGoogleLoading(false);
      onLogin({ name: "Zara Student", email: "zara@gmail.com", avatar: "ZS" });
      onClose();
    }, 1800);
  };

  const handleEmail = () => {
    if (!email) return;
    setLoading(true);
    setTimeout(() => {
      setLoading(false);
      const displayName = name || email.split("@")[0];
      const initials = displayName.split(" ").map(w => w[0]).join("").toUpperCase().slice(0, 2);
      onLogin({ name: displayName, email, avatar: initials });
      onClose();
    }, 1200);
  };

  return (
    <div className="modal-overlay" onClick={e => e.target === e.currentTarget && onClose()}>
      <div className="modal">
        <div style={{ padding: "32px 36px 28px" }}>
          <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 28 }}>
            <div style={{ display: "flex", alignItems: "center", gap: 10 }}>
              <div style={{ width: 32, height: 32, background: "var(--accent)", borderRadius: 8, display: "flex", alignItems: "center", justifyContent: "center" }}>
                <Icon name="book" size={16} color="white" />
              </div>
              <span className="display-font" style={{ fontSize: 20, fontWeight: 800 }}>StudyNest</span>
            </div>
            <button onClick={onClose} style={{ background: "var(--cream)", border: "none", borderRadius: 8, padding: 8, cursor: "pointer" }}>
              <Icon name="close" size={18} color="var(--ink-light)" />
            </button>
          </div>

          <h2 className="display-font" style={{ fontSize: 26, fontWeight: 800, color: "var(--ink)", marginBottom: 6 }}>
            {mode === "login" ? "Welcome back!" : "Join StudyNest"}
          </h2>
          <p style={{ fontSize: 14, color: "var(--ink-light)", marginBottom: 28 }}>
            {mode === "login" ? "Sign in to access your notes and community." : "Free forever · No credit card needed."}
          </p>

          {/* Google btn */}
          <button
            onClick={handleGoogle}
            style={{ width: "100%", display: "flex", alignItems: "center", justifyContent: "center", gap: 12, padding: "13px 20px", background: "white", border: "1.5px solid var(--border)", borderRadius: 10, fontSize: 15, fontWeight: 600, cursor: "pointer", transition: "all 0.2s", marginBottom: 20 }}
            onMouseEnter={e => { e.currentTarget.style.borderColor = "#4285F4"; e.currentTarget.style.boxShadow = "0 2px 12px rgba(66,133,244,0.15)"; }}
            onMouseLeave={e => { e.currentTarget.style.borderColor = "var(--border)"; e.currentTarget.style.boxShadow = "none"; }}
          >
            {googleLoading ? (
              <div style={{ width: 20, height: 20, border: "2px solid var(--border)", borderTopColor: "#4285F4", borderRadius: "50%", animation: "spin 0.8s linear infinite" }} />
            ) : <Icon name="google" size={20} />}
            {googleLoading ? "Connecting..." : "Continue with Google"}
          </button>

          <div style={{ display: "flex", alignItems: "center", gap: 12, marginBottom: 20 }}>
            <div style={{ flex: 1, height: 1, background: "var(--border)" }} />
            <span style={{ fontSize: 12, color: "var(--ink-light)", fontWeight: 500 }}>or</span>
            <div style={{ flex: 1, height: 1, background: "var(--border)" }} />
          </div>

          {mode === "signup" && (
            <div style={{ marginBottom: 14 }}>
              <label style={{ fontSize: 13, fontWeight: 600, display: "block", marginBottom: 6 }}>Full Name</label>
              <input className="input-field" placeholder="Your name" value={name} onChange={e => setName(e.target.value)} />
            </div>
          )}

          <div style={{ marginBottom: 14 }}>
            <label style={{ fontSize: 13, fontWeight: 600, display: "block", marginBottom: 6 }}>Email</label>
            <input className="input-field" type="email" placeholder="you@university.edu" value={email} onChange={e => setEmail(e.target.value)} onKeyDown={e => e.key === "Enter" && handleEmail()} />
          </div>

          {mode === "login" && (
            <div style={{ marginBottom: 20 }}>
              <label style={{ fontSize: 13, fontWeight: 600, display: "block", marginBottom: 6 }}>Password</label>
              <input className="input-field" type="password" placeholder="••••••••" />
            </div>
          )}

          <button className="btn-primary" style={{ width: "100%", padding: "14px", fontSize: 15 }} onClick={handleEmail} disabled={loading}>
            {loading ? "Signing in..." : mode === "login" ? "Sign In" : "Create Free Account"}
          </button>

          <p style={{ textAlign: "center", fontSize: 13, color: "var(--ink-light)", marginTop: 20 }}>
            {mode === "login" ? "New to StudyNest? " : "Already have an account? "}
            <button onClick={() => setMode(mode === "login" ? "signup" : "login")} style={{ color: "var(--accent)", fontWeight: 700, background: "none", border: "none", cursor: "pointer", fontSize: 13 }}>
              {mode === "login" ? "Create account" : "Sign in"}
            </button>
          </p>
        </div>
      </div>
      <style>{`@keyframes spin { to { transform: rotate(360deg); }}`}</style>
    </div>
  );
};

// ─── UPLOAD MODAL ─────────────────────────────────────────────────────────────
const UploadModal = ({ onClose, user }) => {
  const [step, setStep] = useState(1);
  const [dragOver, setDragOver] = useState(false);
  const [file, setFile] = useState(null);
  const [progress, setProgress] = useState(0);
  const [uploading, setUploading] = useState(false);
  const [done, setDone] = useState(false);
  const [form, setForm] = useState({ title: "", subject: "Mathematics", description: "", tags: "" });
  const fileRef = useRef();

  const handleDrop = e => {
    e.preventDefault();
    setDragOver(false);
    const f = e.dataTransfer.files[0];
    if (f) { setFile(f); setStep(2); }
  };

  const handleFileSelect = e => {
    const f = e.target.files[0];
    if (f) { setFile(f); setStep(2); }
  };

  const handleUpload = () => {
    if (!form.title) return;
    setUploading(true);
    let p = 0;
    const iv = setInterval(() => {
      p += Math.random() * 18 + 5;
      if (p >= 100) { p = 100; clearInterval(iv); setUploading(false); setDone(true); }
      setProgress(Math.min(p, 100));
    }, 200);
  };

  return (
    <div className="modal-overlay" onClick={e => e.target === e.currentTarget && onClose()}>
      <div className="modal" style={{ maxWidth: 560 }}>
        <div style={{ padding: "28px 32px" }}>
          {/* Header */}
          <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 24 }}>
            <h2 className="display-font" style={{ fontSize: 22, fontWeight: 800, color: "var(--ink)" }}>
              {done ? "🎉 Uploaded!" : step === 1 ? "Share Your Notes" : "Add Details"}
            </h2>
            <button onClick={onClose} style={{ background: "var(--cream)", border: "none", borderRadius: 8, padding: 8, cursor: "pointer" }}>
              <Icon name="close" size={18} color="var(--ink-light)" />
            </button>
          </div>

          {/* Steps indicator */}
          {!done && (
            <div style={{ display: "flex", gap: 8, marginBottom: 28 }}>
              {[1, 2, 3].map(s => (
                <div key={s} style={{ flex: 1, height: 3, borderRadius: 2, background: step >= s ? "var(--accent)" : "var(--border)", transition: "background 0.3s" }} />
              ))}
            </div>
          )}

          {done ? (
            <div style={{ textAlign: "center", padding: "20px 0 10px" }}>
              <div style={{ fontSize: 64, marginBottom: 16, animation: "float 2s ease infinite" }}>📚</div>
              <h3 style={{ fontSize: 22, fontWeight: 800, color: "var(--ink)", marginBottom: 8 }}>Your notes are live!</h3>
              <p style={{ color: "var(--ink-light)", marginBottom: 28 }}>
                <b>"{form.title}"</b> is now available for thousands of students to discover and download.
              </p>
              <div style={{ background: "var(--sage-light)", borderRadius: 16, padding: "16px 20px", marginBottom: 28 }}>
                <div style={{ display: "flex", justify: "space-between", gap: 16, flexWrap: "wrap" }}>
                  {[["Subject", form.subject], ["File", file?.name], ["Size", file ? (file.size / 1024 / 1024).toFixed(1) + " MB" : "—"]].map(([k, v]) => (
                    <div key={k}>
                      <div style={{ fontSize: 11, color: "var(--sage)", fontWeight: 700, textTransform: "uppercase" }}>{k}</div>
                      <div style={{ fontSize: 13, fontWeight: 600 }}>{v}</div>
                    </div>
                  ))}
                </div>
              </div>
              <button className="btn-primary" onClick={onClose} style={{ width: "100%", padding: "14px" }}>Back to StudyNest</button>
            </div>
          ) : step === 1 ? (
            <>
              <div
                className={`upload-zone ${dragOver ? "drag-over" : ""}`}
                onDragOver={e => { e.preventDefault(); setDragOver(true); }}
                onDragLeave={() => setDragOver(false)}
                onDrop={handleDrop}
                onClick={() => fileRef.current.click()}
              >
                <div style={{ fontSize: 40, marginBottom: 16 }}>📄</div>
                <h3 style={{ fontSize: 17, fontWeight: 700, marginBottom: 8 }}>Drop your file here</h3>
                <p style={{ color: "var(--ink-light)", fontSize: 14, marginBottom: 20 }}>PDF, DOCX, PPT, Images · Max 50MB</p>
                <button className="btn-outline" style={{ pointerEvents: "none" }}>Choose File</button>
              </div>
              <input ref={fileRef} type="file" style={{ display: "none" }} accept=".pdf,.doc,.docx,.ppt,.pptx,.png,.jpg" onChange={handleFileSelect} />

              <div style={{ marginTop: 20, display: "grid", gridTemplateColumns: "1fr 1fr 1fr", gap: 10 }}>
                {["PDF", "DOCX", "PPT", "Images", "Text", "Any file"].map(t => (
                  <div key={t} style={{ background: "var(--cream)", borderRadius: 8, padding: "8px", textAlign: "center", fontSize: 12, fontWeight: 600, color: "var(--ink-light)" }}>
                    {t} ✓
                  </div>
                ))}
              </div>
            </>
          ) : (
            <>
              <div style={{ background: "var(--sage-light)", borderRadius: 10, padding: "12px 16px", marginBottom: 20, display: "flex", alignItems: "center", gap: 12 }}>
                <Icon name="file" size={20} color="var(--sage)" />
                <div>
                  <div style={{ fontSize: 13, fontWeight: 700, color: "var(--ink)" }}>{file?.name}</div>
                  <div style={{ fontSize: 12, color: "var(--ink-light)" }}>{file ? (file.size / 1024 / 1024).toFixed(2) + " MB" : ""}</div>
                </div>
              </div>

              <div style={{ display: "flex", flexDirection: "column", gap: 16 }}>
                <div>
                  <label style={{ fontSize: 13, fontWeight: 600, display: "block", marginBottom: 6 }}>Note Title *</label>
                  <input className="input-field" placeholder="e.g., Calculus II — Integration Notes" value={form.title} onChange={e => setForm({ ...form, title: e.target.value })} />
                </div>
                <div>
                  <label style={{ fontSize: 13, fontWeight: 600, display: "block", marginBottom: 6 }}>Subject</label>
                  <select className="input-field" value={form.subject} onChange={e => setForm({ ...form, subject: e.target.value })}>
                    {SUBJECTS.filter(s => s !== "All").map(s => <option key={s}>{s}</option>)}
                  </select>
                </div>
                <div>
                  <label style={{ fontSize: 13, fontWeight: 600, display: "block", marginBottom: 6 }}>Description</label>
                  <textarea className="input-field" style={{ resize: "vertical", minHeight: 80 }} placeholder="What's covered in these notes?" value={form.description} onChange={e => setForm({ ...form, description: e.target.value })} />
                </div>
                <div>
                  <label style={{ fontSize: 13, fontWeight: 600, display: "block", marginBottom: 6 }}>Tags (comma separated)</label>
                  <input className="input-field" placeholder="calculus, integration, exam prep" value={form.tags} onChange={e => setForm({ ...form, tags: e.target.value })} />
                </div>
              </div>

              {uploading && (
                <div style={{ marginTop: 20 }}>
                  <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 8 }}>
                    <span style={{ fontSize: 13, fontWeight: 600 }}>Uploading...</span>
                    <span style={{ fontSize: 13, color: "var(--accent)", fontWeight: 700 }}>{Math.round(progress)}%</span>
                  </div>
                  <div className="progress-bar">
                    <div className="progress-fill" style={{ width: `${progress}%` }} />
                  </div>
                </div>
              )}

              <div style={{ display: "flex", gap: 12, marginTop: 24 }}>
                <button className="btn-ghost" onClick={() => setStep(1)}>← Back</button>
                <button className="btn-primary" style={{ flex: 1, padding: "13px" }} onClick={handleUpload} disabled={uploading || !form.title}>
                  {uploading ? "Uploading..." : "Publish Notes 🚀"}
                </button>
              </div>
            </>
          )}
        </div>
      </div>
    </div>
  );
};

// ─── APP ──────────────────────────────────────────────────────────────────────
export default function App() {
  const [page, setPage] = useState("home");
  const [user, setUser] = useState(null);
  const [selectedNote, setSelectedNote] = useState(null);
  const [showLogin, setShowLogin] = useState(false);
  const [showUpload, setShowUpload] = useState(false);

  const handleUploadClick = () => {
    if (!user) { setShowLogin(true); return; }
    setShowUpload(true);
  };

  const handleLogin = (userData) => setUser(userData);
  const handleLogout = () => { setUser(null); if (page === "dashboard") setPage("home"); };

  return (
    <>
      <GlobalStyle />
      <div style={{ minHeight: "100vh", display: "flex", flexDirection: "column" }}>
        <Navbar
          user={user}
          setPage={setPage}
          page={page}
          onLoginClick={() => setShowLogin(true)}
          onLogout={handleLogout}
          onUploadClick={handleUploadClick}
        />

        <main style={{ flex: 1 }}>
          {page === "home" && <HomePage setPage={setPage} user={user} onLoginClick={() => setShowLogin(true)} onUploadClick={handleUploadClick} />}
          {page === "browse" && <BrowsePage setPage={setPage} setSelectedNote={setSelectedNote} user={user} onLoginClick={() => setShowLogin(true)} />}
          {page === "trending" && <TrendingPage setPage={setPage} setSelectedNote={setSelectedNote} />}
          {page === "note" && <NoteDetailPage note={selectedNote} setPage={setPage} user={user} onLoginClick={() => setShowLogin(true)} />}
          {page === "dashboard" && user && <DashboardPage user={user} onUploadClick={handleUploadClick} setPage={setPage} setSelectedNote={setSelectedNote} />}
        </main>

        {showLogin && <LoginModal onClose={() => setShowLogin(false)} onLogin={handleLogin} />}
        {showUpload && user && <UploadModal onClose={() => setShowUpload(false)} user={user} />}
      </div>
    </>
  );
}
