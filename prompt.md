the 3 files but be html nothing else make this code must polished. also ive included how to add a new model with vision capabilities. so add a file upload button. and make a new page for shop.smilyai.org for our teamup with the 3d lab to make 3d stuff make it real shop just no pay yet make it easy to add products no backedn yet.<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SmilyAI — Independent AI Research Lab Free AI + 3D prints</title>
    <meta name="description" content="SmilyAI is an independent AI research lab building open, capable language models, video generation, and multimodal AI systems.">
    <meta name="theme-color" content="#09090b">
    <meta property="og:title" content="SmilyAI — Independent AI Research Lab">
    <meta property="og:description" content="Building the future of open intelligence. Try our models, explore our research.">
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://smilyai.org">
    <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>✦</text></svg>">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
    <style>
        /* ═══════════════════════════════════════════
           THEME — EDIT THESE EASILY
           ═══════════════════════════════════════════ */
        :root {
            --primary: #6366f1;
            --primary-light: #818cf8;
            --primary-dark: #4f46e5;
            --accent: #06b6d4;
            --bg-dark: #09090b;
            --bg-card: #111114;
            --bg-card-hover: #18181b;
            --text: #fafafa;
            --text-muted: #a1a1aa;
            --text-dim: #71717a;
            --border: #27272a;
            --border-light: #3f3f46;
            --green: #22c55e;
            --yellow: #eab308;
        }

        /* ═══════════════════════════════════════════
           RESET & BASE
           ═══════════════════════════════════════════ */
        *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }
        html { scroll-behavior: smooth; scrollbar-width: thin; scrollbar-color: var(--border) transparent; }
        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
            background: var(--bg-dark);
            color: var(--text);
            overflow-x: hidden;
            line-height: 1.6;
            -webkit-font-smoothing: antialiased;
            -moz-osx-font-smoothing: grayscale;
        }
        a { text-decoration: none; color: inherit; }
        button { font-family: inherit; }
        ::selection { background: var(--primary); color: white; }
        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: transparent; }
        ::-webkit-scrollbar-thumb { background: var(--border); border-radius: 10px; }

        /* ═══════════════════════════════════════════
           NAVIGATION
           ═══════════════════════════════════════════ */
        nav {
            position: fixed; top: 0; left: 0; right: 0; z-index: 100;
            padding: 0 2rem; height: 64px;
            display: flex; align-items: center; justify-content: space-between;
            background: rgba(9,9,11,0.6);
            backdrop-filter: blur(24px); -webkit-backdrop-filter: blur(24px);
            border-bottom: 1px solid transparent;
            transition: all 0.3s ease;
        }
        nav.scrolled { border-bottom-color: var(--border); background: rgba(9,9,11,0.92); }
        .nav-logo {
            font-size: 1.1rem; font-weight: 700; letter-spacing: -0.02em;
            display: flex; align-items: center; gap: 0.5rem;
        }
        .nav-logo .dot {
            width: 8px; height: 8px; border-radius: 50%; background: var(--primary);
            animation: pulse-dot 2s ease-in-out infinite;
        }
        .nav-links { display: flex; align-items: center; gap: 1.75rem; }
        .nav-links a {
            font-size: 0.85rem; color: var(--text-muted); font-weight: 500;
            transition: color 0.2s; position: relative;
        }
        .nav-links a:hover { color: var(--text); }
        .nav-cta {
            padding: 0.5rem 1.25rem; border-radius: 8px; font-size: 0.85rem; font-weight: 600;
            background: var(--primary); color: white !important; transition: all 0.2s;
            display: inline-flex; align-items: center; gap: 0.4rem;
        }
        .nav-cta:hover { background: var(--primary-dark); transform: translateY(-1px); box-shadow: 0 4px 20px rgba(99,102,241,0.4); }

        /* Mobile menu */
        .nav-hamburger {
            display: none; background: none; border: none; color: var(--text-muted);
            cursor: pointer; padding: 0.5rem; border-radius: 8px; transition: color 0.2s;
        }
        .nav-hamburger:hover { color: var(--text); }
        .mobile-menu {
            display: none; position: fixed; top: 64px; left: 0; right: 0;
            background: rgba(9,9,11,0.97); backdrop-filter: blur(24px);
            border-bottom: 1px solid var(--border);
            padding: 1rem 2rem 1.5rem; z-index: 99;
            flex-direction: column; gap: 0.5rem;
        }
        .mobile-menu.open { display: flex; }
        .mobile-menu a {
            padding: 0.75rem 0; font-size: 0.95rem; color: var(--text-muted);
            border-bottom: 1px solid var(--border); font-weight: 500; display: block;
        }
        .mobile-menu a:last-child { border-bottom: none; }
        .mobile-menu a:hover { color: var(--text); }

        /* ═══════════════════════════════════════════
           HERO (full-width, not constrained)
           ═══════════════════════════════════════════ */
        .hero {
            position: relative; min-height: 100vh; width: 100%;
            display: flex; flex-direction: column; align-items: center; justify-content: center;
            overflow: hidden;
        }
        .hero-canvas { position: absolute; inset: 0; z-index: 0; width: 100%; height: 100%; }
        .hero-glow {
            position: absolute; width: 600px; height: 600px; border-radius: 50%;
            filter: blur(140px); opacity: 0.12; pointer-events: none; z-index: 0;
        }
        .hero-glow-1 { background: var(--primary); top: 10%; left: 15%; animation: float-glow 10s ease-in-out infinite; }
        .hero-glow-2 { background: var(--accent); bottom: 15%; right: 10%; animation: float-glow 12s ease-in-out infinite reverse; }

        .hero-content {
            position: relative; z-index: 2; text-align: center; max-width: 880px; padding: 0 2rem;
        }
        .hero-badge {
            display: inline-flex; align-items: center; gap: 0.5rem;
            padding: 0.4rem 1rem; border-radius: 100px;
            border: 1px solid var(--border); background: rgba(255,255,255,0.03);
            font-size: 0.78rem; color: var(--text-muted); font-weight: 500;
            margin-bottom: 2rem;
            opacity: 0; animation: fadeUp 0.8s 0.2s forwards;
        }
        .hero-badge .live-dot {
            width: 6px; height: 6px; border-radius: 50%; background: var(--green);
            animation: pulse-dot 2s ease-in-out infinite;
        }
        .hero-title {
            font-size: clamp(2.75rem, 6.5vw, 5rem); font-weight: 800; letter-spacing: -0.04em;
            line-height: 1.08; margin-bottom: 1.5rem;
            opacity: 0; animation: fadeUp 0.8s 0.4s forwards;
        }
        .hero-title .gradient {
            background: linear-gradient(135deg, var(--primary-light), var(--accent));
            -webkit-background-clip: text; -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        .hero-sub {
            font-size: clamp(1rem, 1.8vw, 1.2rem); color: var(--text-muted); max-width: 600px;
            margin: 0 auto 2.5rem; font-weight: 400; line-height: 1.75;
            opacity: 0; animation: fadeUp 0.8s 0.6s forwards;
        }
        .hero-actions {
            display: flex; gap: 1rem; justify-content: center; flex-wrap: wrap;
            opacity: 0; animation: fadeUp 0.8s 0.8s forwards;
        }
        .btn {
            display: inline-flex; align-items: center; gap: 0.5rem;
            padding: 0.75rem 1.75rem; border-radius: 10px; font-size: 0.925rem; font-weight: 600;
            cursor: pointer; border: none; transition: all 0.25s; font-family: inherit;
        }
        .btn-primary { background: var(--primary); color: white; }
        .btn-primary:hover { background: var(--primary-dark); transform: translateY(-2px); box-shadow: 0 8px 30px rgba(99,102,241,0.35); }
        .btn-secondary { background: transparent; color: var(--text); border: 1px solid var(--border); }
        .btn-secondary:hover { border-color: var(--border-light); background: rgba(255,255,255,0.03); transform: translateY(-2px); }

        .scroll-indicator {
            position: absolute; bottom: 2.5rem; left: 50%; transform: translateX(-50%);
            z-index: 2; display: flex; flex-direction: column; align-items: center; gap: 0.75rem;
            opacity: 0; animation: fadeUp 0.8s 1.2s forwards;
        }
        .scroll-text {
            font-size: 0.7rem; color: var(--text-dim); letter-spacing: 0.18em;
            text-transform: uppercase; font-weight: 500;
        }
        .scroll-line {
            width: 1px; height: 40px;
            background: linear-gradient(to bottom, var(--border-light), transparent);
            position: relative; overflow: hidden;
        }
        .scroll-line::after {
            content: ''; position: absolute; top: -100%; left: 0; width: 100%; height: 100%;
            background: linear-gradient(to bottom, transparent, var(--primary-light), transparent);
            animation: scrollDown 2s ease-in-out infinite;
        }

        /* ═══════════════════════════════════════════
           CONSTRAINED SECTIONS
           ═══════════════════════════════════════════ */
        .container { max-width: 1200px; margin: 0 auto; padding: 6rem 2rem; }
        .section-label {
            font-size: 0.73rem; font-weight: 600; text-transform: uppercase; letter-spacing: 0.15em;
            color: var(--primary-light); margin-bottom: 1rem;
            display: flex; align-items: center; gap: 0.75rem;
        }
        .section-label::before { content: ''; width: 20px; height: 1px; background: var(--primary-light); }
        .section-title {
            font-size: clamp(1.85rem, 3.5vw, 2.75rem); font-weight: 800; letter-spacing: -0.03em;
            margin-bottom: 1rem; line-height: 1.15;
        }
        .section-desc {
            color: var(--text-muted); max-width: 560px; font-size: 1.02rem;
            margin-bottom: 3.5rem; line-height: 1.75;
        }

        /* ═══════════════════════════════════════════
           STATS BAR (full width)
           ═══════════════════════════════════════════ */
        .stats-bar {
            display: grid; grid-template-columns: repeat(4, 1fr);
            gap: 1px; background: var(--border);
            border-top: 1px solid var(--border); border-bottom: 1px solid var(--border);
        }
        .stat-item { padding: 2.5rem 1.5rem; text-align: center; background: var(--bg-dark); }
        .stat-number {
            font-size: 1.75rem; font-weight: 800; letter-spacing: -0.02em; margin-bottom: 0.25rem;
        }
        .stat-number .accent { color: var(--primary-light); }
        .stat-label {
            font-size: 0.78rem; color: var(--text-dim); font-weight: 500;
            text-transform: uppercase; letter-spacing: 0.08em;
        }

        /* ═══════════════════════════════════════════
           ABOUT / MISSION
           ═══════════════════════════════════════════ */
        .about-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 4rem; align-items: center; }
        .about-visual {
            position: relative; aspect-ratio: 1; border-radius: 20px;
            background: linear-gradient(135deg, rgba(99,102,241,0.08), rgba(6,182,212,0.04));
            border: 1px solid var(--border);
            display: flex; align-items: center; justify-content: center; overflow: hidden;
        }
        .about-visual canvas { width: 100%; height: 100%; display: block; }
        .about-text h3 { font-size: 1.4rem; font-weight: 700; margin-bottom: 1rem; }
        .about-text p { color: var(--text-muted); margin-bottom: 1.25rem; line-height: 1.8; font-size: 0.95rem; }
        .about-values { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; margin-top: 2rem; }
        .value-item {
            padding: 1.25rem; border-radius: 12px;
            border: 1px solid var(--border); background: var(--bg-card);
            transition: border-color 0.2s;
        }
        .value-item:hover { border-color: var(--border-light); }
        .value-item h4 { font-size: 0.88rem; font-weight: 600; margin-bottom: 0.3rem; }
        .value-item p { font-size: 0.78rem; color: var(--text-dim); line-height: 1.5; margin-bottom: 0; }

        /* ═══════════════════════════════════════════
           PROJECTS
           ═══════════════════════════════════════════ */
        .projects-grid {
            display: grid; grid-template-columns: repeat(auto-fill, minmax(300px, 1fr)); gap: 1.25rem;
        }
        .project-card {
            border: 1px solid var(--border); border-radius: 16px; padding: 2rem;
            background: var(--bg-card); transition: all 0.3s ease;
            position: relative; overflow: hidden; cursor: default;
        }
        .project-card::before {
            content: ''; position: absolute; inset: 0;
            background: radial-gradient(500px circle at var(--mx, 50%) var(--my, 50%), rgba(99,102,241,0.06), transparent 60%);
            opacity: 0; transition: opacity 0.3s; pointer-events: none;
        }
        .project-card:hover::before { opacity: 1; }
        .project-card:hover { border-color: var(--border-light); transform: translateY(-3px); }
        .project-header {
            display: flex; align-items: flex-start; justify-content: space-between;
            margin-bottom: 1.25rem; position: relative;
        }
        .project-icon {
            width: 44px; height: 44px; border-radius: 10px;
            display: flex; align-items: center; justify-content: center; font-size: 1.2rem;
            background: linear-gradient(135deg, rgba(99,102,241,0.12), rgba(6,182,212,0.08));
            border: 1px solid rgba(99,102,241,0.15);
        }
        .project-status {
            display: inline-flex; align-items: center; gap: 0.375rem;
            padding: 0.25rem 0.7rem; border-radius: 100px;
            font-size: 0.68rem; font-weight: 600; text-transform: uppercase; letter-spacing: 0.04em;
        }
        .status-active { background: rgba(34,197,94,0.1); color: #4ade80; border: 1px solid rgba(34,197,94,0.2); }
        .status-active .sdot { background: var(--green); animation: pulse-dot 2s ease-in-out infinite; }
        .status-progress { background: rgba(234,179,8,0.1); color: #facc15; border: 1px solid rgba(234,179,8,0.2); }
        .status-progress .sdot { background: var(--yellow); animation: pulse-dot 2s ease-in-out infinite; }
        .status-future { background: rgba(99,102,241,0.1); color: var(--primary-light); border: 1px solid rgba(99,102,241,0.2); }
        .status-future .sdot { background: var(--primary); }
        .status-retired { background: rgba(161,161,170,0.08); color: var(--text-dim); border: 1px solid rgba(161,161,170,0.12); }
        .status-retired .sdot { background: var(--text-dim); }
        .sdot { width: 5px; height: 5px; border-radius: 50%; flex-shrink: 0; }
        .project-name { font-size: 1.15rem; font-weight: 700; margin-bottom: 0.5rem; position: relative; }
        .project-desc { color: var(--text-muted); font-size: 0.88rem; line-height: 1.7; position: relative; }
        .project-tags { display: flex; gap: 0.5rem; flex-wrap: wrap; margin-top: 1.25rem; position: relative; }
        .project-tag {
            padding: 0.2rem 0.55rem; border-radius: 6px; font-size: 0.68rem; font-weight: 500;
            background: rgba(255,255,255,0.03); color: var(--text-dim); border: 1px solid var(--border);
        }

        /* ═══════════════════════════════════════════
           CTA SECTION
           ═══════════════════════════════════════════ */
        .cta-section { text-align: center; position: relative; }
        .cta-section::before {
            content: ''; position: absolute; inset: 0;
            background: radial-gradient(ellipse at center, rgba(99,102,241,0.07), transparent 70%);
            pointer-events: none;
        }
        .cta-section .section-label { justify-content: center; }
        .cta-section .section-title { max-width: 600px; margin: 0 auto 1rem; }
        .cta-section .section-desc { margin: 0 auto 2.5rem; text-align: center; }

        /* ═══════════════════════════════════════════
           FOOTER
           ═══════════════════════════════════════════ */
        footer {
            border-top: 1px solid var(--border); padding: 2.5rem 2rem;
            max-width: 1200px; margin: 0 auto;
            display: flex; justify-content: space-between; align-items: center;
        }
        .footer-left { font-size: 0.8rem; color: var(--text-dim); }
        .footer-links { display: flex; gap: 1.5rem; }
        .footer-links a { font-size: 0.8rem; color: var(--text-dim); transition: color 0.2s; }
        .footer-links a:hover { color: var(--text-muted); }

        /* ═══════════════════════════════════════════
           ANIMATIONS
           ═══════════════════════════════════════════ */
        @keyframes fadeUp {
            from { opacity: 0; transform: translateY(24px); }
            to { opacity: 1; transform: translateY(0); }
        }
        @keyframes pulse-dot {
            0%, 100% { opacity: 1; } 50% { opacity: 0.3; }
        }
        @keyframes float-glow {
            0%, 100% { transform: translate(0, 0); } 50% { transform: translate(30px, -20px); }
        }
        @keyframes scrollDown {
            0% { top: -100%; } 100% { top: 200%; }
        }

        .reveal {
            opacity: 0; transform: translateY(30px);
            transition: all 0.7s cubic-bezier(0.16, 1, 0.3, 1);
        }
        .reveal.visible { opacity: 1; transform: translateY(0); }

        /* ═══════════════════════════════════════════
           RESPONSIVE
           ═══════════════════════════════════════════ */
        @media (max-width: 900px) {
            .about-grid { grid-template-columns: 1fr; gap: 2.5rem; }
            .about-visual { max-height: 320px; }
        }
        @media (max-width: 768px) {
            nav { padding: 0 1.25rem; }
            .nav-links { display: none; }
            .nav-hamburger { display: block; }
            .stats-bar { grid-template-columns: repeat(2, 1fr); }
            .stat-item { padding: 1.75rem 1rem; }
            .stat-number { font-size: 1.35rem; }
            .projects-grid { grid-template-columns: 1fr; }
            .container { padding: 4rem 1.25rem; }
            .about-values { grid-template-columns: 1fr; }
            footer { flex-direction: column; gap: 1.25rem; text-align: center; }
        }

        /* Noscript */
        noscript .noscript-msg {
            min-height: 100vh; display: flex; align-items: center; justify-content: center;
            text-align: center; padding: 2rem;
        }
    </style>
</head>
<body>

<noscript>
    <div class="noscript-msg">
        <div>
            <h1 style="font-size:2rem;margin-bottom:1rem;">SmilyAI</h1>
            <p style="color:#a1a1aa;">Please enable JavaScript to use this website.</p>
        </div>
    </div>
</noscript>

<!-- NAV -->
<nav id="nav">
    <a href="/" class="nav-logo"><span class="dot"></span> SmilyAI</a>
    <div class="nav-links">
        <a href="#research">Research</a>
        <a href="#projects">Projects</a>
        <a href="https://chat.smilyai.org" class="nav-cta" rel="noopener noreferrer">
            <svg width="14" height="14" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M21 15a2 2 0 01-2 2H7l-4 4V5a2 2 0 012-2h14a2 2 0 012 2z"/></svg>
            Chat with AI
        </a>
        <a href="https://shop.smilyai.org" class="nav-cta" rel="noopener noreferrer">
            <svg width="14" height="14" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M21 15a2 2 0 01-2 2H7l-4 4V5a2 2 0 012-2h14a2 2 0 012 2z"/></svg>
            Buy Our 3D prints!
        </a>
    </div>
    <button class="nav-hamburger" id="hamburgerBtn" aria-label="Open menu">
        <svg width="22" height="22" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M3 12h18M3 6h18M3 18h18"/></svg>
    </button>
</nav>
<div class="mobile-menu" id="mobileMenu">
    <a href="#research">Research</a>
    <a href="#projects">Projects</a>
    <a href="https://chat.smilyai.org" rel="noopener noreferrer">Chat with AI →</a>
</div>

<!-- HERO -->
<div class="hero">
    <div class="hero-glow hero-glow-1"></div>
    <div class="hero-glow hero-glow-2"></div>
    <canvas class="hero-canvas" id="heroCanvas"></canvas>

    <div class="hero-content">
        <div class="hero-badge"><span class="live-dot"></span> Independent AI Research Lab</div>
        <h1 class="hero-title">Building the future<br>of <span class="gradient">open intelligence</span></h1>
        <p class="hero-sub">We're a small, independent research team pushing the boundaries of language models, video generation, and multimodal AI — making powerful tools accessible to everyone.</p>
        <div class="hero-actions">
            <a href="https://chat.smilyai.org" class="btn btn-primary" rel="noopener noreferrer">
                <svg width="16" height="16" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M21 15a2 2 0 01-2 2H7l-4 4V5a2 2 0 012-2h14a2 2 0 012 2z"/></svg>
                Try our models
            </a>
            <a href="#projects" class="btn btn-secondary">View research ↓</a>
        </div>
    </div>
    <div class="hero-content">
        <div class="hero-badge"><span class="live-dot"></span>RECENT NEWS</div>
        <p class="hero-sub">We have teamed up with ryan chneg to make 3d stuff</p>
    </div>

    <div class="scroll-indicator">
        <span class="scroll-text">Scroll to explore</span>
        <div class="scroll-line"></div>
    </div>
</div>

<!-- STATS -->
<div class="stats-bar reveal">
    <div class="stat-item"><div class="stat-number"><span class="accent">4</span></div><div class="stat-label">Research Projects</div></div>
    <div class="stat-item"><div class="stat-number"><span class="accent">Open</span></div><div class="stat-label">Source Commitment</div></div>
    <div class="stat-item"><div class="stat-number"><span class="accent">LLM</span></div><div class="stat-label">Specialization</div></div>
    <div class="stat-item"><div class="stat-number"><span class="accent">Indie</span></div><div class="stat-label">Research Lab</div></div>
</div>

<!-- ABOUT -->
<section id="research">
    <div class="container">
        <div class="about-grid">
            <div class="about-text reveal">
                <div class="section-label">Who we are</div>
                <h2 class="section-title">Independent research,<br>real results.</h2>
                <p>SmilyAI is an indie AI research lab focused on building capable, efficient models without the overhead of big tech. We believe the most meaningful progress happens when small teams move fast and stay focused.</p>
                <p>Our work spans large language models, video generation, and multimodal systems — all built with an open-first philosophy.</p>
                <div class="about-values">
                    <div class="value-item"><h4>🔬 Research-first</h4><p>Every product starts as a research question.</p></div>
                    <div class="value-item"><h4>🌍 Open by default</h4><p>We share our work with the community.</p></div>
                    <div class="value-item"><h4>⚡ Ship fast</h4><p>Small team, no bureaucracy, rapid iteration.</p></div>
                    <div class="value-item"><h4>🎯 Focused</h4><p>Quality over quantity in everything we build.</p></div>
                </div>
            </div>
            <div class="about-visual reveal">
                <canvas id="nnCanvas"></canvas>
            </div>
        </div>
    </div>
</section>

<!-- PROJECTS -->
<section id="projects">
    <div class="container">
        <div class="reveal">
            <div class="section-label">Latest Projects</div>
            <h2 class="section-title">What we're building</h2>
            <p class="section-desc">Our active research initiatives — from production language models to next-generation multimodal systems.</p>
        </div>
        <div class="projects-grid" id="projectsGrid"></div>
    </div>
</section>

<!-- CTA -->
<div class="container cta-section reveal">
    <div class="section-label">Try it now</div>
    <h2 class="section-title">Experience our models firsthand</h2>
    <p class="section-desc">Jump into a conversation with our latest LLMs. No sign-up required — just start chatting.</p>
    <a href="https://chat.smilyai.org" class="btn btn-primary" rel="noopener noreferrer" style="font-size:1rem;padding:0.85rem 2.25rem;">
        Open SmilyAI Chat →
    </a>
    <div class="section-label">Support us, buy some cool 3D prints from our Eshop</div>
    <h2 class="section-title">We Teamed up with RC3D labs to bring you these cool 3d prints!</h2>
    <a href="https://shop.smilyai.org" class="btn btn-primary" rel="noopener noreferrer" style="font-size:1rem;padding:0.85rem 2.25rem;">
        Open SmilyAI 3D Print Shop →
    </a>
</div>

<!-- FOOTER -->
<footer>
    <div class="footer-left">© 2025 SmilyAI. Independent AI Research.</div>
    <div class="footer-links">
        <a href="#research">Research</a>
        <a href="#projects">Projects</a>
        <a href="https://chat.smilyai.org" rel="noopener noreferrer">Chat</a>
    </div>
</footer>

<script>
/* ═══════════════════════════════════════════════════════
   PROJECTS — ADD / EDIT / REMOVE PROJECTS HERE
   ═══════════════════════════════════════════════════════ */
const PROJECTS = [
    {
        name: "SmilyAI Nova LLM Series",
        description: "Our flagship large language model family. Optimized for reasoning, instruction following, and code generation. Available now through our chat interface.",
        status: "active",       // active | progress | future | retired
        icon: "✦",
        tags: ["LLM", "Reasoning", "Production"]
    },
    {
        name: "DualFusion",
        description: "A multimodal generative system that creates synchronized image and audio content from text descriptions. Currently in active development.",
        status: "progress",
        icon: "◐",
        tags: ["Multimodal", "Image", "Audio"]
    },
    {
        name: "FrameShot",
        description: "Next-generation video generation model capable of producing high-fidelity video clips from natural language prompts. In early research phase.",
        status: "future",
        icon: "▶",
        tags: ["Video", "Generation", "Upcoming"]
    },
    {
        name: "SmilyAI Sam LLM Series",
        description: "Our first-generation language model series. Pioneered our approach to efficient training and inference. Now succeeded by the Nova series.",
        status: "retired",
        icon: "◇",
        tags: ["LLM", "Legacy", "Archived"]
    }
];
/* ═══════════════════════════════════════════════════════ */

const STATUS_MAP = {
    active:   { label: 'Active',      cls: 'status-active' },
    progress: { label: 'In Progress', cls: 'status-progress' },
    future:   { label: 'Coming Soon', cls: 'status-future' },
    retired:  { label: 'Retired',     cls: 'status-retired' }
};

function escapeHtml(str) {
    const d = document.createElement('div');
    d.textContent = str;
    return d.innerHTML;
}

function renderProjects() {
    const grid = document.getElementById('projectsGrid');
    grid.innerHTML = '';
    PROJECTS.forEach(function(p, i) {
        var s = STATUS_MAP[p.status] || STATUS_MAP.active;
        var card = document.createElement('div');
        card.className = 'project-card reveal';
        card.style.transitionDelay = (i * 0.1) + 's';
        card.innerHTML =
            '<div class="project-header">' +
                '<div class="project-icon">' + escapeHtml(p.icon) + '</div>' +
                '<div class="project-status ' + s.cls + '"><span class="sdot"></span> ' + escapeHtml(s.label) + '</div>' +
            '</div>' +
            '<div class="project-name">' + escapeHtml(p.name) + '</div>' +
            '<div class="project-desc">' + escapeHtml(p.description) + '</div>' +
            '<div class="project-tags">' + p.tags.map(function(t) { return '<span class="project-tag">' + escapeHtml(t) + '</span>'; }).join('') + '</div>';
        card.addEventListener('mousemove', function(e) {
            var r = card.getBoundingClientRect();
            card.style.setProperty('--mx', (e.clientX - r.left) + 'px');
            card.style.setProperty('--my', (e.clientY - r.top) + 'px');
        });
        grid.appendChild(card);
    });
    // Re-observe new reveal elements
    grid.querySelectorAll('.reveal').forEach(function(el) { observer.observe(el); });
}

/* ═══════════════════════════════════════════
   HERO PARTICLE CANVAS (DPI-aware)
   ═══════════════════════════════════════════ */
(function() {
    var c = document.getElementById('heroCanvas');
    var ctx = c.getContext('2d');
    if (!ctx) return;
    var W, H, dpr, particles = [], mouse = { x: -9999, y: -9999 };
    var COUNT = 70, CONNECT = 140, SPEED = 0.3;
    var animId;

    function resize() {
        dpr = Math.min(window.devicePixelRatio || 1, 2);
        W = c.offsetWidth;
        H = c.offsetHeight;
        c.width = W * dpr;
        c.height = H * dpr;
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    }

    function init() {
        resize();
        particles = [];
        for (var i = 0; i < COUNT; i++) {
            particles.push({
                x: Math.random() * W, y: Math.random() * H,
                vx: (Math.random() - 0.5) * SPEED, vy: (Math.random() - 0.5) * SPEED,
                r: Math.random() * 1.5 + 0.5
            });
        }
    }

    window.addEventListener('resize', function() { resize(); });
    c.addEventListener('mousemove', function(e) {
        var r = c.getBoundingClientRect();
        mouse.x = e.clientX - r.left;
        mouse.y = e.clientY - r.top;
    });
    c.addEventListener('mouseleave', function() { mouse.x = -9999; mouse.y = -9999; });

    function draw() {
        ctx.clearRect(0, 0, W, H);
        for (var i = 0; i < particles.length; i++) {
            var p = particles[i];
            p.x += p.vx; p.y += p.vy;
            if (p.x < 0 || p.x > W) p.vx *= -1;
            if (p.y < 0 || p.y > H) p.vy *= -1;
            // Clamp in bounds
            p.x = Math.max(0, Math.min(W, p.x));
            p.y = Math.max(0, Math.min(H, p.y));

            var dm = Math.sqrt((p.x - mouse.x) * (p.x - mouse.x) + (p.y - mouse.y) * (p.y - mouse.y));
            if (dm < 180) {
                var angle = Math.atan2(p.y - mouse.y, p.x - mouse.x);
                p.x += Math.cos(angle) * 0.6;
                p.y += Math.sin(angle) * 0.6;
            }

            ctx.beginPath();
            ctx.arc(p.x, p.y, p.r, 0, 6.2832);
            ctx.fillStyle = 'rgba(99,102,241,0.45)';
            ctx.fill();
        }

        for (var i = 0; i < particles.length; i++) {
            for (var j = i + 1; j < particles.length; j++) {
                var dx = particles[i].x - particles[j].x;
                var dy = particles[i].y - particles[j].y;
                var d = Math.sqrt(dx * dx + dy * dy);
                if (d < CONNECT) {
                    ctx.beginPath();
                    ctx.moveTo(particles[i].x, particles[i].y);
                    ctx.lineTo(particles[j].x, particles[j].y);
                    ctx.strokeStyle = 'rgba(99,102,241,' + (0.12 * (1 - d / CONNECT)) + ')';
                    ctx.lineWidth = 0.5;
                    ctx.stroke();
                }
            }
        }
        animId = requestAnimationFrame(draw);
    }

    init();
    draw();
})();

/* ═══════════════════════════════════════════
   NEURAL NET CANVAS (DPI-aware)
   ═══════════════════════════════════════════ */
(function() {
    var c = document.getElementById('nnCanvas');
    var ctx = c.getContext('2d');
    if (!ctx) return;
    var W, H, dpr, t = 0;
    var layers = [4, 6, 8, 6, 4];

    function resize() {
        var parent = c.parentElement;
        if (!parent) return;
        dpr = Math.min(window.devicePixelRatio || 1, 2);
        W = parent.offsetWidth;
        H = parent.offsetHeight;
        c.width = W * dpr;
        c.height = H * dpr;
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    }

    window.addEventListener('resize', resize);
    // Delay initial resize to ensure parent is laid out
    requestAnimationFrame(function() { resize(); });

    function draw() {
        t += 0.008;
        ctx.clearRect(0, 0, W, H);
        if (W === 0 || H === 0) { requestAnimationFrame(draw); return; }

        var padX = 50, padY = 40;
        var lw = (W - padX * 2) / (layers.length - 1);
        var nodes = [];

        for (var li = 0; li < layers.length; li++) {
            var count = layers[li];
            var layerNodes = [];
            var spacing = (H - padY * 2) / (count - 1 || 1);
            for (var ni = 0; ni < count; ni++) {
                layerNodes.push({
                    x: padX + li * lw,
                    y: padY + ni * spacing + (count === 1 ? (H - padY * 2) / 2 : 0)
                });
            }
            nodes.push(layerNodes);
        }

        // Draw connections
        for (var li = 0; li < nodes.length - 1; li++) {
            for (var ai = 0; ai < nodes[li].length; ai++) {
                var a = nodes[li][ai];
                for (var bi = 0; bi < nodes[li + 1].length; bi++) {
                    var b = nodes[li + 1][bi];
                    var signal = (Math.sin(t * 2 + a.x * 0.01 + b.y * 0.01) + 1) / 2;
                    ctx.beginPath();
                    ctx.moveTo(a.x, a.y);
                    ctx.lineTo(b.x, b.y);
                    ctx.strokeStyle = 'rgba(99,102,241,' + (0.04 + signal * 0.1) + ')';
                    ctx.lineWidth = 0.5 + signal * 0.5;
                    ctx.stroke();
                }
            }
        }

        // Draw nodes
        for (var li = 0; li < nodes.length; li++) {
            for (var ni = 0; ni < nodes[li].length; ni++) {
                var n = nodes[li][ni];
                var pulse = (Math.sin(t * 3 + n.x * 0.02 + n.y * 0.02) + 1) / 2;
                var r = 3 + pulse * 3;
                ctx.beginPath();
                ctx.arc(n.x, n.y, r, 0, 6.2832);
                ctx.fillStyle = 'rgba(99,102,241,' + (0.25 + pulse * 0.45) + ')';
                ctx.fill();
                ctx.beginPath();
                ctx.arc(n.x, n.y, r + 4, 0, 6.2832);
                ctx.fillStyle = 'rgba(99,102,241,' + (pulse * 0.08) + ')';
                ctx.fill();
            }
        }

        requestAnimationFrame(draw);
    }
    draw();
})();

/* ═══════════════════════════════════════════
   SCROLL REVEALS & NAV
   ═══════════════════════════════════════════ */
var observer = new IntersectionObserver(function(entries) {
    entries.forEach(function(e) {
        if (e.isIntersecting) {
            e.target.classList.add('visible');
            observer.unobserve(e.target);
        }
    });
}, { threshold: 0.08, rootMargin: '0px 0px -30px 0px' });

document.querySelectorAll('.reveal').forEach(function(el) { observer.observe(el); });

var navEl = document.getElementById('nav');
window.addEventListener('scroll', function() {
    navEl.classList.toggle('scrolled', window.scrollY > 50);
}, { passive: true });

/* Mobile menu */
var hamburgerBtn = document.getElementById('hamburgerBtn');
var mobileMenu = document.getElementById('mobileMenu');
hamburgerBtn.addEventListener('click', function() {
    mobileMenu.classList.toggle('open');
});
mobileMenu.querySelectorAll('a').forEach(function(a) {
    a.addEventListener('click', function() { mobileMenu.classList.remove('open'); });
});

/* Render projects */
renderProjects();
</script>
</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>SmilyAI Chat</title>
    <meta name="description" content="Chat with SmilyAI's latest language models. Free, no sign-up required.">
    <meta name="theme-color" content="#09090b">
    <meta property="og:title" content="SmilyAI Chat">
    <meta property="og:description" content="Chat with cutting-edge AI models from SmilyAI.">
    <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>✦</text></svg>">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #6366f1;
            --primary-hover: #818cf8;
            --primary-dim: rgba(99,102,241,0.10);
            --primary-glow: rgba(99,102,241,0.25);
            --bg: #09090b;
            --bg-sidebar: #0a0a0e;
            --bg-input: #141418;
            --bg-input-focus: #18181d;
            --bg-msg-ai: #0e0e12;
            --bg-hover: #161619;
            --bg-hover-strong: #1c1c21;
            --text: #f4f4f5;
            --text-muted: #a1a1aa;
            --text-dim: #71717a;
            --text-faint: #52525b;
            --border: #1e1e24;
            --border-light: #2a2a32;
            --border-focus: #3f3f46;
            --think-bg: #0c0c18;
            --think-border: #1e1e3a;
            --danger: #ef4444;
            --success: #22c55e;
            --warning: #f59e0b;
            --sidebar-w: 270px;
            --input-max: 768px;
            --topbar-h: 52px;
            --radius: 12px;
            --radius-sm: 8px;
        }

        *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }
        html, body { height: 100%; overflow: hidden; }
        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
            background: var(--bg); color: var(--text);
            -webkit-font-smoothing: antialiased;
            -moz-osx-font-smoothing: grayscale;
        }
        button { font-family: inherit; cursor: pointer; }
        ::selection { background: var(--primary); color: white; }
        ::-webkit-scrollbar { width: 4px; }
        ::-webkit-scrollbar-track { background: transparent; }
        ::-webkit-scrollbar-thumb { background: var(--border); border-radius: 10px; }
        ::-webkit-scrollbar-thumb:hover { background: var(--border-light); }

        /* ═══════ LAYOUT ═══════ */
        .app { display: flex; height: 100vh; height: 100dvh; }

        /* ═══════ SIDEBAR ═══════ */
        .sidebar {
            width: var(--sidebar-w); min-width: var(--sidebar-w);
            background: var(--bg-sidebar); border-right: 1px solid var(--border);
            display: flex; flex-direction: column; height: 100%;
            transition: transform 0.3s cubic-bezier(0.16, 1, 0.3, 1);
            z-index: 50;
        }
        .sidebar-header {
            padding: 0.85rem 0.85rem; border-bottom: 1px solid var(--border);
            display: flex; align-items: center; justify-content: space-between;
            flex-shrink: 0;
        }
        .sidebar-logo {
            font-size: 0.88rem; font-weight: 700;
            display: flex; align-items: center; gap: 0.5rem;
            text-decoration: none; color: var(--text);
        }
        .sidebar-logo .dot {
            width: 8px; height: 8px; border-radius: 50%;
            background: var(--primary);
            box-shadow: 0 0 8px var(--primary-glow);
        }
        .new-chat-btn {
            height: 32px; padding: 0 0.75rem; border-radius: var(--radius-sm);
            border: 1px solid var(--border);
            background: transparent; color: var(--text-muted); font-size: 0.75rem;
            display: flex; align-items: center; gap: 0.35rem; transition: all 0.15s;
            font-weight: 500; font-family: inherit;
        }
        .new-chat-btn:hover { background: var(--bg-hover); color: var(--text); border-color: var(--border-light); }
        .new-chat-btn svg { width: 13px; height: 13px; }

        .sidebar-section-label {
            padding: 0.85rem 0.85rem 0.35rem;
            font-size: 0.65rem; font-weight: 600; text-transform: uppercase;
            letter-spacing: 0.06em; color: var(--text-faint);
        }
        .sidebar-conversations { flex: 1; overflow-y: auto; padding: 0.25rem 0.5rem; }
        .conv-item {
            padding: 0.55rem 0.6rem; border-radius: var(--radius-sm); font-size: 0.8rem;
            color: var(--text-muted); cursor: pointer; transition: all 0.1s;
            white-space: nowrap; overflow: hidden; text-overflow: ellipsis;
            margin-bottom: 1px; display: flex; align-items: center; gap: 0.5rem;
            position: relative;
        }
        .conv-item:hover { background: var(--bg-hover); color: var(--text); }
        .conv-item.active { background: var(--bg-hover-strong); color: var(--text); }
        .conv-item .conv-icon { opacity: 0.3; font-size: 0.65rem; flex-shrink: 0; }
        .conv-item .conv-title { flex: 1; overflow: hidden; text-overflow: ellipsis; }
        .conv-item .conv-delete {
            opacity: 0; width: 20px; height: 20px; border-radius: 5px; border: none;
            background: transparent; color: var(--text-dim);
            display: flex; align-items: center; justify-content: center;
            flex-shrink: 0; transition: all 0.1s; font-size: 0.6rem;
        }
        .conv-item:hover .conv-delete { opacity: 0.7; }
        .conv-item .conv-delete:hover { opacity: 1; background: rgba(239,68,68,0.12); color: var(--danger); }

        .sidebar-footer {
            padding: 0.6rem 0.75rem; border-top: 1px solid var(--border); flex-shrink: 0;
        }
        .sidebar-footer a {
            display: flex; align-items: center; gap: 0.5rem;
            font-size: 0.78rem; color: var(--text-faint); text-decoration: none;
            padding: 0.45rem 0.4rem; border-radius: var(--radius-sm); transition: all 0.12s;
        }
        .sidebar-footer a:hover { color: var(--text-muted); background: var(--bg-hover); }

        /* ═══════ MAIN ═══════ */
        .main { flex: 1; display: flex; flex-direction: column; min-width: 0; position: relative; }

        /* Top bar */
        .topbar {
            height: var(--topbar-h); border-bottom: 1px solid var(--border);
            display: flex; align-items: center; padding: 0 0.85rem;
            gap: 0.5rem; flex-shrink: 0; background: var(--bg);
            position: relative; z-index: 10;
        }
        .menu-btn {
            display: none; width: 34px; height: 34px; border-radius: var(--radius-sm); border: none;
            background: transparent; color: var(--text-muted);
            align-items: center; justify-content: center; font-size: 1.1rem;
            transition: all 0.12s;
        }
        .menu-btn:hover { color: var(--text); background: var(--bg-hover); }

        /* Model selector */
        .model-select { position: relative; }
        .model-select-btn {
            display: flex; align-items: center; gap: 0.4rem;
            padding: 0.35rem 0.65rem; border-radius: var(--radius-sm);
            border: 1px solid transparent;
            background: transparent; color: var(--text); cursor: pointer;
            font-size: 0.85rem; font-weight: 600; font-family: inherit; transition: all 0.12s;
        }
        .model-select-btn:hover { background: var(--bg-hover); }
        .model-select-btn .chevron {
            font-size: 0.5rem; color: var(--text-dim); transition: transform 0.2s; margin-left: 0.1rem;
        }
        .model-select-btn.open .chevron { transform: rotate(180deg); }
        .model-version { font-size: 0.65rem; color: var(--text-dim); font-weight: 400; }

        .model-dropdown {
            position: absolute; top: calc(100% + 4px); left: 0; min-width: 320px;
            background: #111116; border: 1px solid var(--border-light); border-radius: var(--radius);
            padding: 0.35rem; z-index: 60; display: none;
            box-shadow: 0 20px 60px rgba(0,0,0,0.55), 0 0 0 1px rgba(255,255,255,0.03);
        }
        .model-dropdown.show { display: block; animation: dropIn 0.15s ease; }
        @keyframes dropIn {
            from { opacity: 0; transform: translateY(-6px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .model-option {
            padding: 0.6rem 0.7rem; border-radius: var(--radius-sm); cursor: pointer;
            transition: all 0.08s;
        }
        .model-option:hover { background: var(--bg-hover-strong); }
        .model-option.selected { background: var(--primary-dim); }
        .model-option-name {
            font-size: 0.83rem; font-weight: 600; margin-bottom: 2px;
            display: flex; align-items: center; gap: 0.45rem;
        }
        .model-option-sub {
            font-size: 0.67rem; color: var(--text-faint);
            font-family: 'JetBrains Mono', monospace;
        }
        .badge {
            font-size: 0.56rem; padding: 0.08rem 0.35rem; border-radius: 4px;
            font-weight: 600; letter-spacing: 0.02em; text-transform: uppercase;
        }
        .badge-think { background: var(--primary-dim); color: var(--primary); }

        .topbar-spacer { flex: 1; }

        .topbar-actions { display: flex; align-items: center; gap: 0.35rem; }

        .topbar-btn {
            height: 32px; padding: 0 0.6rem; border-radius: var(--radius-sm);
            border: 1px solid var(--border); background: transparent;
            color: var(--text-dim); font-size: 0.75rem; font-weight: 500;
            font-family: inherit; display: flex; align-items: center; gap: 0.35rem;
            transition: all 0.12s;
        }
        .topbar-btn:hover { color: var(--text-muted); background: var(--bg-hover); border-color: var(--border-light); }
        .topbar-btn svg { width: 13px; height: 13px; }

        /* ═══════ MESSAGES ═══════ */
        .messages { flex: 1; overflow-y: auto; padding: 1rem 1rem 0; scroll-behavior: smooth; }
        .messages-inner { max-width: var(--input-max); margin: 0 auto; }

        /* Welcome */
        .welcome {
            display: flex; flex-direction: column; align-items: center; justify-content: center;
            min-height: 60vh; text-align: center; padding: 2rem;
            animation: welcomeFade 0.5s ease;
        }
        @keyframes welcomeFade {
            from { opacity: 0; transform: translateY(12px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .welcome-logo {
            width: 56px; height: 56px; border-radius: 16px;
            background: linear-gradient(135deg, var(--primary), #06b6d4);
            display: flex; align-items: center; justify-content: center;
            font-size: 1.4rem; margin-bottom: 1.5rem; color: white; font-weight: 800;
            box-shadow: 0 8px 32px rgba(99,102,241,0.2);
        }
        .welcome h2 { font-size: 1.4rem; font-weight: 700; margin-bottom: 0.35rem; letter-spacing: -0.01em; }
        .welcome p { color: var(--text-muted); font-size: 0.88rem; max-width: 420px; line-height: 1.65; }
        .welcome-grid {
            display: grid; grid-template-columns: 1fr 1fr; gap: 0.5rem;
            margin-top: 1.75rem; max-width: 440px; width: 100%;
        }
        .welcome-chip {
            padding: 0.75rem 0.85rem; border-radius: var(--radius); border: 1px solid var(--border);
            background: transparent; color: var(--text-muted); font-size: 0.8rem;
            cursor: pointer; font-family: inherit; transition: all 0.15s;
            text-align: left; line-height: 1.4;
        }
        .welcome-chip:hover { background: var(--bg-hover); border-color: var(--border-light); color: var(--text); }
        .welcome-chip .chip-icon { font-size: 1rem; margin-bottom: 0.25rem; display: block; }

        /* Message */
        .message {
            display: flex; gap: 0.85rem; margin-bottom: 0.5rem;
            padding: 1.25rem 0; animation: msgIn 0.25s ease;
        }
        @keyframes msgIn {
            from { opacity: 0; transform: translateY(6px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .msg-ai { background: transparent; }
        .msg-ai + .msg-ai { margin-top: -0.5rem; }
        .message-avatar {
            width: 28px; height: 28px; border-radius: 50%; flex-shrink: 0;
            display: flex; align-items: center; justify-content: center;
            font-size: 0.65rem; font-weight: 700; margin-top: 1px;
        }
        .msg-user .message-avatar {
            background: linear-gradient(135deg, #6366f1, #818cf8); color: white;
        }
        .msg-ai .message-avatar {
            background: linear-gradient(135deg, #141420, #1a1a2e);
            border: 1px solid var(--border-light); color: var(--primary); font-size: 0.7rem;
        }
        .message-body { flex: 1; min-width: 0; }
        .message-header {
            display: flex; align-items: center; gap: 0.5rem; margin-bottom: 0.3rem;
        }
        .message-role { font-size: 0.75rem; font-weight: 600; color: var(--text-muted); }
        .message-time { font-size: 0.62rem; color: var(--text-faint); }
        .message-content {
            font-size: 0.9rem; line-height: 1.8; color: var(--text);
            word-wrap: break-word; overflow-wrap: break-word;
        }
        .message-content p { margin-bottom: 0.6rem; }
        .message-content p:last-child { margin-bottom: 0; }
        .message-content code {
            background: rgba(255,255,255,0.06); padding: 0.12rem 0.4rem; border-radius: 5px;
            font-family: 'JetBrains Mono', monospace; font-size: 0.82em;
            border: 1px solid rgba(255,255,255,0.04);
        }
        .message-content pre {
            background: #0a0a10; border: 1px solid var(--border); border-radius: var(--radius);
            margin: 0.75rem 0; overflow: hidden; position: relative;
        }
        .pre-header {
            display: flex; align-items: center; justify-content: space-between;
            padding: 0.45rem 0.75rem; background: rgba(255,255,255,0.02);
            border-bottom: 1px solid var(--border); font-size: 0.68rem; color: var(--text-faint);
            font-family: 'JetBrains Mono', monospace;
        }
        .message-content pre code {
            display: block; background: none; padding: 1rem; font-size: 0.78rem;
            line-height: 1.65; border-radius: 0; overflow-x: auto; border: none;
        }
        .copy-btn {
            padding: 0.2rem 0.45rem; border-radius: 5px; border: none;
            background: transparent; color: var(--text-dim); cursor: pointer;
            font-size: 0.65rem; font-family: inherit; font-weight: 500;
            transition: all 0.12s; display: flex; align-items: center; gap: 0.25rem;
        }
        .copy-btn:hover { color: var(--text-muted); background: rgba(255,255,255,0.05); }
        .message-content ul, .message-content ol { margin: 0.5rem 0 0.75rem 1.25rem; }
        .message-content li { margin-bottom: 0.3rem; }
        .message-content strong { font-weight: 600; }
        .message-content em { font-style: italic; color: var(--text-muted); }
        .message-content blockquote {
            border-left: 3px solid var(--primary-dim); padding: 0.5rem 1rem;
            margin: 0.5rem 0; color: var(--text-muted); font-style: italic;
            background: rgba(99,102,241,0.03); border-radius: 0 var(--radius-sm) var(--radius-sm) 0;
        }
        .message-content h1, .message-content h2, .message-content h3 {
            font-weight: 700; margin: 1rem 0 0.5rem; letter-spacing: -0.01em;
        }
        .message-content h1 { font-size: 1.25em; }
        .message-content h2 { font-size: 1.12em; }
        .message-content h3 { font-size: 1.02em; }
        .message-content hr { border: none; border-top: 1px solid var(--border); margin: 1rem 0; }

        /* Message actions */
        .message-actions {
            display: flex; gap: 0.15rem; margin-top: 0.5rem; opacity: 0;
            transition: opacity 0.15s;
        }
        .message:hover .message-actions { opacity: 1; }
        .msg-action-btn {
            padding: 0.25rem 0.45rem; border-radius: 5px; border: none;
            background: transparent; color: var(--text-faint); font-size: 0.7rem;
            font-family: inherit; display: flex; align-items: center; gap: 0.25rem;
            transition: all 0.1s;
        }
        .msg-action-btn:hover { color: var(--text-muted); background: var(--bg-hover); }

        /* Think block */
        .think-block {
            margin-bottom: 0.75rem; border: 1px solid var(--think-border);
            border-radius: var(--radius); background: var(--think-bg); overflow: hidden;
        }
        .think-header {
            padding: 0.5rem 0.75rem; display: flex; align-items: center; gap: 0.4rem;
            cursor: pointer; font-size: 0.72rem; color: #818cf8; font-weight: 600;
            user-select: none; transition: background 0.1s;
        }
        .think-header:hover { background: rgba(99,102,241,0.04); }
        .think-header .arrow { transition: transform 0.2s; font-size: 0.5rem; }
        .think-header.collapsed .arrow { transform: rotate(-90deg); }
        .think-content {
            padding: 0 0.75rem 0.75rem; font-size: 0.8rem; color: var(--text-dim);
            line-height: 1.7; font-style: italic; max-height: 300px; overflow-y: auto;
        }
        .think-content.collapsed { display: none; }

        /* Typing indicator */
        .typing-dots { display: inline-flex; gap: 3px; align-items: center; margin-left: 2px; vertical-align: middle; }
        .typing-dots span {
            width: 5px; height: 5px; border-radius: 50%; background: var(--primary);
            animation: dotBounce 1.4s ease-in-out infinite;
        }
        .typing-dots span:nth-child(2) { animation-delay: 0.2s; }
        .typing-dots span:nth-child(3) { animation-delay: 0.4s; }
        @keyframes dotBounce {
            0%, 80%, 100% { opacity: 0.3; transform: scale(0.8); }
            40% { opacity: 1; transform: scale(1); }
        }

        /* Cursor */
        .typing-cursor::after {
            content: ''; display: inline-block; width: 2px; height: 1em;
            background: var(--primary); margin-left: 2px; vertical-align: text-bottom;
            animation: blink 0.65s step-end infinite;
        }
        @keyframes blink { 0%, 100% { opacity: 1; } 50% { opacity: 0; } }

        /* Error */
        .msg-error {
            display: flex; align-items: flex-start; gap: 0.5rem;
            padding: 0.75rem 1rem; border-radius: var(--radius);
            background: rgba(239,68,68,0.06); border: 1px solid rgba(239,68,68,0.15);
            color: #fca5a5; font-size: 0.84rem; margin-bottom: 0.75rem;
        }
        .msg-error .err-icon { flex-shrink: 0; margin-top: 1px; }
        .msg-error .err-text { flex: 1; line-height: 1.5; }
        .retry-btn {
            margin-left: auto; padding: 0.3rem 0.65rem; border-radius: 6px;
            border: 1px solid rgba(239,68,68,0.2); background: transparent;
            color: #fca5a5; cursor: pointer; font-size: 0.72rem; font-family: inherit;
            font-weight: 500; white-space: nowrap; transition: all 0.12s; flex-shrink: 0;
        }
        .retry-btn:hover { background: rgba(239,68,68,0.08); }

        /* Cold start */
        .cold-start-notice {
            display: flex; align-items: flex-start; gap: 0.75rem;
            padding: 0.85rem 1.1rem; border-radius: var(--radius);
            background: rgba(99, 102, 241, 0.05); border: 1px solid rgba(99, 102, 241, 0.12);
            color: #c7d2fe; font-size: 0.84rem; margin-bottom: 1rem;
            animation: fadeSlideIn 0.4s ease; line-height: 1.6;
        }
        .cold-start-notice .cs-emoji { font-size: 1.15rem; flex-shrink: 0; margin-top: 1px; }
        .cold-start-notice .cs-dots::after {
            content: ''; animation: dotPulse 1.5s steps(4, end) infinite;
        }
        @keyframes fadeSlideIn {
            from { opacity: 0; transform: translateY(8px); }
            to { opacity: 1; transform: translateY(0); }
        }
        @keyframes dotPulse {
            0% { content: ''; } 25% { content: '.'; } 50% { content: '..'; } 75% { content: '...'; }
        }

        /* ═══════ INPUT AREA ═══════ */
        .input-area { padding: 0 1rem 0.85rem; flex-shrink: 0; }
        .input-inner { max-width: var(--input-max); margin: 0 auto; }
        .input-box {
            display: flex; flex-direction: column;
            background: var(--bg-input); border: 1px solid var(--border);
            border-radius: 16px; transition: all 0.2s;
            overflow: hidden;
        }
        .input-box:focus-within {
            border-color: var(--border-focus);
            background: var(--bg-input-focus);
            box-shadow: 0 0 0 1px rgba(99,102,241,0.08);
        }
        .input-main {
            display: flex; align-items: flex-end; gap: 0; padding: 0.35rem 0.5rem 0.35rem 0;
        }
        .input-main textarea {
            flex: 1; background: none; border: none; outline: none; resize: none;
            color: var(--text); font-family: inherit; font-size: 0.9rem; line-height: 1.5;
            padding: 0.45rem 0 0.45rem 1rem; max-height: 180px; min-height: 24px;
        }
        .input-main textarea::placeholder { color: var(--text-faint); }
        .send-btn {
            width: 34px; height: 34px; border-radius: 10px; border: none;
            background: var(--primary); color: white; cursor: pointer;
            display: flex; align-items: center; justify-content: center;
            transition: all 0.15s; flex-shrink: 0;
        }
        .send-btn:hover { background: var(--primary-hover); transform: scale(1.03); }
        .send-btn:disabled { opacity: 0.2; cursor: not-allowed; transform: none; }
        .send-btn svg { width: 15px; height: 15px; }
        .stop-btn {
            width: 34px; height: 34px; border-radius: 10px;
            border: 1px solid var(--border-light); background: var(--bg-hover);
            color: var(--text); cursor: pointer;
            display: flex; align-items: center; justify-content: center;
            transition: all 0.12s; flex-shrink: 0;
        }
        .stop-btn:hover { background: var(--border); }

        /* Input toolbar */
        .input-toolbar {
            display: flex; align-items: center; padding: 0.15rem 0.5rem 0.35rem 0.65rem;
            gap: 0.25rem;
        }
        .toolbar-btn {
            height: 26px; padding: 0 0.5rem; border-radius: 6px;
            border: 1px solid transparent; background: transparent;
            color: var(--text-faint); font-size: 0.7rem; font-weight: 500;
            font-family: inherit; display: flex; align-items: center; gap: 0.3rem;
            transition: all 0.12s; user-select: none;
        }
        .toolbar-btn:hover { color: var(--text-dim); background: rgba(255,255,255,0.03); }
        .toolbar-btn svg { width: 12px; height: 12px; }

        /* Think toggle - in input bar */
        .think-pill {
            height: 26px; padding: 0 0.55rem; border-radius: 6px;
            border: 1px solid var(--border); background: transparent;
            color: var(--text-dim); font-size: 0.7rem; font-weight: 500;
            font-family: inherit; display: none; align-items: center; gap: 0.3rem;
            transition: all 0.15s; cursor: pointer; user-select: none;
        }
        .think-pill.visible { display: flex; }
        .think-pill:hover { background: rgba(255,255,255,0.03); color: var(--text-muted); border-color: var(--border-light); }
        .think-pill.active {
            border-color: rgba(99,102,241,0.35); background: rgba(99,102,241,0.08);
            color: var(--primary);
        }
        .think-pill .pill-dot {
            width: 6px; height: 6px; border-radius: 50%;
            background: var(--text-faint); transition: all 0.15s;
        }
        .think-pill.active .pill-dot {
            background: var(--primary);
            box-shadow: 0 0 6px var(--primary-glow);
        }

        .toolbar-spacer { flex: 1; }

        .char-count {
            font-size: 0.62rem; color: var(--text-faint); font-variant-numeric: tabular-nums;
            margin-right: 0.25rem;
        }

        .input-hint {
            text-align: center; font-size: 0.65rem; color: var(--text-faint);
            margin-top: 0.45rem; letter-spacing: 0.01em;
        }
        .input-hint a { color: var(--text-dim); text-decoration: none; }
        .input-hint a:hover { color: var(--text-muted); }

        /* ═══════ MOBILE ═══════ */
        .sidebar-overlay {
            display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.6);
            z-index: 49; backdrop-filter: blur(4px); -webkit-backdrop-filter: blur(4px);
        }
        .sidebar-overlay.show { display: block; }

        @media (max-width: 768px) {
            .sidebar {
                position: fixed; left: 0; top: 0; bottom: 0;
                transform: translateX(-100%);
            }
            .sidebar.open { transform: translateX(0); }
            .menu-btn { display: flex; }
            .model-dropdown { min-width: 260px; left: -2.5rem; }
            .welcome-grid { grid-template-columns: 1fr; }
        }

        @media (max-width: 480px) {
            .topbar { padding: 0 0.55rem; gap: 0.35rem; }
            .model-select-btn { padding: 0.3rem 0.45rem; font-size: 0.8rem; }
            .messages { padding: 0.75rem 0.5rem 0; }
            .input-area { padding: 0 0.5rem 0.65rem; }
            .input-box { border-radius: 14px; }
            .message { gap: 0.6rem; }
        }
    </style>
</head>
<body>
<div class="app">
    <div class="sidebar-overlay" id="sidebarOverlay"></div>

    <!-- SIDEBAR -->
    <aside class="sidebar" id="sidebar">
        <div class="sidebar-header">
            <a href="https://smilyai.org" class="sidebar-logo" rel="noopener noreferrer">
                <span class="dot"></span> SmilyAI
            </a>
            <button class="new-chat-btn" id="newChatBtn" title="New chat" aria-label="New chat">
                <svg fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 5v14M5 12h14"/></svg>
                New
            </button>
        </div>
        <div class="sidebar-section-label">Conversations</div>
        <div class="sidebar-conversations" id="convList"></div>
        <div class="sidebar-footer">
            <a href="https://smilyai.org" rel="noopener noreferrer">
                <svg width="13" height="13" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-4 0h4"/></svg>
                Back to smilyai.org
            </a>
        </div>
    </aside>

    <!-- MAIN -->
    <main class="main">
        <div class="topbar">
            <button class="menu-btn" id="menuBtn" aria-label="Open sidebar">
                <svg width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M3 12h18M3 6h18M3 18h18"/></svg>
            </button>
            <div class="model-select" id="modelSelect">
                <button class="model-select-btn" id="modelBtn" aria-haspopup="listbox">
                    <span id="modelBtnLabel">Model</span>
                    <span class="chevron">▼</span>
                </button>
                <div class="model-dropdown" id="modelDropdown" role="listbox"></div>
            </div>
            <div class="topbar-spacer"></div>
            <div class="topbar-actions">
                <button class="topbar-btn" id="clearBtn" title="Clear conversation">
                    <svg fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"/></svg>
                    Clear
                </button>
            </div>
        </div>

        <div class="messages" id="messages">
            <div class="messages-inner" id="messagesInner"></div>
        </div>

        <div class="input-area">
            <div class="input-inner">
                <div class="input-box" id="inputBox">
                    <div class="input-main">
                        <textarea id="input" rows="1" placeholder="Message SmilyAI..." autocomplete="off"></textarea>
                        <button class="send-btn" id="sendBtn" aria-label="Send message">
                            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
                        </button>
                    </div>
                    <div class="input-toolbar">
                        <button class="think-pill" id="thinkPill" aria-label="Toggle thinking mode" title="Enable deep thinking">
                            <span class="pill-dot"></span>
                            <span>Think</span>
                        </button>
                        <div class="toolbar-spacer"></div>
                        <span class="char-count" id="charCount"></span>
                    </div>
                </div>
                <div class="input-hint">
                    <a href="https://smilyai.org" rel="noopener noreferrer">SmilyAI</a> can make mistakes. Verify important information.
                </div>
            </div>
        </div>
    </main>
</div>

<script>
/* ═══════════════════════════════════════════════════════════════
   ██  MODEL LIST — EDIT HERE TO ADD / REMOVE MODELS  ██
   ═══════════════════════════════════════════════════════════════ */
var MODELS = [
    {
        name: "SmilyAI Nova 2",
        version: "v2.0",
        internalName: "smilyai-nova-2.0",
        apiUrl: "https://smilyai-labs-sam-chat-speed.hf.space/v1/chat/completions",
        supportsThink: true
    },
    {
        name: "SmilyAI Nova Mini",
        version: "v1.5",
        internalName: "smilyai-nova-mini-1.5",
        apiUrl: "https://smilyai-labs-sam-chat-speed.hf.space/v1/chat/completions",
        supportsThink: false
    }
];

var GEN_CONFIG = { temperature: 0.7, max_tokens: 4096, top_p: 0.95, stream: true };

var SYSTEM_PROMPT = "You are SmilyAI's top model Nova 2, a helpful, harmless, and honest AI assistant created by the SmilyAI research lab.";

var WELCOME_PROMPTS = [
    { icon: "✨", text: "Explain quantum computing in simple terms" },
    { icon: "💻", text: "Write a Python function to sort a list" },
    { icon: "📝", text: "Help me write a professional email" },
    { icon: "🧠", text: "What's the difference between AI and ML?" }
];

/* ═══════════════════════════════════════════════════════
   STATE
   ═══════════════════════════════════════════════════════ */
var selectedModelIdx = 0;
var thinkEnabled = false;
var conversations = [];
var activeConvId = null;
var isGenerating = false;
var abortController = null;
var coldStartTimer = null;
var firstChunkReceived = false;
var STORAGE_KEY = 'smilyai_chat_data';

/* ═══════ STORAGE ═══════ */
function saveToStorage() {
    try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify({
            conversations: conversations,
            activeConvId: activeConvId,
            selectedModelIdx: selectedModelIdx
        }));
    } catch (e) {}
}

function loadFromStorage() {
    try {
        var raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return false;
        var data = JSON.parse(raw);
        if (data.conversations && data.conversations.length > 0) {
            conversations = data.conversations;
            activeConvId = data.activeConvId || conversations[0].id;
            if (typeof data.selectedModelIdx === 'number' && data.selectedModelIdx < MODELS.length) {
                selectedModelIdx = data.selectedModelIdx;
            }
            // Clean orphaned empty assistant messages
            conversations.forEach(function(c) {
                var msgs = c.messages;
                if (msgs.length > 0) {
                    var last = msgs[msgs.length - 1];
                    if (last.role === 'assistant' && !last.content && !last.thinking && !last.error) {
                        msgs.pop();
                    }
                }
            });
            return true;
        }
    } catch (e) {}
    return false;
}

/* ═══════ COLD START ═══════ */
function showColdStartNotice() {
    if (document.querySelector('.cold-start-notice')) return;
    var inner = document.getElementById('messagesInner');
    if (!inner) return;
    var notice = document.createElement('div');
    notice.className = 'cold-start-notice';
    notice.innerHTML =
        '<span class="cs-emoji">☕</span>' +
        '<span>Hang tight! Our servers are waking up from a cozy nap. ' +
        'This usually takes a few seconds — thanks for your patience<span class="cs-dots"></span></span>';
    inner.appendChild(notice);
    scrollToBottom();
}

function clearColdStart() {
    if (coldStartTimer) { clearTimeout(coldStartTimer); coldStartTimer = null; }
    var el = document.querySelector('.cold-start-notice');
    if (el) el.remove();
}

/* ═══════ UTILS ═══════ */
function escapeHtml(str) {
    if (!str) return '';
    var d = document.createElement('div');
    d.textContent = str;
    return d.innerHTML;
}

function scrollToBottom() {
    var el = document.getElementById('messages');
    requestAnimationFrame(function() { el.scrollTop = el.scrollHeight; });
}

function autoResize(el) {
    el.style.height = 'auto';
    el.style.height = Math.min(el.scrollHeight, 180) + 'px';
}

function getActiveConv() {
    for (var i = 0; i < conversations.length; i++) {
        if (conversations[i].id === activeConvId) return conversations[i];
    }
    return null;
}

function getTimeStr() {
    var now = new Date();
    return now.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
}

/* ═══════ MARKDOWN ═══════ */
function formatText(text) {
    if (!text) return '';
    var escaped = escapeHtml(text);

    var codeBlocks = [];
    escaped = escaped.replace(/```(\w*)\n([\s\S]*?)```/g, function(m, lang, code) {
        var idx = codeBlocks.length;
        var langLabel = lang || 'code';
        codeBlocks.push(
            '<pre><div class="pre-header"><span>' + escapeHtml(langLabel) + '</span>' +
            '<button class="copy-btn" data-copy="block">Copy</button></div>' +
            '<code>' + code + '</code></pre>'
        );
        return '\x00CB_' + idx + '\x00';
    });

    var inlineCodes = [];
    escaped = escaped.replace(/`([^`\n]+)`/g, function(m, code) {
        var idx = inlineCodes.length;
        inlineCodes.push('<code>' + code + '</code>');
        return '\x00IC_' + idx + '\x00';
    });

    escaped = escaped.replace(/^### (.+)$/gm, '<h3>$1</h3>');
    escaped = escaped.replace(/^## (.+)$/gm, '<h2>$1</h2>');
    escaped = escaped.replace(/^# (.+)$/gm, '<h1>$1</h1>');
    escaped = escaped.replace(/^---$/gm, '<hr>');
    escaped = escaped.replace(/^&gt; (.+)$/gm, '<blockquote>$1</blockquote>');
    escaped = escaped.replace(/\*\*\*([^*]+)\*\*\*/g, '<strong><em>$1</em></strong>');
    escaped = escaped.replace(/\*\*([^*]+)\*\*/g, '<strong>$1</strong>');
    escaped = escaped.replace(/\*([^*]+)\*/g, '<em>$1</em>');
    escaped = escaped.replace(/^[*-] (.+)$/gm, '<li>$1</li>');
    escaped = escaped.replace(/((?:<li>.*<\/li>\n?)+)/g, '<ul>$1</ul>');
    escaped = escaped.replace(/^\d+\. (.+)$/gm, '<li>$1</li>');

    var parts = escaped.split('\n\n');
    escaped = parts.map(function(p) {
        p = p.trim();
        if (!p) return '';
        if (p.match(/^<(h[1-6]|ul|ol|li|pre|blockquote|hr|div)/)) return p;
        if (p.indexOf('\x00CB_') !== -1) return p;
        return '<p>' + p + '</p>';
    }).join('');

    escaped = escaped.replace(/\n/g, '<br>');

    for (var i = 0; i < codeBlocks.length; i++) {
        escaped = escaped.replace('\x00CB_' + i + '\x00', codeBlocks[i]);
    }
    for (var i = 0; i < inlineCodes.length; i++) {
        escaped = escaped.replace('\x00IC_' + i + '\x00', inlineCodes[i]);
    }

    return escaped;
}

function addCopyButtons(container) {
    if (!container) return;
    container.querySelectorAll('.copy-btn[data-copy]').forEach(function(btn) {
        if (btn._bound) return;
        btn._bound = true;
        btn.addEventListener('click', function(e) {
            e.stopPropagation();
            var pre = btn.closest('pre');
            var code = pre ? pre.querySelector('code') : null;
            if (!code) return;
            navigator.clipboard.writeText(code.textContent || code.innerText).then(function() {
                btn.textContent = 'Copied!';
                setTimeout(function() { btn.textContent = 'Copy'; }, 1500);
            }).catch(function() {
                btn.textContent = 'Failed';
                setTimeout(function() { btn.textContent = 'Copy'; }, 1500);
            });
        });
    });
}

/* ═══════ THINK PARSING ═══════ */
function parseThinking(text) {
    var m = text.match(/<think>([\s\S]*?)(<\/think>|$)/);
    var thinking = '', content = text;
    if (m) {
        thinking = m[1].trim();
        content = text.replace(/<think>[\s\S]*?(<\/think>|$)/, '').trim();
    }
    return { thinking: thinking, content: content };
}

/* ═══════ MODEL SELECTOR ═══════ */
function renderModelDropdown() {
    var dd = document.getElementById('modelDropdown');
    var html = '';
    for (var i = 0; i < MODELS.length; i++) {
        var m = MODELS[i];
        html += '<div class="model-option' + (i === selectedModelIdx ? ' selected' : '') + '" data-idx="' + i + '" role="option">' +
            '<div class="model-option-name">' + escapeHtml(m.name) +
                ' <span class="model-version">' + escapeHtml(m.version) + '</span>' +
                (m.supportsThink ? ' <span class="badge badge-think">THINKING</span>' : '') +
            '</div>' +
            '<div class="model-option-sub">' + escapeHtml(m.internalName) + '</div>' +
        '</div>';
    }
    dd.innerHTML = html;
    dd.querySelectorAll('.model-option').forEach(function(opt) {
        opt.addEventListener('click', function(e) {
            e.stopPropagation();
            selectModel(parseInt(opt.dataset.idx));
            closeDropdown();
        });
    });
}

function selectModel(idx) {
    if (idx < 0 || idx >= MODELS.length) return;
    selectedModelIdx = idx;
    var m = MODELS[idx];
    document.getElementById('modelBtnLabel').innerHTML =
        escapeHtml(m.name) + ' <span class="model-version">' + escapeHtml(m.version) + '</span>';

    var pill = document.getElementById('thinkPill');
    if (m.supportsThink) {
        pill.classList.add('visible');
    } else {
        pill.classList.remove('visible');
        thinkEnabled = false;
        pill.classList.remove('active');
    }

    document.querySelectorAll('.model-option').forEach(function(o, i) {
        o.classList.toggle('selected', i === idx);
    });
    document.title = 'SmilyAI Chat — ' + m.name;
    saveToStorage();
}

function toggleDropdown(e) {
    if (e) e.stopPropagation();
    var dd = document.getElementById('modelDropdown');
    var btn = document.getElementById('modelBtn');
    var show = !dd.classList.contains('show');
    dd.classList.toggle('show', show);
    btn.classList.toggle('open', show);
}

function closeDropdown() {
    document.getElementById('modelDropdown').classList.remove('show');
    document.getElementById('modelBtn').classList.remove('open');
}

/* ═══════ THINK TOGGLE ═══════ */
function toggleThink() {
    if (!MODELS[selectedModelIdx] || !MODELS[selectedModelIdx].supportsThink) return;
    thinkEnabled = !thinkEnabled;
    document.getElementById('thinkPill').classList.toggle('active', thinkEnabled);
}

/* ═══════ CONVERSATIONS ═══════ */
function newConversation() {
    var id = Date.now().toString(36) + Math.random().toString(36).slice(2, 6);
    conversations.unshift({ id: id, title: 'New chat', messages: [], modelIdx: selectedModelIdx, createdAt: Date.now() });
    activeConvId = id;
    saveToStorage();
    renderConvList();
    renderMessages();
    document.getElementById('input').focus();
}

function deleteConversation(id, evt) {
    if (evt) { evt.stopPropagation(); evt.preventDefault(); }
    conversations = conversations.filter(function(c) { return c.id !== id; });
    if (activeConvId === id) {
        if (conversations.length > 0) {
            activeConvId = conversations[0].id;
        } else {
            newConversation();
            return;
        }
    }
    saveToStorage();
    renderConvList();
    renderMessages();
}

function clearConversation() {
    if (isGenerating) return;
    var conv = getActiveConv();
    if (!conv || conv.messages.length === 0) return;
    conv.messages = [];
    conv.title = 'New chat';
    saveToStorage();
    renderConvList();
    renderMessages();
}

function switchConv(id) {
    if (isGenerating || id === activeConvId) return;
    activeConvId = id;
    var conv = getActiveConv();
    if (conv && typeof conv.modelIdx === 'number' && conv.modelIdx < MODELS.length) {
        selectModel(conv.modelIdx);
    }
    saveToStorage();
    renderConvList();
    renderMessages();
}

function renderConvList() {
    var list = document.getElementById('convList');
    if (conversations.length === 0) {
        list.innerHTML = '<div style="padding:1.5rem 0.75rem;text-align:center;font-size:0.75rem;color:var(--text-faint);">No conversations yet</div>';
        return;
    }
    var html = '';
    for (var i = 0; i < conversations.length; i++) {
        var c = conversations[i];
        html += '<div class="conv-item' + (c.id === activeConvId ? ' active' : '') + '" data-id="' + c.id + '">' +
            '<span class="conv-icon">💬</span>' +
            '<span class="conv-title">' + escapeHtml(c.title) + '</span>' +
            '<button class="conv-delete" data-del="' + c.id + '" title="Delete" aria-label="Delete conversation">✕</button>' +
        '</div>';
    }
    list.innerHTML = html;

    list.querySelectorAll('.conv-item').forEach(function(el) {
        el.addEventListener('click', function() {
            switchConv(el.dataset.id);
            closeSidebar();
        });
    });
    list.querySelectorAll('.conv-delete').forEach(function(btn) {
        btn.addEventListener('click', function(e) {
            deleteConversation(btn.dataset.del, e);
        });
    });
}

/* ═══════ RENDER MESSAGES ═══════ */
function renderMessages() {
    var conv = getActiveConv();
    var inner = document.getElementById('messagesInner');

    if (!conv || conv.messages.length === 0) {
        inner.innerHTML = '';
        inner.appendChild(createWelcome());
        return;
    }

    inner.innerHTML = '';
    for (var i = 0; i < conv.messages.length; i++) {
        var isLast = (i === conv.messages.length - 1);
        inner.appendChild(createMessageEl(conv.messages[i], isLast, i));
    }
    addCopyButtons(inner);
    scrollToBottom();
}

function createWelcome() {
    var div = document.createElement('div');
    div.className = 'welcome';
    var chipsHtml = WELCOME_PROMPTS.map(function(p) {
        return '<button class="welcome-chip" data-prompt="' + escapeHtml(p.text) + '">' +
            '<span class="chip-icon">' + p.icon + '</span>' +
            escapeHtml(p.text) +
        '</button>';
    }).join('');
    div.innerHTML =
        '<div class="welcome-logo">S</div>' +
        '<h2>How can I help you?</h2>' +
        '<p>Start a conversation with SmilyAI. Pick a prompt below or type your own message.</p>' +
        '<div class="welcome-grid">' + chipsHtml + '</div>';

    div.querySelectorAll('.welcome-chip').forEach(function(chip) {
        chip.addEventListener('click', function() {
            var inp = document.getElementById('input');
            inp.value = chip.dataset.prompt;
            inp.focus();
            autoResize(inp);
            updateCharCount();
        });
    });
    return div;
}

function createMessageEl(msg, isLast, msgIdx) {
    var div = document.createElement('div');
    var isUser = msg.role === 'user';
    div.className = 'message msg-' + (isUser ? 'user' : 'ai');

    var avatarLabel = isUser ? 'Y' : '✦';
    var roleLabel = isUser ? 'You' : (MODELS[selectedModelIdx] ? MODELS[selectedModelIdx].name : 'SmilyAI');
    var timeStr = msg.time || '';

    var contentHtml = '';

    if (msg.error) {
        contentHtml += '<div class="msg-error">' +
            '<span class="err-icon">⚠</span>' +
            '<span class="err-text">' + escapeHtml(msg.error) + '</span>' +
            '<button class="retry-btn" data-retry="true">Retry</button>' +
        '</div>';
    }

    if (!isUser && msg.thinking) {
        contentHtml +=
            '<div class="think-block">' +
                '<div class="think-header">' +
                    '<span class="arrow">▼</span> Thought for a moment' +
                    (isLast && isGenerating && !msg.content ? '<span class="typing-dots"><span></span><span></span><span></span></span>' : '') +
                '</div>' +
                '<div class="think-content">' + formatText(msg.thinking) + '</div>' +
            '</div>';
    }

    var cursorClass = (isLast && isGenerating && !isUser) ? ' typing-cursor' : '';
    var mainContent = formatText(msg.content);

    if (isLast && isGenerating && !isUser && !msg.content && !msg.thinking && !msg.error) {
        mainContent = '<span class="typing-dots"><span></span><span></span><span></span></span>';
        cursorClass = '';
    }

    contentHtml += '<div class="message-text' + cursorClass + '">' + mainContent + '</div>';

    // Actions for completed AI messages
    var actionsHtml = '';
    if (!isUser && !isGenerating && msg.content) {
        actionsHtml = '<div class="message-actions">' +
            '<button class="msg-action-btn" data-action="copy-msg" title="Copy message">' +
                '<svg width="12" height="12" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><rect x="9" y="9" width="13" height="13" rx="2"/><path d="M5 15H4a2 2 0 01-2-2V4a2 2 0 012-2h9a2 2 0 012 2v1"/></svg>' +
                'Copy' +
            '</button>' +
            '<button class="msg-action-btn" data-action="regen" title="Regenerate">' +
                '<svg width="12" height="12" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M1 4v6h6M23 20v-6h-6"/><path d="M20.49 9A9 9 0 005.64 5.64L1 10m22 4l-4.64 4.36A9 9 0 013.51 15"/></svg>' +
                'Regenerate' +
            '</button>' +
        '</div>';
    }

    div.innerHTML =
        '<div class="message-avatar">' + avatarLabel + '</div>' +
        '<div class="message-body">' +
            '<div class="message-header">' +
                '<span class="message-role">' + escapeHtml(roleLabel) + '</span>' +
                (timeStr ? '<span class="message-time">' + escapeHtml(timeStr) + '</span>' : '') +
            '</div>' +
            '<div class="message-content">' + contentHtml + '</div>' +
            actionsHtml +
        '</div>';

    // Think header toggle
    var th = div.querySelector('.think-header');
    if (th) {
        th.addEventListener('click', function() {
            this.classList.toggle('collapsed');
            var tc = this.nextElementSibling;
            if (tc) tc.classList.toggle('collapsed');
        });
    }

    // Retry
    var retryBtn = div.querySelector('.retry-btn');
    if (retryBtn) {
        retryBtn.addEventListener('click', function() { retryLastMessage(); });
    }

    // Copy message
    var copyMsgBtn = div.querySelector('[data-action="copy-msg"]');
    if (copyMsgBtn) {
        copyMsgBtn.addEventListener('click', function() {
            navigator.clipboard.writeText(msg.content || '').then(function() {
                copyMsgBtn.innerHTML =
                    '<svg width="12" height="12" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M20 6L9 17l-5-5"/></svg> Copied!';
                setTimeout(function() {
                    copyMsgBtn.innerHTML =
                        '<svg width="12" height="12" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><rect x="9" y="9" width="13" height="13" rx="2"/><path d="M5 15H4a2 2 0 01-2-2V4a2 2 0 012-2h9a2 2 0 012 2v1"/></svg> Copy';
                }, 1500);
            });
        });
    }

    // Regenerate
    var regenBtn = div.querySelector('[data-action="regen"]');
    if (regenBtn) {
        regenBtn.addEventListener('click', function() { retryLastMessage(); });
    }

    addCopyButtons(div);
    return div;
}

/* ═══════ SEND ═══════ */
function sendMessage() {
    var input = document.getElementById('input');
    var text = input.value.trim();
    if (!text || isGenerating) return;

    var conv = getActiveConv();
    if (!conv) return;

    if (conv.messages.length === 0) {
        conv.title = text.length > 42 ? text.slice(0, 42) + '…' : text;
        conv.modelIdx = selectedModelIdx;
        renderConvList();
    }

    conv.messages.push({ role: 'user', content: text, time: getTimeStr() });
    input.value = '';
    autoResize(input);
    updateCharCount();

    conv.messages.push({ role: 'assistant', content: '', thinking: '', error: null, time: getTimeStr() });
    saveToStorage();
    renderMessages();
    doGenerate(conv);
}

function retryLastMessage() {
    if (isGenerating) return;
    var conv = getActiveConv();
    if (!conv || conv.messages.length < 2) return;

    var last = conv.messages[conv.messages.length - 1];
    if (last.role === 'assistant') conv.messages.pop();

    conv.messages.push({ role: 'assistant', content: '', thinking: '', error: null, time: getTimeStr() });
    renderMessages();
    doGenerate(conv);
}

function doGenerate(conv) {
    isGenerating = true;
    firstChunkReceived = false;
    updateActionButton();

    var model = MODELS[selectedModelIdx];
    if (!model) {
        finishWithError(conv, 'No model selected. Please add models to the MODELS array.');
        return;
    }

    clearColdStart();
    coldStartTimer = setTimeout(showColdStartNotice, 30000);

    var apiMessages = [{ role: 'system', content: SYSTEM_PROMPT }];
    for (var i = 0; i < conv.messages.length; i++) {
        var m = conv.messages[i];
        if (m.role === 'user') {
            var content = m.content;
            var isLastUser = true;
            for (var j = i + 1; j < conv.messages.length; j++) {
                if (conv.messages[j].role === 'user') { isLastUser = false; break; }
            }
            if (isLastUser && model.supportsThink && thinkEnabled) {
                content = '/think ' + content;
            } else {
                content = '/no_think ' + content;
            }
            apiMessages.push({ role: 'user', content: content });
        } else if (m.role === 'assistant' && m.content) {
            apiMessages.push({ role: 'assistant', content: m.content });
        }
    }
    var lastApi = apiMessages[apiMessages.length - 1];
    if (lastApi && lastApi.role === 'assistant' && !lastApi.content) apiMessages.pop();

    abortController = new AbortController();
    var timeoutId = setTimeout(function() { if (abortController) abortController.abort(); }, 180000);

    fetch(model.apiUrl, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
            model: model.internalName,
            messages: apiMessages,
            temperature: GEN_CONFIG.temperature,
            max_tokens: GEN_CONFIG.max_tokens,
            top_p: GEN_CONFIG.top_p,
            stream: GEN_CONFIG.stream
        }),
        signal: abortController.signal
    }).then(function(response) {
        clearTimeout(timeoutId);
        if (!response.ok) throw new Error('API returned HTTP ' + response.status);
        if (!response.body) throw new Error('Streaming not supported by this browser.');
        return readStream(response.body, conv);
    }).catch(function(err) {
        clearTimeout(timeoutId);
        clearColdStart();
        if (err.name === 'AbortError') {
            var lastMsg = conv.messages[conv.messages.length - 1];
            if (lastMsg && !lastMsg.content && !lastMsg.thinking) {
                lastMsg.content = '[Generation stopped]';
            }
        } else {
            finishWithError(conv, err.message || 'An unknown error occurred.');
        }
    }).finally(function() {
        isGenerating = false;
        abortController = null;
        clearColdStart();
        updateActionButton();
        updateLastMessageEl(conv, true);
        saveToStorage();
    });
}

function readStream(body, conv) {
    var reader = body.getReader();
    var decoder = new TextDecoder();
    var buffer = '';
    var fullText = '';

    function pump() {
        return reader.read().then(function(result) {
            if (result.done) return;
            buffer += decoder.decode(result.value, { stream: true });
            var lines = buffer.split('\n');
            buffer = lines.pop() || '';

            for (var i = 0; i < lines.length; i++) {
                var line = lines[i].trim();
                if (!line || !line.startsWith('data:')) continue;
                var data = line.slice(5).trim();
                if (data === '[DONE]') return;

                try {
                    var json = JSON.parse(data);
                    var delta = json.choices && json.choices[0] && json.choices[0].delta;
                    if (!delta) continue;
                    var chunk = delta.content || '';
                    if (!chunk) continue;

                    if (!firstChunkReceived) {
                        firstChunkReceived = true;
                        clearColdStart();
                    }

                    fullText += chunk;
                    var parsed = parseThinking(fullText);
                    var lastMsg = conv.messages[conv.messages.length - 1];
                    if (lastMsg) {
                        lastMsg.thinking = parsed.thinking;
                        lastMsg.content = parsed.content;
                    }
                    updateLastMessageEl(conv, false);
                } catch (e) {}
            }
            return pump();
        });
    }
    return pump();
}

function finishWithError(conv, errMsg) {
    var lastMsg = conv.messages[conv.messages.length - 1];
    if (lastMsg && lastMsg.role === 'assistant') {
        lastMsg.error = errMsg;
        lastMsg.content = lastMsg.content || '';
    }
    updateLastMessageEl(conv, true);
}

/* ═══════ UPDATE LAST MSG (incremental) ═══════ */
function updateLastMessageEl(conv, removeCursor) {
    var inner = document.getElementById('messagesInner');
    var msgs = inner.querySelectorAll('.message');
    if (msgs.length === 0) { renderMessages(); return; }

    var lastEl = msgs[msgs.length - 1];
    var lastMsg = conv.messages[conv.messages.length - 1];
    if (!lastMsg) return;

    var contentEl = lastEl.querySelector('.message-content');
    if (!contentEl) return;

    var html = '';

    if (lastMsg.error) {
        html += '<div class="msg-error">' +
            '<span class="err-icon">⚠</span>' +
            '<span class="err-text">' + escapeHtml(lastMsg.error) + '</span>' +
            '<button class="retry-btn">Retry</button>' +
        '</div>';
    }

    if (lastMsg.thinking) {
        html += '<div class="think-block">' +
            '<div class="think-header">' +
                '<span class="arrow">▼</span> Thought for a moment' +
                (isGenerating && !lastMsg.content ? '<span class="typing-dots"><span></span><span></span><span></span></span>' : '') +
            '</div>' +
            '<div class="think-content">' + formatText(lastMsg.thinking) + '</div>' +
        '</div>';
    }

    var cursorClass = (isGenerating && !removeCursor) ? ' typing-cursor' : '';
    var mainContent = formatText(lastMsg.content);

    if (isGenerating && !removeCursor && !lastMsg.content && !lastMsg.thinking && !lastMsg.error) {
        mainContent = '<span class="typing-dots"><span></span><span></span><span></span></span>';
        cursorClass = '';
    }

    html += '<div class="message-text' + cursorClass + '">' + mainContent + '</div>';

    contentEl.innerHTML = html;

    // Re-attach
    var th = contentEl.querySelector('.think-header');
    if (th) {
        th.addEventListener('click', function() {
            this.classList.toggle('collapsed');
            var tc = this.nextElementSibling;
            if (tc) tc.classList.toggle('collapsed');
        });
    }
    var retryBtn = contentEl.querySelector('.retry-btn');
    if (retryBtn) {
        retryBtn.addEventListener('click', function() { retryLastMessage(); });
    }

    addCopyButtons(contentEl);
    scrollToBottom();
}

/* ═══════ ACTION BUTTON ═══════ */
function stopGeneration() {
    if (abortController) { abortController.abort(); abortController = null; }
}

function updateActionButton() {
    var container = document.querySelector('.input-main');
    var existing = container.querySelector('.send-btn, .stop-btn');
    if (!existing) return;

    var btn = document.createElement('button');
    if (isGenerating) {
        btn.className = 'stop-btn';
        btn.setAttribute('aria-label', 'Stop generation');
        btn.innerHTML = '<svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><rect x="6" y="6" width="12" height="12" rx="2"/></svg>';
        btn.addEventListener('click', stopGeneration);
    } else {
        btn.className = 'send-btn';
        btn.id = 'sendBtn';
        btn.setAttribute('aria-label', 'Send message');
        btn.innerHTML = '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M5 12h14M12 5l7 7-7 7"/></svg>';
        btn.addEventListener('click', sendMessage);
    }
    existing.replaceWith(btn);
}

/* ═══════ CHAR COUNT ═══════ */
function updateCharCount() {
    var input = document.getElementById('input');
    var count = document.getElementById('charCount');
    var len = input.value.length;
    if (len > 0) {
        count.textContent = len.toLocaleString();
        count.style.opacity = len > 3500 ? '1' : '0.5';
        count.style.color = len > 4000 ? 'var(--danger)' : '';
    } else {
        count.textContent = '';
    }
}

/* ═══════ SIDEBAR ═══════ */
function openSidebar() {
    document.getElementById('sidebar').classList.add('open');
    document.getElementById('sidebarOverlay').classList.add('show');
}
function closeSidebar() {
    document.getElementById('sidebar').classList.remove('open');
    document.getElementById('sidebarOverlay').classList.remove('show');
}

/* ═══════ INIT ═══════ */
function init() {
    if (MODELS.length === 0) {
        document.getElementById('messagesInner').innerHTML =
            '<div class="welcome"><div class="welcome-logo">!</div>' +
            '<h2>No Models Configured</h2>' +
            '<p>Add at least one model to the <code>MODELS</code> array at the top of the script section.</p></div>';
        return;
    }

    renderModelDropdown();

    var loaded = loadFromStorage();
    if (loaded) {
        selectModel(selectedModelIdx);
        renderConvList();
        renderMessages();
    } else {
        selectModel(0);
        newConversation();
    }

    var input = document.getElementById('input');
    input.addEventListener('input', function() {
        autoResize(input);
        updateCharCount();
    });
    input.addEventListener('keydown', function(e) {
        if (e.key === 'Enter' && !e.shiftKey) {
            e.preventDefault();
            sendMessage();
        }
    });

    document.getElementById('sendBtn').addEventListener('click', sendMessage);
    document.getElementById('newChatBtn').addEventListener('click', function() {
        if (!isGenerating) { newConversation(); closeSidebar(); }
    });
    document.getElementById('clearBtn').addEventListener('click', clearConversation);
    document.getElementById('modelBtn').addEventListener('click', toggleDropdown);
    document.getElementById('thinkPill').addEventListener('click', toggleThink);
    document.getElementById('menuBtn').addEventListener('click', openSidebar);
    document.getElementById('sidebarOverlay').addEventListener('click', closeSidebar);

    document.addEventListener('click', function(e) {
        if (!document.getElementById('modelSelect').contains(e.target)) closeDropdown();
    });
    document.addEventListener('keydown', function(e) {
        if (e.key === 'Escape') { closeDropdown(); closeSidebar(); }
    });

    input.focus();
}

init();
</script>
</body>
</html> import requests
import json
import base64
import os
from pathlib import Path

def encode_image(image_path):
    """Encode image to base64 string"""
    with open(image_path, "rb") as image_file:
        return base64.b64encode(image_file.read()).decode('utf-8')

def get_image_mime_type(image_path):
    """Get MIME type based on file extension"""
    ext = Path(image_path).suffix.lower()
    mime_types = {
        '.jpg': 'image/jpeg',
        '.jpeg': 'image/jpeg',
        '.png': 'image/png',
        '.gif': 'image/gif',
        '.webp': 'image/webp',
        '.bmp': 'image/bmp'
    }
    return mime_types.get(ext, 'image/jpeg')

def list_images_in_directory(directory="."):
    """List all image files in the specified directory"""
    image_extensions = {'.jpg', '.jpeg', '.png', '.gif', '.webp', '.bmp'}
    images = []
    
    for file in Path(directory).iterdir():
        if file.suffix.lower() in image_extensions:
            images.append(file)
    
    return sorted(images)

def stream_chat_completion(url, messages, temperature=0.7, max_tokens=2000):
    """Send request and stream the response"""
    data = {
        "messages": messages,
        "temperature": temperature,
        "max_tokens": max_tokens,
        "stream": True
    }
    
    try:
        response = requests.post(url, json=data, stream=True, timeout=300)
        response.raise_for_status()
        
        print("\n" + "="*60)
        print("Response:")
        print("="*60)
        
        full_response = ""
        
        for line in response.iter_lines():
            if line:
                line = line.decode('utf-8')
                
                if line.startswith('data: '):
                    data_str = line[6:]  # Remove 'data: ' prefix
                    
                    if data_str.strip() == '[DONE]':
                        break
                    
                    try:
                        json_data = json.loads(data_str)
                        content = json_data.get("choices", [{}])[0].get("delta", {}).get("content", "")
                        
                        if content:
                            print(content, end="", flush=True)
                            full_response += content
                            
                    except json.JSONDecodeError:
                        continue
        
        print("\n" + "="*60)
        return full_response
        
    except requests.exceptions.RequestException as e:
        print(f"\n❌ Error: {e}")
        if hasattr(e.response, 'text'):
            print(f"Response: {e.response.text}")
        return None

def main():
    # Configuration - Updated URL
    SERVER_URL = "https://keeby-smilyai-qwen3-5-0-8b-gguf-ud-q5-k-xl.hf.space/v1/chat/completions"
    HEALTH_URL = "https://keeby-smilyai-qwen3-5-0-8b-gguf-ud-q5-k-xl.hf.space/health"
    
    print("="*60)
    print("🤖 Vision Model Tester")
    print(f"🌐 Server: {SERVER_URL}")
    print("="*60)
    
    # Test server connection
    print("\n🔍 Testing server connection...")
    try:
        health_response = requests.get(HEALTH_URL, timeout=10)
        if health_response.status_code == 200:
            print("✅ Server is running and healthy")
        else:
            print(f"⚠️  Server responded with status: {health_response.status_code}")
    except Exception as e:
        print(f"⚠️  Warning: Could not connect to server")
        print(f"   Error: {e}")
        response = input("\nContinue anyway? (y/n): ")
        if response.lower() != 'y':
            return
    
    while True:
        print("\n" + "="*60)
        print("Options:")
        print("1. Use image from path")
        print("2. List images in current directory")
        print("3. Text only (no image)")
        print("4. Exit")
        print("="*60)
        
        choice = input("\nChoose an option (1-4): ").strip()
        
        if choice == '4':
            print("👋 Goodbye!")
            break
        
        image_path = None
        
        if choice == '1':
            image_path = input("\nEnter image path: ").strip()
            if not os.path.exists(image_path):
                print(f"❌ File not found: {image_path}")
                continue
                
        elif choice == '2':
            images = list_images_in_directory()
            
            if not images:
                print("❌ No images found in current directory")
                continue
            
            print("\nAvailable images:")
            for i, img in enumerate(images, 1):
                print(f"{i}. {img.name}")
            
            try:
                img_choice = int(input("\nSelect image number: ").strip())
                if 1 <= img_choice <= len(images):
                    image_path = str(images[img_choice - 1])
                else:
                    print("❌ Invalid selection")
                    continue
            except ValueError:
                print("❌ Invalid input")
                continue
                
        elif choice == '3':
            # Text only, no image
            pass
        else:
            print("❌ Invalid option")
            continue
        
        # Get user text input
        print("\n" + "-"*60)
        user_text = input("Enter your question/prompt: ").strip()
        
        if not user_text:
            print("❌ Text cannot be empty")
            continue
        
        # Build messages
        if image_path:
            print(f"\n📸 Processing image: {image_path}")
            try:
                image_base64 = encode_image(image_path)
                mime_type = get_image_mime_type(image_path)
                
                messages = [
                    {
                        "role": "user",
                        "content": [
                            {
                                "type": "text",
                                "text": user_text
                            },
                            {
                                "type": "image_url",
                                "image_url": {
                                    "url": f"data:{mime_type};base64,{image_base64}"
                                }
                            }
                        ]
                    }
                ]
            except Exception as e:
                print(f"❌ Error processing image: {e}")
                continue
        else:
            messages = [
                {
                    "role": "user",
                    "content": user_text
                }
            ]
        
        # Optional parameters
        try:
            temp_input = input("\nTemperature (0.0-2.0, default 0.7): ").strip()
            temperature = float(temp_input) if temp_input else 0.7
            
            tokens_input = input("Max tokens (default 2000): ").strip()
            max_tokens = int(tokens_input) if tokens_input else 2000
        except ValueError:
            print("⚠️  Invalid input, using defaults")
            temperature = 0.7
            max_tokens = 2000
        
        # Send request and stream response
        print("\n🚀 Sending request to Hugging Face Space...")
        stream_chat_completion(SERVER_URL, messages, temperature, max_tokens)
        
        # Ask if user wants to continue
        continue_choice = input("\n\nTest again? (y/n): ").strip().lower()
        if continue_choice != 'y':
            print("👋 Goodbye!")
            break

if __name__ == "__main__":
    main()
