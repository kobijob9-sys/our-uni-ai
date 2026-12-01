
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#101b35">
<title>Our Uni AI | University Intelligence Platform</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700;800&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">

<style>
:root{--navy:#101b35;--navy2:#182746;--blue:#526df5;--blue-light:#edf0ff;--purple:#8568e9;--ink:#202b40;--muted:#8791a5;--line:#e9edf4;--bg:#f6f8fc;--white:#fff;--green:#20a779;--shadow:0 12px 35px rgba(25,40,75,.07)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:'DM Sans',sans-serif}
button,input,textarea,select{font:inherit}button{cursor:pointer}
.app{display:flex;min-height:100vh}
.sidebar{width:255px;background:var(--navy);color:white;padding:25px 17px;position:fixed;inset:0 auto 0 0;display:flex;flex-direction:column;z-index:20;overflow-y:auto}
.brand{display:flex;align-items:center;gap:12px;padding:3px 9px 29px}
.brand-icon{width:43px;height:43px;border-radius:14px;background:linear-gradient(135deg,#647cff,#8b67e9);display:grid;place-items:center;font-size:21px;font-weight:800}
.brand-name{font-family:'Plus Jakarta Sans',sans-serif;font-size:17px;font-weight:800;letter-spacing:-.5px}
.brand-sub{font-size:9px;color:#aab6d1;letter-spacing:1.7px;margin-top:4px}
.nav-label{font-size:10px;color:#8593b1;font-weight:700;letter-spacing:1.4px;padding:13px 11px 9px}
.nav-btn{display:flex;align-items:center;gap:12px;width:100%;border:0;background:transparent;color:#b8c3d9;padding:12px 13px;border-radius:10px;text-align:left;font-size:13px;margin:2px 0;transition:.2s}
.nav-btn:hover,.nav-btn.active{background:#25385d;color:white}.nav-btn.active{box-shadow:inset 3px 0 #8292ff}
.nav-icon{width:20px;text-align:center;font-size:16px}
.sidebar-bottom{margin-top:auto;padding-top:25px}
.sidebar-note{background:#1b2b4b;border:1px solid #304365;padding:15px;border-radius:13px;font-size:11px;color:#bdc8dc;line-height:1.7}
.sidebar-note strong{display:block;color:white;margin-bottom:5px;font-size:12px}
.main{margin-left:255px;width:calc(100% - 255px);min-width:0}
.topbar{height:72px;background:white;border-bottom:1px solid var(--line);display:flex;align-items:center;justify-content:space-between;padding:0 35px;position:sticky;top:0;z-index:10}
.top-left{display:flex;align-items:center;gap:15px}.breadcrumb{font-size:13px;color:var(--muted)}.breadcrumb strong{color:var(--ink)}
.top-actions{display:flex;align-items:center;gap:15px}.status{font-size:11px;color:var(--green);background:#eaf8f2;padding:7px 11px;border-radius:20px;font-weight:700}
.avatar{width:36px;height:36px;background:#e8ebff;color:#526df5;border-radius:50%;display:grid;place-items:center;font-weight:800;font-size:12px}
.menu-toggle{display:none;border:0;background:white;font-size:21px}
.content{max-width:1450px;margin:auto;padding:32px 36px 60px}
.page{display:none;animation:fade .25s ease}.page.active{display:block}
@keyframes fade{from{opacity:.5;transform:translateY(5px)}to{opacity:1;transform:none}}
.eyebrow{font-size:11px;font-weight:800;color:var(--blue);letter-spacing:1.5px;text-transform:uppercase;margin-bottom:10px}
h1,h2,h3{font-family:'Plus Jakarta Sans',sans-serif}h1{font-size:29px;letter-spacing:-1px;margin:0 0 9px}h2{font-size:20px;letter-spacing:-.5px;margin:0 0 8px}h3{font-size:14px;margin:0 0 7px}
.subtitle{color:var(--muted);font-size:13px;line-height:1.7;margin:0}
.hero{background:linear-gradient(115deg,#172747,#283d70 68%,#4d5ec1);border-radius:19px;color:white;padding:31px 34px;position:relative;overflow:hidden;margin-bottom:25px}
.hero:after{content:"✦";position:absolute;right:7%;top:-42px;font-size:190px;color:rgba(255,255,255,.055)}
.hero h1{font-size:28px;max-width:650px;position:relative;z-index:1}.hero p{color:#c7d2e9;font-size:13px;max-width:610px;line-height:1.8;position:relative;z-index:1}
.hero-tag{display:inline-block;background:rgba(255,255,255,.12);border:1px solid rgba(255,255,255,.17);padding:7px 11px;border-radius:20px;font-size:10px;margin-bottom:15px}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:15px;margin-bottom:27px}
.stat,.panel,.module-card{background:white;border:1px solid var(--line);border-radius:15px;padding:19px;box-shadow:0 3px 12px rgba(20,40,80,.025)}
.stat-top{display:flex;justify-content:space-between;align-items:center;color:var(--muted);font-size:11px}.stat-icon{width:33px;height:33px;background:var(--blue-light);border-radius:10px;display:grid;place-items:center;font-size:16px}
.stat strong{display:block;font-size:25px;font-family:'Plus Jakarta Sans',sans-serif;margin-top:12px}.stat small{font-size:10px;color:var(--muted)}
.section-head{display:flex;justify-content:space-between;align-items:end;margin:26px 0 14px;gap:15px}.section-head p{font-size:12px;color:var(--muted);margin:0}
.grid-3{display:grid;grid-template-columns:repeat(3,1fr);gap:15px}
.module-card{cursor:pointer;transition:.2s}.module-card:hover{transform:translateY(-3px);box-shadow:var(--shadow);border-color:#d7dcff}
.module-icon{width:42px;height:42px;border-radius:13px;display:grid;place-items:center;font-size:20px;margin-bottom:15px}
.module-card p{font-size:11px;line-height:1.7;color:var(--muted);margin:0 0 15px}.module-link{font-size:11px;color:var(--blue);font-weight:800}
.two-col{display:grid;grid-template-columns:1.35fr .85fr;gap:17px}.panel{padding:22px}
.panel-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:17px}.panel-head span{font-size:11px;color:var(--muted)}
.activity{display:flex;gap:12px;padding:12px 0;border-bottom:1px solid var(--line)}.activity:last-child{border:0}
.activity-icon{width:34px;height:34px;border-radius:10px;background:#f0f2ff;display:grid;place-items:center}
.activity strong{font-size:12px;display:block}.activity small{font-size:10px;color:var(--muted)}
.quote{background:#f4f5ff;border-radius:12px;padding:17px;font-size:12px;line-height:1.8;color:#535f86}.quote strong{display:block;color:#526df5;font-size:10px;margin-top:10px}
.page-heading{margin-bottom:23px}.workspace{display:grid;grid-template-columns:minmax(0,1fr) 265px;gap:18px;align-items:start}
.chat-panel{background:white;border:1px solid var(--line);border-radius:17px;overflow:hidden;min-width:0}
.chat-heading{padding:18px 21px;border-bottom:1px solid var(--line);display:flex;align-items:center;justify-content:space-between}
.chat-heading-left{display:flex;align-items:center;gap:11px}.ai-orb{height:39px;width:39px;border-radius:13px;background:linear-gradient(135deg,#596fff,#9a6ce9);display:grid;place-items:center;color:white;font-size:19px}
.chat-heading h3{margin:0;font-size:13px}.chat-heading small{font-size:10px;color:var(--green)}
.demo-label{font-size:9px;background:#eaf8f2;color:#16845e;padding:6px 9px;border-radius:20px;font-weight:800}
.chat-messages{height:405px;overflow-y:auto;padding:22px;background:#fcfdff}
.message{display:flex;gap:10px;margin-bottom:18px;align-items:flex-start}.message.user{flex-direction:row-reverse}
.message-avatar{height:29px;width:29px;border-radius:10px;flex-shrink:0;background:#edf0ff;display:grid;place-items:center;font-size:13px}.message.user .message-avatar{background:#e5e9f4}
.message-body{max-width:83%;background:white;border:1px solid var(--line);border-radius:4px 13px 13px 13px;padding:12px 14px;font-size:12px;line-height:1.8;white-space:pre-wrap;overflow-wrap:anywhere}
.message.user .message-body{background:#526df5;color:white;border:0;border-radius:13px 4px 13px 13px}
.message-time{font-size:9px;color:#a0a8b8;margin-top:5px}
.chat-input-area{padding:15px 17px;border-top:1px solid var(--line)}
.chat-input-wrap{display:flex;align-items:end;border:1px solid #dfe4ef;border-radius:13px;padding:8px;gap:8px}
.chat-input-wrap textarea{flex:1;border:0;outline:0;resize:none;min-height:39px;max-height:110px;padding:9px;font-size:12px;color:var(--ink)}
.send-btn,.primary-btn{background:var(--blue);color:white;border:0;border-radius:10px;padding:11px 16px;font-size:11px;font-weight:800}
.send-btn{height:38px;width:40px;padding:0;font-size:17px}.send-btn:disabled,.primary-btn:disabled{opacity:.55;cursor:wait}
.input-hint{font-size:9px;color:#9aa3b3;margin:9px 3px 0}
.quick-prompts{display:flex;flex-wrap:wrap;gap:7px;margin-top:13px}
.prompt-chip{border:1px solid #e3e7f1;background:white;color:#66718a;padding:8px 10px;border-radius:20px;font-size:10px}
.prompt-chip:hover{border-color:var(--blue);color:var(--blue)}
.tool-card{background:white;border:1px solid var(--line);border-radius:15px;padding:17px;margin-bottom:13px}.tool-card h3{margin-bottom:12px}
.tool-option{width:100%;background:#fafbfe;border:1px solid #edf0f5;border-radius:9px;padding:11px;text-align:left;font-size:11px;color:#536078;margin:5px 0}
.tool-option:hover{border-color:#bfc8ff;background:#f5f6ff}.note{font-size:10px;line-height:1.7;color:var(--muted)}
.field{width:100%;padding:12px;border:1px solid #e1e6ef;border-radius:10px;outline:0;font-size:12px;margin:7px 0 13px;background:white}
.field:focus{border-color:var(--blue)}label{font-size:11px;font-weight:700;color:#5b657a}
.result{background:#f6f7ff;border:1px solid #e7eaff;border-radius:12px;padding:17px;margin-top:15px;font-size:12px;line-height:1.8;white-space:pre-wrap;overflow-wrap:anywhere}
.result h3{margin-bottom:8px}.library-results{display:grid;gap:10px;margin-top:15px}
.library-item{padding:14px;border:1px solid var(--line);border-radius:11px}.library-item strong{font-size:12px}.library-item p{font-size:11px;color:var(--muted);margin:6px 0}
.badge{font-size:9px;padding:5px 8px;border-radius:15px;background:#eef1ff;color:#5367dc}
.footer{text-align:center;font-size:10px;color:#9ba4b5;padding:25px 0}.empty{color:var(--muted);font-size:12px;text-align:center;padding:35px 15px}
@media(max-width:1050px){.stats{grid-template-columns:repeat(2,1fr)}.grid-3{grid-template-columns:repeat(2,1fr)}.workspace{grid-template-columns:1fr}.workspace-tools{display:grid;grid-template-columns:repeat(2,1fr);gap:12px}.tool-card{margin:0}}
@media(max-width:760px){.sidebar{transform:translateX(-100%);transition:.25s}.sidebar.open{transform:translateX(0)}.main{margin-left:0;width:100%}.menu-toggle{display:block}.topbar{padding:0 17px}.content{padding:23px 17px 45px}.top-actions .status{display:none}.hero{padding:24px}.hero h1{font-size:23px}.two-col{grid-template-columns:1fr}.workspace-tools{grid-template-columns:1fr}.chat-messages{height:390px}}
@media(max-width:470px){.stats{gap:9px}.stat{padding:13px}.stat strong{font-size:21px}.grid-3{grid-template-columns:1fr}.topbar{height:62px}.content{padding-top:20px}h1{font-size:24px}.demo-label{font-size:8px}.chat-heading{padding:14px}}
</style>
</head>

<body>
<div class="app">

<aside class="sidebar" id="sidebar">
<div class="brand"><div class="brand-icon">U</div><div><div class="brand-name">Our Uni AI</div><div class="brand-sub">UNIVERSITY INTELLIGENCE</div></div></div>

<div class="nav-label">WORKSPACE</div>
<button class="nav-btn active" data-page="dashboard"><span class="nav-icon">⌂</span>Dashboard</button>
<button class="nav-btn" data-page="learning"><span class="nav-icon">✧</span>AI Learning Assistant</button>
<button class="nav-btn" data-page="research"><span class="nav-icon">⌕</span>AI Research Workspace</button>
<button class="nav-btn" data-page="library"><span class="nav-icon">▤</span>Smart Digital Library</button>

<div class="nav-label">UNIVERSITY ECOSYSTEM</div>
<button class="nav-btn" data-page="insights"><span class="nav-icon">▥</span>University Insights</button>
<button class="nav-btn" data-page="innovation"><span class="nav-icon">✦</span>Innovation Hub</button>
<button class="nav-btn" data-page="responsible"><span class="nav-icon">◇</span>Responsible AI Centre</button>
<button class="nav-btn" data-page="community"><span class="nav-icon">◎</span>University Community</button>

<div class="sidebar-bottom">
<div class="sidebar-note"><strong>Human agency. Intelligent futures.</strong>AI should expand human potential, strengthen research and transform university learning.</div>
</div>
</aside>

<main class="main">
<header class="topbar">
<div class="top-left">
<button class="menu-toggle" id="menuToggle" aria-label="Toggle navigation">☰</button>
<div class="breadcrumb">Our Uni AI <span style="color:#c3cad6"> / </span><strong id="breadcrumb">Dashboard</strong></div>
</div>
<div class="top-actions"><span class="status">● Platform online</span><div class="avatar">U</div></div>
</header>

<div class="content">

<section class="page active" id="dashboard">
<div class="hero">
<span class="hero-tag">THE INTELLIGENT UNIVERSITY</span>
<h1>Welcome to a new era of university intelligence.</h1>
<p>Learn with intelligence. Research with purpose. Innovate without limits. Your connected academic workspace starts here.</p>
</div>

<div class="stats">
<div class="stat"><div class="stat-top">Academic modules <span class="stat-icon">▦</span></div><strong>07</strong><small>Connected platform areas</small></div>
<div class="stat"><div class="stat-top">Learning tools <span class="stat-icon">✧</span></div><strong>06</strong><small>Tools in the learning workspace</small></div>
<div class="stat"><div class="stat-top">Research support <span class="stat-icon">⌕</span></div><strong>04</strong><small>Research planning features</small></div>
<div class="stat"><div class="stat-top">AI status <span class="stat-icon">◈</span></div><strong style="font-size:19px">Configured</strong><small>Live AI connection</small></div>
</div>

<div class="section-head"><div><h2>Your university workspace</h2><p>Explore the intelligence tools available on the platform.</p></div></div>

<div class="grid-3">
<div class="module-card" data-go="learning"><div class="module-icon" style="background:#edf0ff">✧</div><h3>AI Learning Assistant</h3><p>Explore concepts, ask academic questions and organise your study sessions.</p><span class="module-link">Open learning workspace →</span></div>
<div class="module-card" data-go="research"><div class="module-icon" style="background:#f2edff">⌕</div><h3>AI Research Workspace</h3><p>Develop research topics, questions, objectives and project frameworks.</p><span class="module-link">Explore research tools →</span></div>
<div class="module-card" data-go="library"><div class="module-icon" style="background:#e8f8f3">▤</div><h3>Smart Digital Library</h3><p>Search an introductory collection of academic resource categories.</p><span class="module-link">Explore library →</span></div>
<div class="module-card" data-go="insights"><div class="module-icon" style="background:#fff2e6">▥</div><h3>University Insights</h3><p>A future workspace for academic information and institutional analytics.</p><span class="module-link">View insights →</span></div>
<div class="module-card" data-go="innovation"><div class="module-icon" style="background:#eaf5ff">✦</div><h3>Innovation Hub</h3><p>Explore ideas, prototypes and opportunities for university innovation.</p><span class="module-link">Explore innovation →</span></div>
<div class="module-card" data-go="responsible"><div class="module-icon" style="background:#fceefa">◇</div><h3>Responsible AI Centre</h3><p>Discover responsible AI principles, academic integrity and human oversight.</p><span class="module-link">Explore principles →</span></div>
</div>

<div class="section-head"><div><h2>Our guiding philosophy</h2><p>Technology should serve knowledge and human progress.</p></div></div>
<div class="quote">“The future of AI is not about human erasure, but the radical transformation of human agency.”<strong>OUR UNI AI · FOUNDATIONAL PRINCIPLE</strong></div>
</section>

<section class="page" id="learning">
<div class="page-heading"><div class="eyebrow">INTELLIGENT LEARNING</div><h1>AI Learning Assistant</h1><p class="subtitle">Your academic companion for understanding concepts, exploring ideas and strengthening your learning.</p></div>

<div class="workspace">
<div class="chat-panel">
<div class="chat-heading">
<div class="chat-heading-left"><div class="ai-orb">✧</div><div><h3>Uni AI Tutor</h3><small>● Connected to live AI</small></div></div>
<span class="demo-label">LIVE AI</span>
</div>

<div class="chat-messages" id="chatMessages">
<div class="message">
<div class="message-avatar">✧</div>
<div><div class="message-body">Hello! Welcome to your Our Uni AI Learning Assistant.

I am connected to an AI model and can help with academic explanations, study guidance, research concepts and learning support.

What subject or concept would you like to explore today?</div><div class="message-time">Uni AI Tutor · Ready</div></div>
</div>
</div>

<div class="chat-input-area">
<div class="chat-input-wrap">
<textarea id="chatInput" rows="1" placeholder="Ask an academic question..."></textarea>
<button class="send-btn" id="sendBtn" title="Send message" aria-label="Send message">➤</button>
</div>
<div class="input-hint">Press Enter to send · Shift + Enter for a new line</div>
<div class="quick-prompts">
<button class="prompt-chip" data-prompt="Explain artificial intelligence in simple terms, with university-level examples.">Explain a concept</button>
<button class="prompt-chip" data-prompt="Give me a structured study plan for this week.">Create study plan</button>
<button class="prompt-chip" data-prompt="Show me how to write effective academic notes.">Study notes</button>
<button class="prompt-chip" data-prompt="Explain the difference between qualitative and quantitative research.">Research methods</button>
</div>
</div>
</div>

<aside class="workspace-tools">
<div class="tool-card">
<h3>✦ Learning tools</h3>
<button class="tool-option" data-prompt="Explain a difficult university concept step by step, using examples.">Concept explainer →</button>
<button class="tool-option" data-prompt="Help me create concise academic revision notes with headings and key points.">Revision notes →</button>
<button class="tool-option" data-prompt="Create a realistic seven-day university study timetable.">Study planner →</button>
<button class="tool-option" data-prompt="Create ten practice questions with answers on a university topic.">Practice questions →</button>
</div>

<div class="tool-card"><h3>◈ Learning principles</h3><p class="note">Understand before memorising. Evaluate information critically. Use AI as a learning aid, not a substitute for your own academic judgement.</p></div>

<div class="tool-card"><h3>AI connection</h3><span class="badge">Cloudflare Worker</span><p class="note" style="margin-top:10px">Your messages are sent securely through the Cloudflare Worker. The OpenAI API key remains stored as a server-side secret and is not included in this website.</p></div>
</aside>
</div>
</section>

<section class="page" id="research">
<div class="page-heading">
<div class="eyebrow">RESEARCH & DISCOVERY</div>
<h1>AI Research Workspace</h1>
<p class="subtitle">Move from an initial idea to a structured academic research direction using your AI research assistant.</p>
</div>

<div class="panel">
<h2>AI Research Topic Explorer</h2>
<p class="subtitle">Enter a research topic and let Our Uni AI develop an academic research framework.</p>

<label for="researchTopic">Research subject or topic</label>
<input class="field" id="researchTopic" placeholder="e.g. Artificial intelligence in university education">

<button class="primary-btn" id="generateResearch">✧ Generate research framework</button>

<div id="researchResult" aria-live="polite"></div>
</div>

<div class="section-head"><div><h2>Your research development process</h2><p>Move systematically from a research idea to a credible study.</p></div></div>

<div class="grid-3">
<div class="module-card"><div class="module-icon" style="background:#edf0ff">01</div><h3>Problem identification</h3><p>Define the research problem, context and knowledge gap.</p></div>
<div class="module-card"><div class="module-icon" style="background:#f2edff">02</div><h3>Research questions</h3><p>Develop focused and researchable questions.</p></div>
<div class="module-card"><div class="module-icon" style="background:#e8f8f3">03</div><h3>Research objectives</h3><p>Translate research questions into clear objectives.</p></div>
</div>

<div class="tool-card" style="margin-top:17px">
<h3>Research integrity</h3>
<p class="note">AI-generated research frameworks are starting points, not completed academic research. Verify claims, consult scholarly literature, assess the proposed methodology and follow your institution's academic integrity and referencing requirements.</p>
</div>
</section>

<section class="page" id="library">
<div class="page-heading"><div class="eyebrow">KNOWLEDGE & RESOURCES</div><h1>Smart Digital Library</h1><p class="subtitle">A starting point for discovering academic resource categories and planning your research reading.</p></div>
<div class="panel"><h2>Explore the academic collection</h2><p class="subtitle">Search the sample categories below.</p><input class="field" id="librarySearch" placeholder="Search books, journals, subjects or resources..."><div id="libraryResults" class="library-results"></div><p class="note">This is a sample catalogue, not a live collection of books or journal articles. Real academic databases and library records will be integrated later.</p></div>
</section>

<section class="page" id="insights">
<div class="page-heading"><div class="eyebrow">INSTITUTIONAL INTELLIGENCE</div><h1>University Insights</h1><p class="subtitle">A future dashboard for understanding academic activity and institutional performance.</p></div>
<div class="grid-3">
<div class="module-card"><div class="module-icon" style="background:#edf0ff">▥</div><h3>Academic performance</h3><p>Explore aggregated learning outcomes and academic progress.</p><span class="badge">Planned module</span></div>
<div class="module-card"><div class="module-icon" style="background:#e8f8f3">◷</div><h3>Learning engagement</h3><p>Understand student participation and learning patterns.</p><span class="badge">Planned module</span></div>
<div class="module-card"><div class="module-icon" style="background:#fff2e6">⌁</div><h3>Research analytics</h3><p>Explore institutional research activity and innovation outputs.</p><span class="badge">Planned module</span></div>
</div>
<div class="result">University Insights will eventually use authorised institutional data, appropriate privacy controls and clearly defined analytics indicators. No real institutional data is currently connected.</div>
</section>

<section class="page" id="innovation">
<div class="page-heading"><div class="eyebrow">IDEAS INTO IMPACT</div><h1>Innovation Hub</h1><p class="subtitle">A collaborative space for university ideas, experimentation and technology-led solutions.</p></div>
<div class="grid-3">
<div class="module-card"><div class="module-icon" style="background:#edf0ff">✦</div><h3>Idea development</h3><p>Transform problems into clearly defined innovation opportunities.</p></div>
<div class="module-card"><div class="module-icon" style="background:#e8f8f3">⚙</div><h3>Prototype laboratory</h3><p>Plan and test early-stage technology solutions.</p></div>
<div class="module-card"><div class="module-icon" style="background:#fff2e6">◎</div><h3>Research collaboration</h3><p>Connect research ideas with interdisciplinary innovation.</p></div>
</div>
<div class="result">The Innovation Hub is currently a concept workspace. Project submissions, collaboration and prototype management will be developed in a later phase.</div>
</section>

<section class="page" id="responsible">
<div class="page-heading"><div class="eyebrow">ETHICS & HUMAN AGENCY</div><h1>Responsible AI Centre</h1><p class="subtitle">Building an academic environment where artificial intelligence is used thoughtfully, fairly and transparently.</p></div>
<div class="grid-3">
<div class="module-card"><div class="module-icon" style="background:#edf0ff">◇</div><h3>Academic integrity</h3><p>Use AI transparently and follow institutional academic policies.</p></div>
<div class="module-card"><div class="module-icon" style="background:#e8f8f3">⚖</div><h3>Fairness and inclusion</h3><p>Consider bias, accessibility and equitable outcomes.</p></div>
<div class="module-card"><div class="module-icon" style="background:#fff2e6">♙</div><h3>Human oversight</h3><p>Keep people responsible for consequential academic decisions.</p></div>
</div>
<div class="quote" style="margin-top:17px">AI should augment human capability, not eliminate human responsibility.<strong>RESPONSIBLE AI PRINCIPLE</strong></div>
</section>

<section class="page" id="community">
<div class="page-heading"><div class="eyebrow">CONNECTED UNIVERSITY</div><h1>University Community</h1><p class="subtitle">A future digital environment for knowledge exchange and academic collaboration.</p></div>
<div class="grid-3">
<div class="module-card"><div class="module-icon" style="background:#edf0ff">◎</div><h3>Student community</h3><p>Connect students around shared academic interests.</p></div>
<div class="module-card"><div class="module-icon" style="background:#e8f8f3">▤</div><h3>Academic collaboration</h3><p>Support discussion between lecturers, students and researchers.</p></div>
<div class="module-card"><div class="module-icon" style="background:#fff2e6">✉</div><h3>University announcements</h3><p>Share relevant academic and institutional information.</p></div>
</div>
<div class="result">Community accounts, messaging and discussion features will require authentication, moderation and database integration.</div>
</section>

<div class="footer">OUR UNI AI · LEARN · RESEARCH · INNOVATE · TRANSFORM</div>
</div>
</main>
</div>

<script>
"use strict";

const pageNames={
dashboard:"Dashboard",
learning:"AI Learning Assistant",
research:"AI Research Workspace",
library:"Smart Digital Library",
insights:"University Insights",
innovation:"Innovation Hub",
responsible:"Responsible AI Centre",
community:"University Community"
};

function showPage(name){
if(!pageNames[name])return;
document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));
document.getElementById(name).classList.add("active");
document.querySelectorAll(".nav-btn").forEach(b=>b.classList.toggle("active",b.dataset.page===name));
document.getElementById("breadcrumb").textContent=pageNames[name];
document.getElementById("sidebar").classList.remove("open");
window.scrollTo({top:0,behavior:"smooth"});
}

document.querySelectorAll(".nav-btn").forEach(b=>b.addEventListener("click",()=>showPage(b.dataset.page)));
document.querySelectorAll("[data-go]").forEach(b=>b.addEventListener("click",()=>showPage(b.dataset.go)));
document.getElementById("menuToggle").addEventListener("click",()=>document.getElementById("sidebar").classList.toggle("open"));

const WORKER_URL="https://our-uni-ai-worker.kobijob9.workers.dev/";

const chatMessages=document.getElementById("chatMessages");
const chatInput=document.getElementById("chatInput");
const sendBtn=document.getElementById("sendBtn");

function addMessage(text,type){
const wrap=document.createElement("div");
wrap.className="message "+(type==="user"?"user":"");
const avatar=document.createElement("div");
avatar.className="message-avatar";
avatar.textContent=type==="user"?"U":"✧";
const bodyWrap=document.createElement("div");
const body=document.createElement("div");
body.className="message-body";
body.textContent=text;
const time=document.createElement("div");
time.className="message-time";
time.textContent=type==="user"?"You · Just now":"Uni AI Tutor · Live AI";
bodyWrap.append(body,time);
wrap.append(avatar,bodyWrap);
chatMessages.appendChild(wrap);
chatMessages.scrollTop=chatMessages.scrollHeight;
return wrap;
}

async function callAI(message){
const response=await fetch(WORKER_URL,{
method:"POST",
headers:{"Content-Type":"application/json"},
body:JSON.stringify({message})
});

let data;
try{data=await response.json();}
catch(_){throw new Error("The AI service returned an unreadable response.");}

if(!response.ok){
throw new Error(data&&data.error?data.error:"The AI service returned HTTP "+response.status+".");
}

if(!data||typeof data.reply!=="string"||!data.reply.trim()){
throw new Error("The AI service returned an empty answer.");
}

return data.reply;
}

async function sendMessage(text){
const question=(typeof text==="string"?text:chatInput.value).trim();
if(!question||sendBtn.disabled)return;

addMessage(question,"user");
chatInput.value="";
const pending=addMessage("Thinking... Please wait.","assistant");
const pendingBody=pending.querySelector(".message-body");
const pendingTime=pending.querySelector(".message-time");

sendBtn.disabled=true;
sendBtn.textContent="…";

try{
const reply=await callAI(question);
pendingBody.textContent=reply;
pendingTime.textContent="Uni AI Tutor · Live AI";
}catch(error){
pendingBody.textContent="I couldn't connect to the AI service.\n\n"+error.message+"\n\nPlease check the Cloudflare Worker deployment and try again.";
pendingTime.textContent="Connection issue";
pendingBody.style.color="#b33b3b";
}finally{
sendBtn.disabled=false;
sendBtn.textContent="➤";
chatMessages.scrollTop=chatMessages.scrollHeight;
chatInput.focus();
}
}

sendBtn.addEventListener("click",()=>sendMessage());

chatInput.addEventListener("keydown",e=>{
if(e.key==="Enter"&&!e.shiftKey){
e.preventDefault();
sendMessage();
}
});

document.querySelectorAll("[data-prompt]").forEach(button=>{
button.addEventListener("click",()=>sendMessage(button.dataset.prompt));
});

// AI-POWERED ACADEMIC RESEARCH ASSISTANT

const researchButton=document.getElementById("generateResearch");
const researchTopic=document.getElementById("researchTopic");
const researchResult=document.getElementById("researchResult");

researchButton.addEventListener("click",async()=>{
const topic=researchTopic.value.trim();

if(!topic){
researchResult.textContent="Please enter a research topic first.";
researchTopic.focus();
return;
}

researchButton.disabled=true;
researchButton.textContent="Analysing research topic...";

researchResult.innerHTML="";

const loading=document.createElement("div");
loading.className="result";
loading.textContent="✧ Our Uni AI is developing your research framework. Please wait...";
researchResult.appendChild(loading);

const prompt=`
You are the Academic Research Assistant of Our Uni AI, a university intelligence platform.

Your task is to help university students develop rigorous, structured and academically appropriate research proposals.

Analyse the following research topic:

${topic}

Generate a detailed research development framework using the following sections:

1. PROPOSED RESEARCH TITLE
Develop a clear, specific and academically appropriate research title.

2. BACKGROUND TO THE STUDY
Explain the academic context, relevance and importance of the topic.

3. STATEMENT OF THE RESEARCH PROBLEM
Identify the problem, its implications and the knowledge gap requiring investigation.

4. MAIN RESEARCH QUESTION
Develop one focused central research question.

5. SPECIFIC RESEARCH QUESTIONS
Provide three relevant and researchable questions.

6. RESEARCH OBJECTIVES
Provide one general objective and three specific objectives.

7. SIGNIFICANCE OF THE STUDY
Explain its potential contribution to students, universities, researchers, policymakers and society where relevant.

8. PROPOSED RESEARCH METHODOLOGY
Recommend an appropriate research design, target population, sampling technique, data collection instruments and data analysis methods. Explain why they are appropriate.

9. LITERATURE REVIEW THEMES
Identify five important themes the student should investigate.

10. POSSIBLE RESEARCH LIMITATIONS
Identify realistic methodological, institutional or practical limitations.

11. SUGGESTED NEXT STEPS
Provide a practical sequence of actions for developing the research proposal.

ACADEMIC REQUIREMENTS:
- Use formal university-level academic language.
- Maintain logical alignment between the problem, questions, objectives and methodology.
- Be specific to the topic.
- Do not fabricate academic references, statistics or research findings.
- Clearly distinguish suggested research directions from established evidence.
- Avoid presenting hypothetical knowledge gaps as proven facts.
- Encourage verification through credible scholarly sources.
- Treat the output as a preliminary framework requiring further academic review.
`;

try{
const reply=await callAI(prompt);

researchResult.innerHTML="";

const resultBox=document.createElement("div");
resultBox.className="result";

const heading=document.createElement("h3");
heading.textContent="Your AI-generated research framework";

const output=document.createElement("div");
output.style.whiteSpace="pre-wrap";
output.textContent=reply;

resultBox.append(heading,output);
researchResult.appendChild(resultBox);

}catch(error){
researchResult.innerHTML="";

const errorBox=document.createElement("div");
errorBox.className="result";
errorBox.style.color="#b33b3b";
errorBox.textContent="Unable to generate the research framework.\n\n"+error.message+"\n\nPlease check your AI service connection and try again.";

researchResult.appendChild(errorBox);

}finally{
researchButton.disabled=false;
researchButton.textContent="✧ Generate research framework";
}
});

researchTopic.addEventListener("keydown",e=>{
if(e.key==="Enter"){
e.preventDefault();
researchButton.click();
}
});

// SMART DIGITAL LIBRARY

const resources=[
{title:"Artificial Intelligence",category:"Technology",description:"Foundational concepts, machine learning, applications and AI ethics."},
{title:"Information Science",category:"Information Studies",description:"Information organisation, retrieval, management and knowledge systems."},
{title:"Research Methodology",category:"Research",description:"Research design, sampling, data collection and analysis."},
{title:"Information Systems",category:"Technology",description:"Digital systems, databases, enterprise systems and organisational information."},
{title:"Digital Libraries",category:"Library Science",description:"Digital collections, metadata, information access and preservation."},
{title:"Social Informatics",category:"Information Studies",description:"The relationship between technology, people and society."},
{title:"Data Analytics",category:"Technology",description:"Data interpretation, statistical analysis and visualisation."},
{title:"Academic Writing",category:"Study Skills",description:"Academic structure, referencing, critical writing and scholarly communication."}
];

function renderLibrary(query=""){
const filtered=resources.filter(r=>(r.title+" "+r.category+" "+r.description).toLowerCase().includes(query.toLowerCase()));
const container=document.getElementById("libraryResults");
container.innerHTML="";

if(!filtered.length){
container.innerHTML='<div class="empty">No matching sample categories found.</div>';
return;
}

filtered.forEach(r=>{
const item=document.createElement("div");
item.className="library-item";
const title=document.createElement("strong");
title.textContent=r.title;
const badge=document.createElement("span");
badge.className="badge";
badge.textContent=r.category;
const desc=document.createElement("p");
desc.textContent=r.description;
item.append(title,document.createTextNode(" "),badge,desc);
container.appendChild(item);
});
}

document.getElementById("librarySearch").addEventListener("input",e=>renderLibrary(e.target.value));
renderLibrary();

</script>
</body>
</html>
