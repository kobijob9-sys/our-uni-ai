<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#101b35">
<meta name="description" content="Our Uni AI — an intelligent university workspace for learning, research and academic discovery.">
<title>Our Uni AI | University Intelligence Platform</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700;800&family=Plus+Jakarta+Sans:wght@500;600;700;800&display=swap" rel="stylesheet">
<style>
:root{--navy:#101b35;--navy2:#182746;--blue:#526df5;--blue-light:#edf0ff;--purple:#8568e9;--ink:#202b40;--muted:#8791a5;--line:#e9edf4;--bg:#f6f8fc;--white:#fff;--green:#20a779;--red:#bd4b4b;--shadow:0 12px 35px rgba(25,40,75,.07)}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:var(--bg);color:var(--ink);font-family:'DM Sans',sans-serif}button,input,textarea,select{font:inherit}button{cursor:pointer}button:disabled{opacity:.55;cursor:wait}.app{display:flex;min-height:100vh}.sidebar{width:255px;background:var(--navy);color:white;padding:25px 17px;position:fixed;inset:0 auto 0 0;display:flex;flex-direction:column;z-index:20;overflow-y:auto;transition:transform .25s}.brand{display:flex;align-items:center;gap:12px;padding:3px 9px 29px}.brand-icon{width:43px;height:43px;border-radius:14px;background:linear-gradient(135deg,#647cff,#8b67e9);display:grid;place-items:center;font-size:21px;font-weight:800}.brand-name{font-family:'Plus Jakarta Sans',sans-serif;font-size:17px;font-weight:800;letter-spacing:-.5px}.brand-sub{font-size:9px;color:#aab6d1;letter-spacing:1.7px;margin-top:4px}.nav-label{font-size:10px;color:#8593b1;font-weight:700;letter-spacing:1.4px;padding:13px 11px 9px}.nav-btn{display:flex;align-items:center;gap:12px;width:100%;border:0;background:transparent;color:#b8c3d9;padding:12px 13px;border-radius:10px;text-align:left;font-size:13px;margin:2px 0;transition:.2s}.nav-btn:hover,.nav-btn.active{background:#25385d;color:white}.nav-btn.active{box-shadow:inset 3px 0 #8292ff}.nav-icon{width:20px;text-align:center;font-size:16px}.sidebar-bottom{margin-top:auto;padding-top:25px}.sidebar-note{background:#1b2b4b;border:1px solid #304365;padding:15px;border-radius:13px;font-size:11px;color:#bdc8dc;line-height:1.7}.sidebar-note strong{display:block;color:white;margin-bottom:5px;font-size:12px}.main{margin-left:255px;width:calc(100% - 255px);min-width:0}.topbar{height:72px;background:white;border-bottom:1px solid var(--line);display:flex;align-items:center;justify-content:space-between;padding:0 35px;position:sticky;top:0;z-index:10}.top-left{display:flex;align-items:center;gap:15px}.breadcrumb{font-size:13px;color:var(--muted)}.breadcrumb strong{color:var(--ink)}.top-actions{display:flex;align-items:center;gap:15px}.status{font-size:11px;color:var(--green);background:#eaf8f2;padding:7px 11px;border-radius:20px;font-weight:700}.avatar{width:36px;height:36px;background:#e8ebff;color:#526df5;border-radius:50%;display:grid;place-items:center;font-weight:800;font-size:12px}.menu-toggle{display:none;border:0;background:white;font-size:21px}.content{max-width:1450px;margin:auto;padding:32px 36px 60px}.page{display:none;animation:fade .25s ease}.page.active{display:block}@keyframes fade{from{opacity:.5;transform:translateY(5px)}to{opacity:1;transform:none}}.eyebrow{font-size:11px;font-weight:800;color:var(--blue);letter-spacing:1.5px;text-transform:uppercase;margin-bottom:10px}h1,h2,h3{font-family:'Plus Jakarta Sans',sans-serif}h1{font-size:29px;letter-spacing:-1px;margin:0 0 9px}h2{font-size:20px;letter-spacing:-.5px;margin:0 0 8px}h3{font-size:14px;margin:0 0 7px}.subtitle{color:var(--muted);font-size:13px;line-height:1.7;margin:0}.hero{background:linear-gradient(115deg,#172747,#283d70 68%,#4d5ec1);border-radius:19px;color:white;padding:31px 34px;position:relative;overflow:hidden;margin-bottom:25px}.hero:after{content:'✦';position:absolute;right:7%;top:-42px;font-size:190px;color:rgba(255,255,255,.055)}.hero h1{font-size:28px;max-width:650px;position:relative;z-index:1}.hero p{color:#c7d2e9;font-size:13px;max-width:610px;line-height:1.8;position:relative;z-index:1}.hero-tag{display:inline-block;background:rgba(255,255,255,.12);border:1px solid rgba(255,255,255,.17);padding:7px 11px;border-radius:20px;font-size:10px;margin-bottom:15px}.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:15px;margin-bottom:27px}.stat,.panel,.module-card{background:white;border:1px solid var(--line);border-radius:15px;padding:19px;box-shadow:0 3px 12px rgba(20,40,80,.025)}.stat-top{display:flex;justify-content:space-between;align-items:center;color:var(--muted);font-size:11px}.stat-icon{width:33px;height:33px;background:var(--blue-light);border-radius:10px;display:grid;place-items:center;font-size:16px}.stat strong{display:block;font-size:25px;font-family:'Plus Jakarta Sans',sans-serif;margin-top:12px}.stat small{font-size:10px;color:var(--muted)}.section-head{display:flex;justify-content:space-between;align-items:end;margin:26px 0 14px;gap:15px}.section-head p{font-size:12px;color:var(--muted);margin:0}.grid-3{display:grid;grid-template-columns:repeat(3,1fr);gap:15px}.module-card{cursor:pointer;transition:.2s}.module-card:hover{transform:translateY(-3px);box-shadow:var(--shadow);border-color:#d7dcff}.module-icon{width:42px;height:42px;border-radius:13px;display:grid;place-items:center;font-size:20px;margin-bottom:15px}.module-card p{font-size:11px;line-height:1.7;color:var(--muted);margin:0 0 15px}.module-link{font-size:11px;color:var(--blue);font-weight:800}.two-col{display:grid;grid-template-columns:1.35fr .85fr;gap:17px}.panel{padding:22px}.panel-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:17px}.panel-head span{font-size:11px;color:var(--muted)}.activity{display:flex;gap:12px;padding:12px 0;border-bottom:1px solid var(--line)}.activity:last-child{border:0}.activity-icon{width:34px;height:34px;border-radius:10px;background:#f0f2ff;display:grid;place-items:center}.activity strong{font-size:12px;display:block}.activity small{font-size:10px;color:var(--muted)}.quote{background:#f4f5ff;border-radius:12px;padding:17px;font-size:12px;line-height:1.8;color:#535f86}.quote strong{display:block;color:#526df5;font-size:10px;margin-top:10px}.page-heading{margin-bottom:23px}.workspace{display:grid;grid-template-columns:minmax(0,1fr) 265px;gap:18px;align-items:start}.chat-panel{background:white;border:1px solid var(--line);border-radius:17px;overflow:hidden;min-width:0}.chat-heading{padding:18px 21px;border-bottom:1px solid var(--line);display:flex;align-items:center;justify-content:space-between}.chat-heading-left{display:flex;align-items:center;gap:11px}.ai-orb{height:39px;width:39px;border-radius:13px;background:linear-gradient(135deg,#596fff,#9a6ce9);display:grid;place-items:center;color:white;font-size:19px}.chat-heading h3{margin:0;font-size:13px}.chat-heading small{font-size:10px;color:var(--green)}.demo-label{font-size:9px;background:#eaf8f2;color:#16845e;padding:6px 9px;border-radius:20px;font-weight:800}.chat-messages{height:405px;overflow-y:auto;padding:22px;background:#fcfdff}.message{display:flex;gap:10px;margin-bottom:18px;align-items:flex-start}.message.user{flex-direction:row-reverse}.message-avatar{height:29px;width:29px;border-radius:10px;flex-shrink:0;background:#edf0ff;display:grid;place-items:center;font-size:13px}.message.user .message-avatar{background:#e5e9f4}.message-body{max-width:83%;background:white;border:1px solid var(--line);border-radius:4px 13px 13px 13px;padding:12px 14px;font-size:12px;line-height:1.8;white-space:pre-wrap;overflow-wrap:anywhere}.message.user .message-body{background:#526df5;color:white;border:0;border-radius:13px 4px 13px 13px}.message-time{font-size:9px;color:#a0a8b8;margin-top:5px}.chat-input-area{padding:15px 17px;border-top:1px solid var(--line)}.chat-input-wrap{display:flex;align-items:end;border:1px solid #dfe4ef;border-radius:13px;padding:8px;gap:8px}.chat-input-wrap textarea{flex:1;border:0;outline:0;resize:vertical;min-height:39px;max-height:110px;padding:9px;font-size:12px;color:var(--ink)}.send-btn,.primary-btn{background:var(--blue);color:white;border:0;border-radius:10px;padding:11px 16px;font-size:11px;font-weight:800}.send-btn{height:38px;width:40px;padding:0;font-size:17px}.input-hint{font-size:9px;color:#9aa3b3;margin:9px 3px 0}.quick-prompts{display:flex;flex-wrap:wrap;gap:7px;margin-top:13px}.prompt-chip{border:1px solid #e3e7f1;background:white;color:#66718a;padding:8px 10px;border-radius:20px;font-size:10px}.prompt-chip:hover{border-color:var(--blue);color:var(--blue)}.tool-card{background:white;border:1px solid var(--line);border-radius:15px;padding:17px;margin-bottom:13px}.tool-card h3{margin-bottom:12px}.tool-option{width:100%;background:#fafbfe;border:1px solid #edf0f5;border-radius:9px;padding:11px;text-align:left;font-size:11px;color:#536078;margin:5px 0}.tool-option:hover{border-color:#bfc8ff;background:#f5f6ff}.note{font-size:10px;line-height:1.7;color:var(--muted)}.field{width:100%;padding:12px;border:1px solid #e1e6ef;border-radius:10px;outline:0;font-size:12px;margin:7px 0 13px;background:white}.field:focus{border-color:var(--blue)}label{font-size:11px;font-weight:700;color:#5b657a}.result{background:#f6f7ff;border:1px solid #e7eaff;border-radius:12px;padding:17px;margin-top:15px;font-size:12px;line-height:1.8;white-space:pre-wrap;overflow-wrap:anywhere}.result h3{margin-bottom:8px}.library-results{display:grid;gap:12px;margin-top:18px}.library-item{padding:16px;border:1px solid var(--line);border-radius:12px;background:#fff}.library-item strong{font-size:13px;line-height:1.5}.library-item p{font-size:11px;color:var(--muted);margin:7px 0;line-height:1.6}.library-meta{display:flex;flex-wrap:wrap;gap:7px;margin:9px 0}.badge{font-size:9px;padding:5px 8px;border-radius:15px;background:#eef1ff;color:#5367dc;display:inline-block}.library-link{display:inline-block;color:var(--blue);font-size:11px;font-weight:800;text-decoration:none;margin-top:5px}.library-link:hover{text-decoration:underline}.library-controls{display:grid;grid-template-columns:minmax(0,1fr) 150px 150px auto;gap:9px;align-items:end;margin-top:17px}.library-controls .field{margin:0}.library-controls button{height:39px}.library-section-title{margin:25px 0 8px}.library-status{font-size:11px;color:var(--muted);margin-top:12px;line-height:1.7}.library-provider{font-size:10px;color:#66718a;background:#f3f5fa;padding:7px 9px;border-radius:8px;display:inline-block;margin:3px 3px 3px 0}.summarizer{margin-top:25px;border-top:1px solid var(--line);padding-top:23px}.summarizer textarea{min-height:160px;resize:vertical;line-height:1.7}.summarizer-actions{display:flex;align-items:center;gap:12px;flex-wrap:wrap}.secondary-btn{background:white;color:#536078;border:1px solid #dfe4ef;border-radius:10px;padding:11px 15px;font-size:11px;font-weight:700}.secondary-btn:hover{border-color:var(--blue);color:var(--blue)}.footer{text-align:center;font-size:10px;color:#9ba4b5;padding:25px 0}.empty{color:var(--muted);font-size:12px;text-align:center;padding:35px 15px}.info-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:15px}.info-card{background:white;border:1px solid var(--line);border-radius:15px;padding:20px}.info-card p{font-size:11px;color:var(--muted);line-height:1.7}.error-text{color:var(--red)}
@media(max-width:1050px){.stats{grid-template-columns:repeat(2,1fr)}.grid-3{grid-template-columns:repeat(2,1fr)}.workspace{grid-template-columns:1fr}.workspace-tools{display:grid;grid-template-columns:repeat(2,1fr);gap:12px}.tool-card{margin:0}.library-controls{grid-template-columns:1fr 1fr}}
@media(max-width:760px){.sidebar{transform:translateX(-100%)}.sidebar.open{transform:translateX(0)}.main{margin-left:0;width:100%}.menu-toggle{display:block}.topbar{padding:0 17px}.content{padding:23px 17px 45px}.hero{padding:24px}.hero h1{font-size:23px}.two-col{grid-template-columns:1fr}.workspace-tools{grid-template-columns:1fr}.chat-messages{height:390px}}
@media(max-width:470px){.stats{gap:9px}.stat{padding:13px}.stat strong{font-size:21px}.grid-3,.info-grid{grid-template-columns:1fr}.topbar{height:62px}.content{padding-top:20px}h1{font-size:24px}.demo-label{font-size:8px}.chat-heading{padding:14px}.library-controls{grid-template-columns:1fr}}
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
  <div class="sidebar-bottom"><div class="sidebar-note"><strong>Human agency. Intelligent futures.</strong>AI should expand human potential, strengthen research and transform university learning.</div></div>
</aside>
<main class="main">
<header class="topbar"><div class="top-left"><button class="menu-toggle" id="menuToggle" aria-label="Open navigation">☰</button><div class="breadcrumb">Our Uni AI / <strong id="breadcrumb">Dashboard</strong></div></div><div class="top-actions"><span class="status">● Platform online</span><div class="avatar">U</div></div></header>
<div class="content">
<section class="page active" id="dashboard">
  <div class="hero"><span class="hero-tag">THE INTELLIGENT UNIVERSITY</span><h1>Welcome to a new era of university intelligence.</h1><p>Learn with intelligence. Research with purpose. Innovate without limits. Your connected academic workspace starts here.</p></div>
  <div class="stats"><div class="stat"><div class="stat-top">Academic modules <span class="stat-icon">▦</span></div><strong>07</strong><small>Connected platform areas</small></div><div class="stat"><div class="stat-top">Learning tools <span class="stat-icon">✧</span></div><strong>06</strong><small>Tools in the learning workspace</small></div><div class="stat"><div class="stat-top">Research support <span class="stat-icon">⌕</span></div><strong>04</strong><small>Research planning features</small></div><div class="stat"><div class="stat-top">AI status <span class="stat-icon">◈</span></div><strong>Live</strong><small>Gemini connection configured</small></div></div>
  <div class="section-head"><div><h2>Your university workspace</h2><p>Explore the intelligence tools available on the platform.</p></div></div>
  <div class="grid-3">
    <div class="module-card" data-go="learning"><div class="module-icon" style="background:#edf0ff">✧</div><h3>AI Learning Assistant</h3><p>Explore concepts, ask academic questions and organise your study sessions.</p><span class="module-link">Open learning workspace →</span></div>
    <div class="module-card" data-go="research"><div class="module-icon" style="background:#f1edff">⌕</div><h3>AI Research Workspace</h3><p>Develop research topics, questions, objectives and project frameworks.</p><span class="module-link">Explore research tools →</span></div>
    <div class="module-card" data-go="library"><div class="module-icon" style="background:#eaf8f2">▤</div><h3>Smart Digital Library</h3><p>Discover academic books, journal articles and research publications.</p><span class="module-link">Explore library →</span></div>
    <div class="module-card" data-go="insights"><div class="module-icon" style="background:#fff5e8">▥</div><h3>University Insights</h3><p>A future workspace for academic information and institutional analytics.</p><span class="module-link">View insights →</span></div>
    <div class="module-card" data-go="innovation"><div class="module-icon" style="background:#fceefa">✦</div><h3>Innovation Hub</h3><p>Explore ideas, prototypes and opportunities for university innovation.</p><span class="module-link">Explore innovation →</span></div>
    <div class="module-card" data-go="responsible"><div class="module-icon" style="background:#eaf6fb">◇</div><h3>Responsible AI Centre</h3><p>Discover responsible AI principles, academic integrity and human oversight.</p><span class="module-link">Explore principles →</span></div>
  </div>
  <div class="section-head"><div><h2>Our guiding philosophy</h2><p>Technology should serve knowledge and human progress.</p></div></div>
  <div class="quote">“The future of AI is not about human erasure, but the radical transformation of human agency.”<strong>OUR UNI AI · FOUNDATIONAL PRINCIPLE</strong></div>
</section>
<section class="page" id="learning">
  <div class="page-heading"><div class="eyebrow">INTELLIGENT LEARNING</div><h1>AI Learning Assistant</h1><p class="subtitle">Your academic companion for understanding concepts, exploring ideas and strengthening your learning.</p></div>
  <div class="workspace"><div class="chat-panel"><div class="chat-heading"><div class="chat-heading-left"><div class="ai-orb">✧</div><div><h3>Uni AI Tutor</h3><small>● Connected to Google Gemini</small></div></div><span class="demo-label">LIVE AI</span></div>
    <div class="chat-messages" id="chatMessages"><div class="message"><div class="message-avatar">✧</div><div><div class="message-body">Hello! Welcome to your Our Uni AI Learning Assistant.

I can help with academic explanations, study guidance, research concepts and learning support.

What subject or concept would you like to explore today?</div><div class="message-time">Uni AI Tutor · Ready</div></div></div></div>
    <div class="chat-input-area"><div class="chat-input-wrap"><textarea id="chatInput" rows="1" placeholder="Ask an academic question..." aria-label="Ask an academic question"></textarea><button class="send-btn" id="sendBtn" aria-label="Send message">➤</button></div><div class="input-hint">Press Enter to send · Shift + Enter for a new line</div><div class="quick-prompts"><button class="prompt-chip" data-prompt="Explain a concept using examples and simple academic language.">Explain a concept</button><button class="prompt-chip" data-prompt="Create a realistic weekly study plan for a university student.">Create study plan</button><button class="prompt-chip" data-prompt="Prepare concise revision notes on a topic I provide.">Study notes</button><button class="prompt-chip" data-prompt="Explain the major research methods used in university research.">Research methods</button></div></div>
  </div><aside class="workspace-tools"><div class="tool-card"><h3>✦ Learning tools</h3><button class="tool-option" data-prompt="Explain a difficult academic concept step by step.">Concept explainer →</button><button class="tool-option" data-prompt="Help me create structured revision notes for my next examination.">Revision notes →</button><button class="tool-option" data-prompt="Create a practical study planner for the next seven days.">Study planner →</button><button class="tool-option" data-prompt="Generate practice questions and provide model answers for a university topic.">Practice questions →</button></div><div class="tool-card"><h3>◈ Learning principles</h3><p class="note">Understand before memorising. Evaluate information critically. Use AI as a learning aid, not a substitute for your own academic judgement.</p></div><div class="tool-card"><h3>AI connection</h3><p class="note"><strong>Google Gemini</strong><br>Your messages are sent through the Cloudflare Worker. Your Gemini API key remains stored as a server-side secret and is not included in this website.</p></div></aside></div>
</section>
<section class="page" id="research">
  <div class="page-heading"><div class="eyebrow">RESEARCH & DISCOVERY</div><h1>AI Research Workspace</h1><p class="subtitle">Move from an initial idea to a structured academic research direction using your AI research assistant.</p></div>
  <div class="panel"><div class="panel-head"><h2>AI Research Topic Explorer</h2><span>✧ Gemini-powered</span></div><label for="researchTopic">Research subject or topic</label><input class="field" id="researchTopic" placeholder="e.g. Artificial intelligence in university education"><button class="primary-btn" id="generateResearch">✧ Generate research framework</button><div id="researchResult" aria-live="polite"></div></div>
  <div class="section-head"><div><h2>Your research development process</h2><p>Move systematically from a research idea to a credible study.</p></div></div>
  <div class="info-grid"><div class="info-card"><div class="eyebrow">01</div><h3>Problem identification</h3><p>Define the research problem, context and knowledge gap.</p></div><div class="info-card"><div class="eyebrow">02</div><h3>Research questions</h3><p>Develop focused and researchable questions.</p></div><div class="info-card"><div class="eyebrow">03</div><h3>Research objectives</h3><p>Translate research questions into clear objectives.</p></div></div>
  <div class="tool-card" style="margin-top:17px"><h3>Research integrity</h3><p class="note">AI-generated research frameworks are starting points, not completed academic research. Verify claims, consult scholarly literature, assess the proposed methodology and follow your institution's academic integrity and referencing requirements.</p></div>
</section>
<section class="page" id="library">
  <div class="page-heading"><div class="eyebrow">KNOWLEDGE & RESOURCES</div><h1>Smart Digital Library</h1><p class="subtitle">Discover academic publications, scholarly articles and books through connected research databases.</p></div>
  <div class="panel"><div class="panel-head"><h2>Academic resource discovery</h2><span>LIVE SEARCH</span></div><p class="note">Searches OpenAlex, Crossref and Open Library. Results depend on the records available from each provider.</p>
    <div class="library-controls"><div><label for="librarySearch">Search academic resources</label><input class="field" id="librarySearch" placeholder="Enter a topic, title or keyword"></div><div><label for="libraryFromYear">From year</label><input class="field" id="libraryFromYear" inputmode="numeric" maxlength="4" placeholder="e.g. 2020"></div><div><label for="libraryToYear">To year</label><input class="field" id="libraryToYear" inputmode="numeric" maxlength="4" placeholder="e.g. 2026"></div><button class="primary-btn" id="librarySearchBtn">Search</button></div>
    <div class="library-status" id="libraryStatus" role="status" aria-live="polite">Enter a topic above to discover academic resources.</div><div id="libraryProviders" aria-live="polite"></div><div class="library-results" id="libraryResults"></div>
  </div>
  <div class="panel summarizer"><div class="eyebrow">GEMINI ACADEMIC TOOL</div><h2>AI Academic Summariser</h2><p class="subtitle">Paste an article abstract, academic passage or reading material to generate structured study notes.</p>
    <label for="summaryTitle">Publication or material title</label><input class="field" id="summaryTitle" placeholder="Enter the title (optional)">
    <label for="summaryText">Academic text or abstract</label><textarea class="field" id="summaryText" rows="8" placeholder="Paste an abstract, article extract or academic reading here..."></textarea>
    <div class="summarizer-actions"><button class="primary-btn" id="summarizeBtn">✧ Summarise with Gemini</button><button class="secondary-btn" id="clearSummaryBtn">Clear text</button></div><div class="library-status" id="summaryStatus" role="status" aria-live="polite"></div><div id="summaryResult"></div>
    <p class="note">The summariser processes only the text you provide. It does not automatically download or read the full publication from an external database. Avoid pasting confidential or sensitive material.</p>
  </div>
</section>
<section class="page" id="insights"><div class="page-heading"><div class="eyebrow">INSTITUTIONAL INTELLIGENCE</div><h1>University Insights</h1><p class="subtitle">A future dashboard for understanding academic activity and institutional performance.</p></div><div class="info-grid"><div class="info-card"><div class="module-icon">▥</div><h3>Academic performance</h3><p>Explore aggregated learning outcomes and academic progress.</p><span class="badge">Planned module</span></div><div class="info-card"><div class="module-icon">◷</div><h3>Learning engagement</h3><p>Understand student participation and learning patterns.</p><span class="badge">Planned module</span></div><div class="info-card"><div class="module-icon">⌁</div><h3>Research analytics</h3><p>Explore institutional research activity and innovation outputs.</p><span class="badge">Planned module</span></div></div><p class="note" style="margin-top:17px">University Insights will eventually use authorised institutional data, appropriate privacy controls and clearly defined analytics indicators. No real institutional data is currently connected.</p></section>
<section class="page" id="innovation"><div class="page-heading"><div class="eyebrow">IDEAS INTO IMPACT</div><h1>Innovation Hub</h1><p class="subtitle">A collaborative space for university ideas, experimentation and technology-led solutions.</p></div><div class="info-grid"><div class="info-card"><div class="module-icon">✦</div><h3>Idea development</h3><p>Transform problems into clearly defined innovation opportunities.</p></div><div class="info-card"><div class="module-icon">⚙</div><h3>Prototype laboratory</h3><p>Plan and test early-stage technology solutions.</p></div><div class="info-card"><div class="module-icon">◎</div><h3>Research collaboration</h3><p>Connect research ideas with interdisciplinary innovation.</p></div></div><p class="note" style="margin-top:17px">The Innovation Hub is currently a concept workspace. Project submissions, collaboration and prototype management will be developed in a later phase.</p></section>
<section class="page" id="responsible"><div class="page-heading"><div class="eyebrow">ETHICS & HUMAN AGENCY</div><h1>Responsible AI Centre</h1><p class="subtitle">Building an academic environment where artificial intelligence is used thoughtfully, fairly and transparently.</p></div><div class="info-grid"><div class="info-card"><div class="module-icon">◇</div><h3>Academic integrity</h3><p>Use AI transparently and follow institutional academic policies.</p></div><div class="info-card"><div class="module-icon">⚖</div><h3>Fairness and inclusion</h3><p>Consider bias, accessibility and equitable outcomes.</p></div><div class="info-card"><div class="module-icon">♙</div><h3>Human oversight</h3><p>Keep people responsible for consequential academic decisions.</p></div></div><div class="quote" style="margin-top:17px">AI should augment human capability, not eliminate human responsibility.<strong>RESPONSIBLE AI PRINCIPLE</strong></div></section>
<section class="page" id="community"><div class="page-heading"><div class="eyebrow">CONNECTED UNIVERSITY</div><h1>University Community</h1><p class="subtitle">A future digital environment for knowledge exchange and academic collaboration.</p></div><div class="info-grid"><div class="info-card"><div class="module-icon">◎</div><h3>Student community</h3><p>Connect students around shared academic interests.</p></div><div class="info-card"><div class="module-icon">▤</div><h3>Academic collaboration</h3><p>Support discussion between lecturers, students and researchers.</p></div><div class="info-card"><div class="module-icon">✉</div><h3>University announcements</h3><p>Share relevant academic and institutional information.</p></div></div><p class="note" style="margin-top:17px">Community accounts, messaging and discussion features will require authentication, moderation and database integration.</p></section>
<footer class="footer">OUR UNI AI · LEARN · RESEARCH · INNOVATE · TRANSFORM</footer>
</div></main></div>
<script>
"use strict";

// =============================================
// CONFIGURATION — Gemini key remains in Worker
// =============================================
const WORKER_URL = "https://our-uni-ai-worker.kobijob9.workers.dev/";

// =============================================
// NAVIGATION
// =============================================
const pageNames = {
  dashboard:"Dashboard", learning:"AI Learning Assistant", research:"AI Research Workspace",
  library:"Smart Digital Library", insights:"University Insights", innovation:"Innovation Hub",
  responsible:"Responsible AI Centre", community:"University Community"
};
function showPage(name) {
  if (!pageNames[name]) return;
  document.querySelectorAll(".page").forEach(page => page.classList.remove("active"));
  const target = document.getElementById(name);
  if (target) target.classList.add("active");
  document.querySelectorAll(".nav-btn").forEach(button => button.classList.toggle("active", button.dataset.page === name));
  document.getElementById("breadcrumb").textContent = pageNames[name];
  document.getElementById("sidebar").classList.remove("open");
  window.scrollTo({top:0, behavior:"smooth"});
}
document.querySelectorAll(".nav-btn").forEach(button => button.addEventListener("click", () => showPage(button.dataset.page)));
document.querySelectorAll("[data-go]").forEach(button => button.addEventListener("click", () => showPage(button.dataset.go)));
document.getElementById("menuToggle").addEventListener("click", () => document.getElementById("sidebar").classList.toggle("open"));

// =============================================
// SHARED GEMINI WORKER REQUEST
// =============================================
async function callAI(message) {
  const response = await fetch(WORKER_URL, {
    method:"POST",
    headers:{"Content-Type":"application/json"},
    body:JSON.stringify({message})
  });
  let data;
  try { data = await response.json(); }
  catch (_) { throw new Error("The AI service returned an unreadable response."); }
  if (!response.ok) throw new Error(data && data.error ? data.error : "The AI service returned HTTP " + response.status + ".");
  if (!data || typeof data.reply !== "string" || !data.reply.trim()) throw new Error("The AI service returned an empty answer.");
  return data.reply;
}

// =============================================
// AI LEARNING ASSISTANT
// =============================================
const chatMessages = document.getElementById("chatMessages");
const chatInput = document.getElementById("chatInput");
const sendBtn = document.getElementById("sendBtn");
function addMessage(text, type) {
  const wrap = document.createElement("div"); wrap.className = "message " + (type === "user" ? "user" : "");
  const avatar = document.createElement("div"); avatar.className = "message-avatar"; avatar.textContent = type === "user" ? "U" : "✧";
  const bodyWrap = document.createElement("div"); const body = document.createElement("div"); body.className = "message-body"; body.textContent = text;
  const time = document.createElement("div"); time.className = "message-time"; time.textContent = type === "user" ? "You · Just now" : "Uni AI Tutor · Live AI";
  bodyWrap.append(body,time); wrap.append(avatar,bodyWrap); chatMessages.appendChild(wrap); chatMessages.scrollTop = chatMessages.scrollHeight; return wrap;
}
async function sendMessage(text) {
  const question = (typeof text === "string" ? text : chatInput.value).trim();
  if (!question || sendBtn.disabled) return;
  addMessage(question,"user"); chatInput.value = "";
  const pending = addMessage("Thinking... Please wait.","assistant");
  const pendingBody = pending.querySelector(".message-body"); const pendingTime = pending.querySelector(".message-time");
  sendBtn.disabled = true; sendBtn.textContent = "…";
  try { pendingBody.textContent = await callAI(question); pendingTime.textContent = "Uni AI Tutor · Live AI"; }
  catch (error) { pendingBody.textContent = "I couldn't connect to the AI service.\n\n" + error.message + "\n\nPlease check the Cloudflare Worker deployment and try again."; pendingTime.textContent = "Connection issue"; pendingBody.classList.add("error-text"); }
  finally { sendBtn.disabled = false; sendBtn.textContent = "➤"; chatMessages.scrollTop = chatMessages.scrollHeight; chatInput.focus(); }
}
sendBtn.addEventListener("click", () => sendMessage());
chatInput.addEventListener("keydown", event => { if (event.key === "Enter" && !event.shiftKey) { event.preventDefault(); sendMessage(); } });
document.querySelectorAll("[data-prompt]").forEach(button => button.addEventListener("click", () => sendMessage(button.dataset.prompt)));

// =============================================
// AI RESEARCH WORKSPACE
// =============================================
const researchButton = document.getElementById("generateResearch");
const researchTopic = document.getElementById("researchTopic");
const researchResult = document.getElementById("researchResult");
researchButton.addEventListener("click", async () => {
  const topic = researchTopic.value.trim();
  if (!topic) { researchResult.textContent = "Please enter a research topic first."; researchTopic.focus(); return; }
  researchButton.disabled = true; researchButton.textContent = "Analysing research topic..."; researchResult.replaceChildren();
  const loading = document.createElement("div"); loading.className = "result"; loading.textContent = "✧ Our Uni AI is developing your research framework. Please wait..."; researchResult.appendChild(loading);
  const prompt = `You are the Academic Research Assistant of Our Uni AI, a university intelligence platform. Develop a detailed academic research framework for this topic: ${topic}\n\nUse these sections: 1. Proposed research title. 2. Background to the study. 3. Statement of the research problem. 4. Provisional research gap. 5. Main research question. 6. Three specific research questions. 7. General and specific research objectives. 8. Significance of the study. 9. Relevant theoretical and conceptual frameworks. 10. Proposed research methodology, including design, population, sampling, data collection and analysis. 11. Literature review themes. 12. Ethical considerations. 13. Scope and limitations. 14. Expected contributions. 15. Recommended next steps. Use formal university-level language. Maintain logical alignment between questions, objectives and methodology. Do not fabricate citations, statistics or research findings. Clearly distinguish proposed research directions from established evidence.`;
  try { const reply = await callAI(prompt); const box = document.createElement("div"); box.className = "result"; const heading = document.createElement("h3"); heading.textContent = "Your AI-generated research framework"; const output = document.createElement("div"); output.style.whiteSpace = "pre-wrap"; output.textContent = reply; box.append(heading,output); researchResult.replaceChildren(box); }
  catch (error) { const box = document.createElement("div"); box.className = "result error-text"; box.textContent = "Unable to generate the research framework.\n\n" + error.message; researchResult.replaceChildren(box); }
  finally { researchButton.disabled = false; researchButton.textContent = "✧ Generate research framework"; }
});
researchTopic.addEventListener("keydown", event => { if (event.key === "Enter") { event.preventDefault(); researchButton.click(); } });

// =============================================
// SMART DIGITAL LIBRARY
// =============================================
const librarySearch = document.getElementById("librarySearch");
const libraryFromYear = document.getElementById("libraryFromYear");
const libraryToYear = document.getElementById("libraryToYear");
const librarySearchBtn = document.getElementById("librarySearchBtn");
const libraryStatus = document.getElementById("libraryStatus");
const libraryProviders = document.getElementById("libraryProviders");
const libraryResults = document.getElementById("libraryResults");
function safeText(value, fallback = "Not available") { return value === null || value === undefined || value === "" ? fallback : String(value); }
function createLibraryResult(resource) {
  const item = document.createElement("article"); item.className = "library-item";
  const title = document.createElement("strong"); title.textContent = safeText(resource.title,"Untitled publication");
  const meta = document.createElement("div"); meta.className = "library-meta";
  [safeText(resource.provider),safeText(resource.type),"Year: " + safeText(resource.year)].forEach(value => { const badge = document.createElement("span"); badge.className = "badge"; badge.textContent = value; meta.appendChild(badge); });
  const authors = document.createElement("p"); authors.textContent = "Authors: " + (Array.isArray(resource.authors) && resource.authors.length ? resource.authors.join(", ") : "Not listed");
  item.append(title,meta,authors);
  if (resource.journal) { const journal = document.createElement("p"); journal.textContent = "Publication: " + resource.journal; item.appendChild(journal); }
  if (resource.doi) { const doi = document.createElement("p"); doi.textContent = "DOI: " + resource.doi; item.appendChild(doi); }
  if (resource.url) {
    try { const url = new URL(resource.url); if (url.protocol === "https:" || url.protocol === "http:") { const link = document.createElement("a"); link.className = "library-link"; link.href = url.href; link.target = "_blank"; link.rel = "noopener noreferrer"; link.textContent = "Open publication or record ↗"; item.appendChild(link); } }
    catch (_) { /* Ignore malformed external links. */ }
  }
  return item;
}
async function searchLibrary() {
  const query = librarySearch.value.trim(); const fromYear = libraryFromYear.value.trim(); const toYear = libraryToYear.value.trim();
  if (!query) { libraryStatus.textContent = "Please enter a topic, title or keyword to search."; librarySearch.focus(); return; }
  if ((fromYear && !/^\d{4}$/.test(fromYear)) || (toYear && !/^\d{4}$/.test(toYear))) { libraryStatus.textContent = "Enter publication years using four digits."; return; }
  if (fromYear && toYear && Number(fromYear) > Number(toYear)) { libraryStatus.textContent = "The starting year cannot be later than the ending year."; return; }
  const currentYear = new Date().getFullYear();
  if ((fromYear && Number(fromYear) > currentYear) || (toYear && Number(toYear) > currentYear)) { libraryStatus.textContent = "Please enter a publication year that is not in the future."; return; }
  librarySearchBtn.disabled = true; librarySearchBtn.textContent = "Searching..."; libraryStatus.textContent = "Searching academic databases. Please wait..."; libraryProviders.replaceChildren(); libraryResults.replaceChildren();
  try {
    const params = new URLSearchParams({q:query}); if (fromYear) params.set("fromYear",fromYear); if (toYear) params.set("toYear",toYear);
    const response = await fetch(WORKER_URL.replace(/\/?$/,"/") + "library/search?" + params.toString());
    let data; try { data = await response.json(); } catch (_) { throw new Error("The library service returned an unreadable response."); }
    if (!response.ok) throw new Error(data.error || "Library search failed with HTTP " + response.status + ".");
    if (!data || !Array.isArray(data.resources)) throw new Error("The library returned an invalid resource list.");
    const providers = Array.isArray(data.providers) ? data.providers : [];
    providers.forEach(source => { const badge = document.createElement("span"); badge.className = "library-provider"; badge.textContent = safeText(source.provider) + ": " + (source.success ? "Available" : "Temporarily unavailable"); libraryProviders.appendChild(badge); });
    // The Worker currently returns all records from each provider; apply year bounds here too.
    const resources = data.resources.filter(resource => {
      const year = Number(resource.year);
      if (!Number.isInteger(year)) return !fromYear && !toYear;
      if (fromYear && year < Number(fromYear)) return false;
      if (toYear && year > Number(toYear)) return false;
      return true;
    });
    if (!resources.length) { libraryStatus.textContent = "No publications matched your selected years. Try a broader year range or remove the year filters."; return; }
    const fragment = document.createDocumentFragment(); resources.forEach(resource => fragment.appendChild(createLibraryResult(resource))); libraryResults.appendChild(fragment);
    const unavailable = providers.filter(source => !source.success).length;
    libraryStatus.textContent = "Found " + resources.length + " academic resources for \"" + query + "\"." + (unavailable ? " Some databases are temporarily unavailable." : " All connected databases responded successfully.");
  } catch (error) { libraryStatus.textContent = "Unable to complete the academic search: " + error.message; }
  finally { librarySearchBtn.disabled = false; librarySearchBtn.textContent = "Search"; }
}
librarySearchBtn.addEventListener("click",searchLibrary);
[librarySearch,libraryFromYear,libraryToYear].forEach(field => field.addEventListener("keydown",event => { if (event.key === "Enter") { event.preventDefault(); searchLibrary(); } }));

// =============================================
// GEMINI ACADEMIC SUMMARISER
// =============================================
const summaryTitle = document.getElementById("summaryTitle");
const summaryText = document.getElementById("summaryText");
const summarizeBtn = document.getElementById("summarizeBtn");
const clearSummaryBtn = document.getElementById("clearSummaryBtn");
const summaryStatus = document.getElementById("summaryStatus");
const summaryResult = document.getElementById("summaryResult");
summarizeBtn.addEventListener("click",async () => {
  const title = summaryTitle.value.trim(); const text = summaryText.value.trim(); summaryStatus.textContent = ""; summaryResult.replaceChildren();
  if (!text) { summaryStatus.textContent = "Please paste an abstract or academic text to summarise."; summaryText.focus(); return; }
  if (text.length > 12000) { summaryStatus.textContent = "The text is too long. Please limit it to 12,000 characters."; return; }
  summarizeBtn.disabled = true; summarizeBtn.textContent = "Summarising...";
  const loading = document.createElement("div"); loading.className = "result"; loading.textContent = "✧ Gemini is analysing the supplied academic material. Please wait..."; summaryResult.appendChild(loading);
  try {
    const response = await fetch(WORKER_URL.replace(/\/?$/,"/") + "library/summarize",{method:"POST",headers:{"Content-Type":"application/json"},body:JSON.stringify({title:title || "Academic research material",text})});
    let data; try { data = await response.json(); } catch (_) { throw new Error("The summarisation service returned an unreadable response."); }
    if (!response.ok) throw new Error(data.error || "The summarisation service returned HTTP " + response.status + ".");
    if (!data || typeof data.reply !== "string" || !data.reply.trim()) throw new Error("Gemini returned an empty summary.");
    const box = document.createElement("div"); box.className = "result"; const heading = document.createElement("h3"); heading.textContent = "AI-generated academic summary"; const output = document.createElement("div"); output.style.whiteSpace = "pre-wrap"; output.textContent = data.reply; box.append(heading,output); summaryResult.replaceChildren(box); summaryStatus.textContent = "Summary generated successfully. Review the output against the original material.";
  } catch (error) { summaryResult.replaceChildren(); summaryStatus.textContent = "Summarisation failed: " + error.message; }
  finally { summarizeBtn.disabled = false; summarizeBtn.textContent = "✧ Summarise with Gemini"; }
});
clearSummaryBtn.addEventListener("click",() => { summaryTitle.value = ""; summaryText.value = ""; summaryStatus.textContent = ""; summaryResult.replaceChildren(); });
</script>
</body>
</html>
