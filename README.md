
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#101b35">
<title>Our Uni AI | Intelligent University Ecosystem</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700;800&family=Space+Grotesk:wght@400;500;600;700&display=swap');

:root {
  --navy:#101b35;
  --navy2:#172746;
  --blue:#3979f6;
  --blue-light:#eaf1ff;
  --ink:#19243a;
  --muted:#7b879b;
  --bg:#f5f7fb;
  --white:#ffffff;
  --border:#e9edf4;
  --green:#159c70;
  --shadow:0 8px 28px rgba(25,40,75,.055);
}

* {box-sizing:border-box;margin:0;padding:0}

body {
  font-family:'DM Sans',sans-serif;
  background:var(--bg);
  color:var(--ink);
  min-height:100vh;
}

button,input,textarea {font:inherit}
button {cursor:pointer}

.app {display:flex;min-height:100vh}

/* SIDEBAR */

.sidebar {
  width:255px;
  background:var(--navy);
  color:white;
  position:fixed;
  top:0;bottom:0;left:0;
  padding:25px 17px;
  display:flex;
  flex-direction:column;
  z-index:20;
  transition:transform .25s;
}

.brand {
  display:flex;
  align-items:center;
  gap:12px;
  padding:4px 10px 30px;
}

.brand-icon {
  width:42px;height:42px;
  border-radius:13px;
  background:linear-gradient(140deg,#4b8bff,#2352cb);
  display:grid;place-items:center;
  font-size:22px;font-weight:800;
  box-shadow:0 5px 20px #3979f655;
}

.brand-name {
  font-family:'Space Grotesk',sans-serif;
  font-size:20px;font-weight:700;
  letter-spacing:-.8px;
}

.brand-sub {
  font-size:9px;
  color:#8ea2c6;
  letter-spacing:2px;
  margin-top:3px;
}

.nav-label {
  color:#7889a8;
  font-size:10px;
  font-weight:700;
  letter-spacing:1.5px;
  padding:13px 12px 9px;
}

.nav-link {
  display:flex;
  align-items:center;
  gap:13px;
  padding:12px 13px;
  margin:3px 0;
  border-radius:9px;
  color:#aab8d0;
  font-size:13px;
  font-weight:500;
  border:0;
  background:transparent;
  width:100%;
  text-align:left;
  transition:.2s;
}

.nav-link:hover,.nav-link.active {
  background:#263d65;
  color:white;
}

.nav-link.active {
  box-shadow:inset 3px 0 #5c96ff;
}

.nav-icon {
  width:20px;
  text-align:center;
  font-size:17px;
}

.sidebar-bottom {margin-top:auto}

.sidebar-card {
  background:#1c3154;
  border:1px solid #304568;
  border-radius:12px;
  padding:15px;
  margin-bottom:17px;
}

.sidebar-card strong {font-size:12px}
.sidebar-card p {
  font-size:11px;
  color:#a5b5d1;
  line-height:1.6;
  margin:7px 0 12px;
}

.sidebar-card button {
  background:#3979f6;
  border:0;color:white;
  padding:9px 12px;
  border-radius:7px;
  font-size:11px;font-weight:700;
  width:100%;
}

.profile {
  display:flex;align-items:center;
  gap:10px;padding:14px 7px 0;
  border-top:1px solid #2c3d5c;
}

.avatar {
  width:36px;height:36px;
  border-radius:50%;
  background:#dce8ff;
  color:#2859b9;
  display:grid;place-items:center;
  font-weight:800;font-size:13px;
}

.profile strong {font-size:12px}
.profile small {display:block;color:#8fa1c1;font-size:10px;margin-top:3px}

/* MAIN */

.main {
  margin-left:255px;
  width:calc(100% - 255px);
  min-height:100vh;
}

.topbar {
  height:76px;
  background:white;
  border-bottom:1px solid var(--border);
  padding:0 38px;
  display:flex;
  align-items:center;
  justify-content:space-between;
  position:sticky;
  top:0;
  z-index:10;
}

.top-left {display:flex;align-items:center;gap:14px}

.breadcrumb {
  color:var(--muted);
  font-size:12px;
}

.breadcrumb strong {color:var(--ink)}

.top-right {display:flex;align-items:center;gap:17px}

.search {
  border:1px solid var(--border);
  background:#f8f9fc;
  border-radius:8px;
  padding:10px 13px;
  width:210px;
  font-size:11px;
  outline:none;
}

.search:focus {border-color:var(--blue)}

.icon-btn {
  border:0;background:transparent;
  font-size:19px;color:#64718a;
  position:relative;
}

.notification-dot {
  width:6px;height:6px;
  background:#ed6572;
  border-radius:50%;
  position:absolute;right:0;top:1px;
}

.menu-btn {
  display:none;
  background:none;border:0;
  font-size:23px;
}

.content {
  max-width:1500px;
  margin:auto;
  padding:34px 38px 55px;
}

.page {display:none}
.page.active {display:block;animation:fade .3s}

@keyframes fade {
  from {opacity:0;transform:translateY(5px)}
  to {opacity:1;transform:translateY(0)}
}

/* GENERAL */

.eyebrow {
  color:var(--blue);
  text-transform:uppercase;
  font-size:10px;
  font-weight:800;
  letter-spacing:1.6px;
  margin-bottom:10px;
}

.page-heading {
  font-family:'Space Grotesk',sans-serif;
  font-size:27px;
  font-weight:700;
  letter-spacing:-1px;
}

.subtitle {
  color:var(--muted);
  font-size:12px;
  margin-top:7px;
  line-height:1.7;
}

.section-heading {
  font-family:'Space Grotesk',sans-serif;
  font-size:16px;
  font-weight:700;
}

.section-row {
  display:flex;justify-content:space-between;
  align-items:center;
  margin:30px 0 16px;
}

.text-link {
  color:var(--blue);
  font-size:11px;font-weight:700;
  border:0;background:none;
}

.card {
  background:white;
  border:1px solid var(--border);
  border-radius:13px;
  padding:21px;
  box-shadow:var(--shadow);
}

.grid {display:grid;gap:17px}
.stats-grid {grid-template-columns:repeat(4,1fr);margin-top:27px}

.stat-card {
  padding:19px;
  position:relative;
  overflow:hidden;
}

.stat-top {
  display:flex;justify-content:space-between;
  align-items:center;
}

.stat-icon {
  width:39px;height:39px;
  display:grid;place-items:center;
  background:var(--blue-light);
  color:var(--blue);
  border-radius:10px;
  font-size:18px;
}

.stat-number {
  font-family:'Space Grotesk',sans-serif;
  font-size:27px;font-weight:700;
  margin-top:17px;
}

.stat-label {font-size:11px;color:var(--muted);margin-top:3px}
.stat-note {font-size:10px;color:var(--green);margin-top:10px}

/* HERO */

.hero {
  background:linear-gradient(115deg,#122344 0%,#1d3d70 62%,#2855a0 100%);
  border-radius:17px;
  padding:35px 35px;
  color:white;
  position:relative;
  overflow:hidden;
  min-height:205px;
  display:flex;align-items:center;
}

.hero:before {
  content:"";
  position:absolute;
  width:300px;height:300px;
  border:1px solid #ffffff18;
  border-radius:50%;
  right:80px;top:-150px;
  box-shadow:0 0 0 35px #ffffff08,0 0 0 70px #ffffff06;
}

.hero-content {position:relative;z-index:1;max-width:600px}
.hero-label {
  color:#a9c8ff;font-size:10px;
  font-weight:700;letter-spacing:1.5px;
  text-transform:uppercase;
}

.hero h1 {
  font-family:'Space Grotesk',sans-serif;
  font-size:31px;
  line-height:1.2;
  margin:13px 0 10px;
  letter-spacing:-1px;
}

.hero p {
  color:#c4d3ec;
  font-size:12px;line-height:1.7;
  max-width:490px;
}

.hero-actions {display:flex;gap:10px;margin-top:20px;flex-wrap:wrap}

.primary-btn,.secondary-btn {
  border:0;border-radius:8px;
  padding:11px 16px;
  font-size:11px;font-weight:700;
}

.primary-btn {background:#fff;color:#204c9e}
.secondary-btn {
  background:#ffffff16;color:white;
  border:1px solid #ffffff35;
}

/* DASHBOARD */

.dashboard-grid {
  display:grid;
  grid-template-columns:1.55fr 1fr;
  gap:17px;
}

.module-grid {grid-template-columns:repeat(3,1fr)}

.module-card {
  padding:20px;
  cursor:pointer;
  transition:.2s;
}

.module-card:hover {
  transform:translateY(-3px);
  border-color:#c7d8ff;
}

.module-icon {
  width:43px;height:43px;
  border-radius:11px;
  display:grid;place-items:center;
  font-size:20px;margin-bottom:15px;
}

.module-card h3 {font-size:13px;margin-bottom:7px}
.module-card p {font-size:10px;color:var(--muted);line-height:1.7}
.module-arrow {color:var(--blue);font-size:11px;font-weight:700;margin-top:15px}

.activity-item {
  display:flex;gap:12px;
  padding:13px 0;
  border-bottom:1px solid var(--border);
}

.activity-item:last-child {border:0}
.activity-icon {
  width:34px;height:34px;
  border-radius:9px;
  display:grid;place-items:center;
  background:#eef3ff;font-size:15px;
}

.activity-item strong {font-size:11px}
.activity-item p {font-size:10px;color:var(--muted);margin-top:4px}

/* PAGE CONTENT */

.tool-grid {grid-template-columns:repeat(2,1fr);margin-top:24px}

.tool-card h3 {font-size:14px;margin:13px 0 7px}
.tool-card p {font-size:11px;color:var(--muted);line-height:1.7}
.tool-card button {
  margin-top:15px;
  background:var(--blue-light);
  color:var(--blue);
  border:0;border-radius:7px;
  padding:9px 12px;
  font-size:10px;font-weight:700;
}

.input-box {
  width:100%;
  border:1px solid var(--border);
  border-radius:9px;
  padding:12px;
  margin-top:12px;
  font-size:12px;
  outline:none;
  resize:vertical;
}

.input-box:focus {border-color:var(--blue)}

.chat-window {
  border:1px solid var(--border);
  border-radius:12px;
  background:white;
  margin-top:20px;
  min-height:350px;
  display:flex;flex-direction:column;
}

.chat-messages {
  flex:1;padding:20px;
  display:flex;flex-direction:column;gap:15px;
}

.message {
  max-width:85%;
  padding:13px 15px;
  border-radius:11px;
  font-size:12px;line-height:1.7;
}

.message.ai {background:#f0f4fc;align-self:flex-start}
.message.user {background:#e6efff;align-self:flex-end}

.chat-input {
  display:flex;gap:10px;
  padding:14px;
  border-top:1px solid var(--border);
}

.chat-input input {
  flex:1;border:1px solid var(--border);
  padding:12px;border-radius:8px;
  outline:none;font-size:12px;
}

.chat-input button {
  background:var(--blue);color:white;
  border:0;border-radius:8px;
  padding:0 18px;font-size:12px;font-weight:700;
}

.result-box {
  background:#f6f8fc;
  border:1px solid var(--border);
  border-radius:10px;
  padding:16px;
  margin-top:15px;
  font-size:12px;
  line-height:1.8;
  white-space:pre-wrap;
}

.empty-state {
  text-align:center;padding:35px 15px;
  color:var(--muted);font-size:12px;
}

.footer {
  margin-top:45px;padding-top:20px;
  border-top:1px solid var(--border);
  color:#98a2b3;font-size:10px;
  display:flex;justify-content:space-between;
  gap:12px;flex-wrap:wrap;
}

.tag {
  display:inline-block;
  background:#edf3ff;color:#356bd2;
  border-radius:5px;padding:5px 8px;
  font-size:9px;font-weight:700;
}

@media(max-width:1100px) {
  .stats-grid {grid-template-columns:repeat(2,1fr)}
  .module-grid {grid-template-columns:repeat(2,1fr)}
}

@media(max-width:750px) {
  .sidebar {transform:translateX(-100%)}
  .sidebar.open {transform:translateX(0)}
  .main {margin-left:0;width:100%}
  .topbar {padding:0 17px}
  .menu-btn {display:block}
  .search {width:135px}
  .content {padding:25px 17px}
  .dashboard-grid {grid-template-columns:1fr}
  .hero {padding:25px 21px}
  .hero h1 {font-size:26px}
  .tool-grid {grid-template-columns:1fr}
}

@media(max-width:420px) {
  .stats-grid {grid-template-columns:1fr 1fr}
  .module-grid {grid-template-columns:1fr}
  .search {display:none}
  .stat-number {font-size:23px}
}
</style>
</head>

<body>
<div class="app">

<!-- SIDEBAR -->
<aside class="sidebar" id="sidebar">

  <div class="brand">
    <div class="brand-icon">U</div>
    <div>
      <div class="brand-name">Our Uni AI</div>
      <div class="brand-sub">UNIVERSITY INTELLIGENCE</div>
    </div>
  </div>

  <div class="nav-label">MAIN MENU</div>

  <button class="nav-link active" data-page="dashboard">
    <span class="nav-icon">⌂</span> Dashboard
  </button>
  <button class="nav-link" data-page="learning">
    <span class="nav-icon">◈</span> AI Learning
  </button>
  <button class="nav-link" data-page="research">
    <span class="nav-icon">⌕</span> AI Research
  </button>
  <button class="nav-link" data-page="library">
    <span class="nav-icon">▤</span> Smart Library
  </button>
  <button class="nav-link" data-page="insights">
    <span class="nav-icon">▥</span> University Insights
  </button>

  <div class="nav-label">DISCOVER</div>

  <button class="nav-link" data-page="innovation">
    <span class="nav-icon">✧</span> Innovation Hub
  </button>
  <button class="nav-link" data-page="responsible">
    <span class="nav-icon">⬡</span> Responsible AI
  </button>
  <button class="nav-link" data-page="community">
    <span class="nav-icon">♧</span> Community
  </button>

  <div class="sidebar-bottom">
    <div class="sidebar-card">
      <strong>Explore the future of AI</strong>
      <p>Discover how artificial intelligence can expand human knowledge and potential.</p>
      <button onclick="navigate('innovation')">Explore Innovation →</button>
    </div>

    <div class="profile">
      <div class="avatar">OU</div>
      <div>
        <strong>Our Uni AI</strong>
        <small>Platform Preview · Guest</small>
      </div>
    </div>
  </div>
</aside>

<!-- MAIN CONTENT -->
<main class="main">

<header class="topbar">
  <div class="top-left">
    <button class="menu-btn" onclick="toggleSidebar()">☰</button>
    <div class="breadcrumb">Our Uni AI / <strong id="breadcrumb">Dashboard</strong></div>
  </div>

  <div class="top-right">
    <input class="search" id="globalSearch" placeholder="Search platform..." onkeydown="if(event.key==='Enter')searchPlatform()">
    <button class="icon-btn" onclick="showNotice('Notifications','You are viewing the initial platform preview.')">
      ♧<span class="notification-dot"></span>
    </button>
    <div class="avatar">OU</div>
  </div>
</header>

<div class="content">

<!-- DASHBOARD -->
<section class="page active" id="dashboard">

  <div class="hero">
    <div class="hero-content">
      <div class="hero-label">THE INTELLIGENT UNIVERSITY ECOSYSTEM</div>
      <h1>Welcome to the future<br>of university intelligence.</h1>
      <p>
        A connected ecosystem where artificial intelligence,
        academic knowledge and human creativity come together
        to transform learning, research and innovation.
      </p>
      <div class="hero-actions">
        <button class="primary-btn" onclick="navigate('learning')">Explore AI Learning →</button>
        <button class="secondary-btn" onclick="navigate('research')">Discover Research</button>
      </div>
    </div>
  </div>

  <div class="grid stats-grid">
    <div class="card stat-card">
      <div class="stat-top">
        <span class="stat-label">Platform Modules</span>
        <div class="stat-icon">◈</div>
      </div>
      <div class="stat-number">07</div>
      <div class="stat-note">University ecosystem modules</div>
    </div>

    <div class="card stat-card">
      <div class="stat-top">
        <span class="stat-label">Core Capabilities</span>
        <div class="stat-icon">✧</div>
      </div>
      <div class="stat-number">AI</div>
      <div class="stat-note">Learning, research and discovery</div>
    </div>

    <div class="card stat-card">
      <div class="stat-top">
        <span class="stat-label">User Categories</span>
        <div class="stat-icon">♧</div>
      </div>
      <div class="stat-number">03</div>
      <div class="stat-note">Students, lecturers and administrators</div>
    </div>

    <div class="card stat-card">
      <div class="stat-top">
        <span class="stat-label">Platform Status</span>
        <div class="stat-icon">◎</div>
      </div>
      <div class="stat-number" style="font-size:21px">Preview</div>
      <div class="stat-note">Frontend development stage</div>
    </div>
  </div>

  <div class="section-row">
    <div>
      <div class="section-heading">Explore the ecosystem</div>
      <p class="subtitle">Discover the intelligence behind modern university experiences.</p>
    </div>
  </div>

  <div class="grid module-grid">

    <div class="card module-card" onclick="navigate('learning')">
      <div class="module-icon" style="background:#eaf1ff;color:#3979f6">◈</div>
      <h3>AI Learning Assistant</h3>
      <p>Explore personalized academic support, explanations and learning strategies.</p>
      <div class="module-arrow">Explore learning →</div>
    </div>

    <div class="card module-card" onclick="navigate('research')">
      <div class="module-icon" style="background:#e8f7f1;color:#159c70">⌕</div>
      <h3>AI Research Workspace</h3>
      <p>Discover research ideas, academic questions and structured research planning.</p>
      <div class="module-arrow">Explore research →</div>
    </div>

    <div class="card module-card" onclick="navigate('library')">
      <div class="module-icon" style="background:#fff3e6;color:#e58a35">▤</div>
      <h3>Smart Digital Library</h3>
      <p>Discover academic knowledge and organize learning resources.</p>
      <div class="module-arrow">Explore library →</div>
    </div>

    <div class="card module-card" onclick="navigate('insights')">
      <div class="module-icon" style="background:#f2edff;color:#8457d8">▥</div>
      <h3>University Insights</h3>
      <p>Explore the role of data and AI in university decision-making.</p>
      <div class="module-arrow">Explore insights →</div>
    </div>

    <div class="card module-card" onclick="navigate('innovation')">
      <div class="module-icon" style="background:#fff0f3;color:#df5a79">✧</div>
      <h3>Innovation Hub</h3>
      <p>Discover emerging technologies, AI applications and new possibilities.</p>
      <div class="module-arrow">Explore innovation →</div>
    </div>

    <div class="card module-card" onclick="navigate('responsible')">
      <div class="module-icon" style="background:#e8f5fa;color:#3289a9">⬡</div>
      <h3>Responsible AI Centre</h3>
      <p>Explore AI ethics, academic integrity, transparency and human oversight.</p>
      <div class="module-arrow">Explore responsibility →</div>
    </div>

  </div>

  <div class="section-row">
    <div class="section-heading">Our guiding philosophy</div>
  </div>

  <div class="card" style="background:#eef3ff;border-color:#dce6fb">
    <div class="eyebrow">HUMAN-CENTRED ARTIFICIAL INTELLIGENCE</div>
    <h2 style="font-family:'Space Grotesk';font-size:22px;line-height:1.5;color:#183665">
      "The future of AI is not about human erasure, but the radical transformation of human agency."
    </h2>
    <p class="subtitle">Our Uni AI — Foundational Philosophy</p>
  </div>

</section>

<!-- AI LEARNING -->
<section class="page" id="learning">
  <div class="eyebrow">ACADEMIC INTELLIGENCE</div>
  <h1 class="page-heading">AI Learning Assistant</h1>
  <p class="subtitle">A learning environment designed to support academic understanding and intellectual development.</p>

  <div class="grid tool-grid">
    <div class="card tool-card">
      <div class="module-icon" style="background:#eaf1ff;color:#3979f6">◈</div>
      <h3>Concept Explorer</h3>
      <p>Explore complex academic concepts through simplified explanations and examples.</p>
      <button onclick="setLearningPrompt('Explain artificial intelligence in simple university-level terms.')">Explore a concept</button>
    </div>
    <div class="card tool-card">
      <div class="module-icon" style="background:#e8f7f1;color:#159c70">▤</div>
      <h3>Study Planner</h3>
      <p>Organize academic goals, study activities and revision priorities.</p>
      <button onclick="setLearningPrompt('Help me create a weekly university study plan.')">Create a study plan</button>
    </div>
  </div>

  <div class="section-row">
    <div class="section-heading">Learning conversation</div>
    <span class="tag">DEMO MODE</span>
  </div>

  <div class="chat-window">
    <div class="chat-messages" id="learningMessages">
      <div class="message ai">
        Welcome to Our Uni AI Learning Assistant. I am currently a demonstration interface. Actual AI integration will be added in a later development phase.
        <br><br>What academic concept would you like to explore?
      </div>
    </div>
    <div class="chat-input">
      <input id="learningInput" placeholder="Ask an academic question..." onkeydown="if(event.key==='Enter')sendLearning()">
      <button onclick="sendLearning()">Send ↑</button>
    </div>
  </div>
</section>

<!-- RESEARCH -->
<section class="page" id="research">
  <div class="eyebrow">KNOWLEDGE AND DISCOVERY</div>
  <h1 class="page-heading">AI Research Workspace</h1>
  <p class="subtitle">A digital environment for exploring research problems, developing ideas and organizing academic investigations.</p>

  <div class="grid tool-grid">
    <div class="card tool-card">
      <div class="module-icon" style="background:#eaf1ff;color:#3979f6">⌕</div>
      <h3>Research Topic Explorer</h3>
      <p>Develop research directions from a subject area or academic interest.</p>
      <textarea class="input-box" id="researchTopic" rows="3" placeholder="Enter a research subject, e.g. Artificial Intelligence in University Education"></textarea>
      <button onclick="generateResearch()">Explore research ideas</button>
      <div id="researchResult"></div>
    </div>

    <div class="card tool-card">
      <div class="module-icon" style="background:#e8f7f1;color:#159c70">▥</div>
      <h3>Research Framework</h3>
      <p>Understand the essential components of an academic research project.</p>
      <button onclick="showResearchFramework()">View research framework</button>
      <div id="frameworkResult"></div>
    </div>
  </div>
</section>

<!-- LIBRARY -->
<section class="page" id="library">
  <div class="eyebrow">DIGITAL KNOWLEDGE CENTRE</div>
  <h1 class="page-heading">Smart University Library</h1>
  <p class="subtitle">A proposed intelligent gateway to academic resources, scholarly materials and digital knowledge.</p>

  <div class="card" style="margin-top:25px">
    <div class="section-heading">Discover academic resources</div>
    <p class="subtitle">Search for a subject, research area or academic resource.</p>
    <input class="input-box" id="librarySearch" placeholder="Search academic resources..." onkeydown="if(event.key==='Enter')searchLibrary()">
    <button class="primary-btn" style="margin-top:12px;background:var(--blue);color:white" onclick="searchLibrary()">Search library</button>
    <div id="libraryResult"></div>
  </div>

  <div class="section-row"><div class="section-heading">Knowledge categories</div></div>

  <div class="grid module-grid">
    <div class="card module-card" onclick="libraryCategory('Artificial Intelligence')">
      <div class="module-icon" style="background:#eaf1ff;color:#3979f6">✧</div>
      <h3>Artificial Intelligence</h3>
      <p>AI, machine learning and intelligent systems.</p>
    </div>
    <div class="card module-card" onclick="libraryCategory('Information Science')">
      <div class="module-icon" style="background:#e8f7f1;color:#159c70">▤</div>
      <h3>Information Science</h3>
      <p>Information management and knowledge systems.</p>
    </div>
    <div class="card module-card" onclick="libraryCategory('Research Methods')">
      <div class="module-icon" style="background:#fff3e6;color:#e58a35">⌕</div>
      <h3>Research Methods</h3>
      <p>Research design, methodology and analysis.</p>
    </div>
  </div>
</section>

<!-- INSIGHTS -->
<section class="page" id="insights">
  <div class="eyebrow">DATA-DRIVEN EDUCATION</div>
  <h1 class="page-heading">University Intelligence</h1>
  <p class="subtitle">Explore how artificial intelligence and data analytics can support institutional development.</p>

  <div class="grid tool-grid">
    <div class="card tool-card">
      <div class="module-icon" style="background:#eaf1ff;color:#3979f6">▥</div>
      <h3>Academic Analytics</h3>
      <p>Understand how universities can use academic data to identify learning patterns and support students.</p>
    </div>
    <div class="card tool-card">
      <div class="module-icon" style="background:#e8f7f1;color:#159c70">◎</div>
      <h3>Institutional Intelligence</h3>
      <p>Explore AI-assisted decision-making, institutional planning and resource management.</p>
    </div>
  </div>

  <div class="section-row"><div class="section-heading">Potential applications</div></div>

  <div class="card">
    <div class="activity-item">
      <div class="activity-icon">◈</div>
      <div><strong>Student learning analytics</strong><p>Identify academic support needs and learning trends.</p></div>
    </div>
    <div class="activity-item">
      <div class="activity-icon">▤</div>
      <div><strong>Resource optimization</strong><p>Improve the allocation of institutional resources.</p></div>
    </div>
    <div class="activity-item">
      <div class="activity-icon">✧</div>
      <div><strong>Research intelligence</strong><p>Identify research opportunities and emerging academic areas.</p></div>
    </div>
    <div class="activity-item">
      <div class="activity-icon">⬡</div>
      <div><strong>Institutional planning</strong><p>Support evidence-informed administrative decisions.</p></div>
    </div>
  </div>
</section>

<!-- INNOVATION -->
<section class="page" id="innovation">
  <div class="eyebrow">THE FUTURE OF TECHNOLOGY</div>
  <h1 class="page-heading">Innovation Hub</h1>
  <p class="subtitle">A space for exploring emerging technologies and their potential to transform universities and society.</p>

  <div class="grid module-grid" style="margin-top:25px">
    <div class="card module-card">
      <div class="module-icon" style="background:#eaf1ff;color:#3979f6">◈</div>
      <h3>Machine Learning</h3>
      <p>Systems that identify patterns and improve through data.</p>
    </div>
    <div class="card module-card">
      <div class="module-icon" style="background:#fff3e6;color:#e58a35">⚙</div>
      <h3>Robotics and Automation</h3>
      <p>Intelligent machines and automated processes.</p>
    </div>
    <div class="card module-card">
      <div class="module-icon" style="background:#e8f7f1;color:#159c70">✧</div>
      <h3>Generative AI</h3>
      <p>Systems capable of generating text, images and other content.</p>
    </div>
    <div class="card module-card">
      <div class="module-icon" style="background:#f2edff;color:#8457d8">▥</div>
      <h3>Data Science</h3>
      <p>Transforming data into useful knowledge and insights.</p>
    </div>
    <div class="card module-card">
      <div class="module-icon" style="background:#fff0f3;color:#df5a79">◎</div>
      <h3>Future Universities</h3>
      <p>Exploring emerging models of higher education.</p>
    </div>
    <div class="card module-card">
      <div class="module-icon" style="background:#e8f5fa;color:#3289a9">♧</div>
      <h3>Human-AI Collaboration</h3>
      <p>Developing meaningful collaboration between people and intelligent systems.</p>
    </div>
  </div>
</section>

<!-- RESPONSIBLE AI -->
<section class="page" id="responsible">
  <div class="eyebrow">ETHICS AND GOVERNANCE</div>
  <h1 class="page-heading">Responsible AI Centre</h1>
  <p class="subtitle">Promoting ethical, transparent and human-centred artificial intelligence in higher education.</p>

  <div class="card" style="margin-top:25px;background:#122344;color:white;border:0">
    <div class="eyebrow" style="color:#a9c8ff">OUR COMMITMENT</div>
    <h2 style="font-family:'Space Grotesk';font-size:24px;line-height:1.4">
      Technology should empower human intelligence, not replace human responsibility.
    </h2>
    <p style="color:#c4d3ec;font-size:12px;line-height:1.8;margin-top:12px">
      Our Uni AI promotes the responsible use of AI through transparency, academic integrity, human oversight and respect for intellectual development.
    </p>
  </div>

  <div class="grid tool-grid">
    <div class="card tool-card">
      <div class="module-icon" style="background:#eaf1ff;color:#3979f6">⬡</div>
      <h3>AI Ethics</h3>
      <p>Fairness, accountability, transparency and responsible technology development.</p>
    </div>
    <div class="card tool-card">
      <div class="module-icon" style="background:#e8f7f1;color:#159c70">✓</div>
      <h3>Academic Integrity</h3>
      <p>Responsible AI-assisted learning, originality and proper acknowledgement.</p>
    </div>
    <div class="card tool-card">
      <div class="module-icon" style="background:#fff3e6;color:#e58a35">♧</div>
      <h3>Human Oversight</h3>
      <p>Keeping people involved in important decisions and AI governance.</p>
    </div>
    <div class="card tool-card">
      <div class="module-icon" style="background:#f2edff;color:#8457d8">▣</div>
      <h3>Data Privacy</h3>
      <p>Respecting personal information and safeguarding institutional data.</p>
    </div>
  </div>
</section>

<!-- COMMUNITY -->
<section class="page" id="community">
  <div class="eyebrow">COLLABORATION AND KNOWLEDGE SHARING</div>
  <h1 class="page-heading">University Community</h1>
  <p class="subtitle">A proposed collaborative space connecting students, lecturers and university researchers.</p>

  <div class="grid tool-grid">
    <div class="card tool-card">
      <div class="module-icon" style="background:#eaf1ff;color:#3979f6">♧</div>
      <h3>Student Community</h3>
      <p>Collaborative learning, academic discussions and knowledge sharing.</p>
      <span class="tag">PLANNED FEATURE</span>
    </div>
    <div class="card tool-card">
      <div class="module-icon" style="background:#e8f7f1;color:#159c70">▤</div>
      <h3>Research Collaboration</h3>
      <p>Opportunities to connect researchers and explore shared interests.</p>
      <span class="tag">PLANNED FEATURE</span>
    </div>
  </div>
</section>

<footer class="footer">
  <span>© 2026 Our Uni AI. An intelligent university ecosystem.</span>
  <span>Intelligence · Innovation · Human Potential</span>
</footer>

</div>
</main>
</div>

<script>
// NAVIGATION

function navigate(page) {
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.nav-link').forEach(n=>n.classList.remove('active'));

  const target=document.getElementById(page);
  if(target) target.classList.add('active');

  const link=document.querySelector('[data-page="'+page+'"]');
  if(link) link.classList.add('active');

  const names={
    dashboard:'Dashboard',
    learning:'AI Learning',
    research:'AI Research',
    library:'Smart Library',
    insights:'University Insights',
    innovation:'Innovation Hub',
    responsible:'Responsible AI',
    community:'Community'
  };

  document.getElementById('breadcrumb').textContent=names[page]||'Dashboard';
  document.getElementById('sidebar').classList.remove('open');
  window.scrollTo({top:0,behavior:'smooth'});
}

document.querySelectorAll('.nav-link').forEach(link=>{
  link.addEventListener('click',()=>navigate(link.dataset.page));
});

function toggleSidebar() {
  document.getElementById('sidebar').classList.toggle('open');
}

// DEMONSTRATION NOTIFICATION

function showNotice(title,message) {
  alert(title+'\n\n'+message);
}

// LEARNING DEMONSTRATION

function setLearningPrompt(text) {
  navigate('learning');
  document.getElementById('learningInput').value=text;
  document.getElementById('learningInput').focus();
}

function sendLearning() {
  const input=document.getElementById('learningInput');
  const text=input.value.trim();
  if(!text)return;

  const messages=document.getElementById('learningMessages');

  const user=document.createElement('div');
  user.className='message user';
  user.textContent=text;
  messages.appendChild(user);

  input.value='';

  const reply=document.createElement('div');
  reply.className='message ai';
  reply.textContent=
    'Thank you for your question. Our Uni AI is currently running in frontend demonstration mode. Actual AI-powered answers will become available when we integrate a secure AI service in Phase 4. For now, this conversation demonstrates the intended learning interface.';
  messages.appendChild(reply);

  messages.scrollTop=messages.scrollHeight;
}

// RESEARCH DEMONSTRATION

function generateResearch() {
  const topic=document.getElementById('researchTopic').value.trim();
  const result=document.getElementById('researchResult');

  if(!topic) {
    result.innerHTML='<div class="result-box">Please enter a research topic first.</div>';
    return;
  }

  result.innerHTML=`
  <div class="result-box">
  <strong>Research exploration</strong>

  Subject: ${escapeHTML(topic)}

  Suggested research directions:

  1. Opportunities and applications.
  2. Challenges and limitations.
  3. Societal and institutional implications.
  4. Ethical and governance considerations.
  5. Future developments and research gaps.

  <br>This is a demonstration framework, not AI-generated research findings.
  </div>`;
}

function showResearchFramework() {
  document.getElementById('frameworkResult').innerHTML=`
  <div class="result-box">
  <strong>Academic research framework</strong>

  1. Research title
  2. Background of the study
  3. Statement of the problem
  4. Research objectives
  5. Research questions
  6. Literature review
  7. Research methodology
  8. Data analysis
  9. Findings and discussion
  10. Conclusions and recommendations
  </div>`;
}

// LIBRARY DEMONSTRATION

function searchLibrary() {
  const query=document.getElementById('librarySearch').value.trim();
  const result=document.getElementById('libraryResult');

  if(!query) {
    result.innerHTML='<div class="result-box">Enter a subject to begin your search.</div>';
    return;
  }

  result.innerHTML=`
  <div class="result-box">
  <strong>Library search preview</strong>

  Search term: ${escapeHTML(query)}

  The digital library search interface is ready.
  Academic database connections and resource indexing will be implemented in a later phase.
  </div>`;
}

function libraryCategory(category) {
  document.getElementById('librarySearch').value=category;
  searchLibrary();
}

// GLOBAL SEARCH

function searchPlatform() {
  const query=document.getElementById('globalSearch').value.toLowerCase().trim();

  if(!query)return;

  const pages=[
    ['learning',['learning','study','academic','assistant']],
    ['research',['research','topic','methodology']],
    ['library',['library','book','resource']],
    ['insights',['insights','analytics','data']],
    ['innovation',['innovation','robotics','technology']],
    ['responsible',['ethics','responsible','privacy']],
    ['community',['community','collaboration']]
  ];

  const match=pages.find(item=>
    item[1].some(keyword=>query.includes(keyword))
  );

  if(match) navigate(match[0]);
  else showNotice('Search','No matching module found. Try a different keyword.');
}

// SAFE TEXT DISPLAY

function escapeHTML(text) {
  return text.replace(/[&<>"']/g,char=>({
    '&':'&amp;',
    '<':'&lt;',
    '>':'&gt;',
    '"':'&quot;',
    "'":'&#039;'
  })[char]);
}
</script>

</body>
</html>

