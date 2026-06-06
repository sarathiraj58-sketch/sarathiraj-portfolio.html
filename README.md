# sarathiraj-portfolio.html
file:///C:/Users/rsara/Downloads/sarathiraj-portfolio.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Sarathiraj T — Full Stack Developer & AI Enthusiast</title>
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;700;800&family=JetBrains+Mono:wght@300;400;500&display=swap" rel="stylesheet" />
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --bg: #050816;
    --bg2: #0F172A;
    --cyan: #00FFFF;
    --purple: #8B5CF6;
    --pink: #EC4899;
    --text: #e2e8f0;
    --muted: rgba(226,232,240,0.45);
  }

  html { scroll-behavior: smooth; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'JetBrains Mono', monospace;
    overflow-x: hidden;
  }

  /* SCROLLBAR */
  ::-webkit-scrollbar { width: 4px; }
  ::-webkit-scrollbar-track { background: var(--bg); }
  ::-webkit-scrollbar-thumb { background: var(--purple); border-radius: 2px; }

  /* NAV */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1rem 2.5rem;
    background: rgba(5,8,22,0.85);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid rgba(0,255,255,0.08);
  }
  .logo {
    font-family: 'Syne', sans-serif;
    font-weight: 800;
    font-size: 1rem;
    background: linear-gradient(90deg, #00FFFF, #8B5CF6);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    letter-spacing: 0.05em;
    text-decoration: none;
  }
  .nav-links { display: flex; gap: 1.8rem; list-style: none; }
  .nav-links a {
    color: var(--muted);
    text-decoration: none;
    font-size: 0.68rem;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    transition: color 0.2s;
  }
  .nav-links a:hover { color: var(--cyan); }

  /* HERO */
  #home {
    min-height: 100vh;
    display: flex;
    align-items: center;
    padding: 6rem 2.5rem 3rem;
    position: relative;
    overflow: hidden;
  }
  .hero-bg {
    position: absolute; inset: 0;
    pointer-events: none;
  }
  .blob {
    position: absolute;
    border-radius: 50%;
    filter: blur(80px);
    opacity: 0.15;
    animation: blobDrift 9s ease-in-out infinite alternate;
  }
  .b1 { width: 400px; height: 400px; background: #8B5CF6; top: -100px; left: -80px; }
  .b2 { width: 320px; height: 320px; background: #00FFFF; top: 60px; right: -60px; animation-delay: 2s; animation-duration: 11s; }
  .b3 { width: 260px; height: 260px; background: #EC4899; bottom: 20px; left: 40%; animation-delay: 4s; animation-duration: 13s; }
  @keyframes blobDrift { 0% { transform: translate(0,0) scale(1); } 100% { transform: translate(18px,12px) scale(1.06); } }
  .grid-overlay {
    position: absolute; inset: 0;
    background-image: linear-gradient(rgba(0,255,255,0.03) 1px, transparent 1px), linear-gradient(90deg, rgba(0,255,255,0.03) 1px, transparent 1px);
    background-size: 44px 44px;
  }

  .hero-inner {
    position: relative; z-index: 2;
    max-width: 1100px; margin: 0 auto; width: 100%;
    display: grid;
    grid-template-columns: 1fr auto;
    align-items: center;
    gap: 3rem;
  }
  .hero-tag {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    font-size: 0.65rem;
    letter-spacing: 0.18em;
    color: var(--cyan);
    border: 1px solid rgba(0,255,255,0.25);
    padding: 5px 14px;
    border-radius: 2px;
    margin-bottom: 1.2rem;
    text-transform: uppercase;
  }
  .hero-tag-dot {
    width: 6px; height: 6px; border-radius: 50%;
    background: var(--cyan);
    animation: pulse 2s ease infinite;
  }
  @keyframes pulse { 0%,100% { opacity:1; transform: scale(1); } 50% { opacity:0.4; transform: scale(0.7); } }

  h1.hero-name {
    font-family: 'Syne', sans-serif;
    font-weight: 800;
    font-size: clamp(2.4rem, 6vw, 4rem);
    line-height: 1.05;
    letter-spacing: -0.02em;
    margin-bottom: 0.6rem;
  }
  .grad { background: linear-gradient(135deg, #00FFFF 0%, #8B5CF6 55%, #EC4899 100%); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }

  .hero-role {
    font-size: 0.82rem;
    color: var(--muted);
    letter-spacing: 0.05em;
    margin-bottom: 1rem;
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .cursor-blink {
    display: inline-block; width: 2px; height: 0.9em;
    background: var(--cyan);
    animation: blink 1s step-end infinite;
    vertical-align: middle;
  }
  @keyframes blink { 0%,100%{opacity:1} 50%{opacity:0} }

  .hero-desc {
    font-size: 0.72rem;
    color: var(--muted);
    line-height: 1.8;
    max-width: 480px;
    margin-bottom: 1.8rem;
  }

  .cta-row { display: flex; gap: 12px; flex-wrap: wrap; }
  .btn {
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.68rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    padding: 11px 22px;
    border-radius: 3px;
    cursor: pointer;
    text-decoration: none;
    transition: all 0.2s;
    border: none;
    display: inline-block;
  }
  .btn-primary { background: linear-gradient(135deg, #00FFFF, #8B5CF6); color: #050816; font-weight: 700; }
  .btn-primary:hover { opacity: 0.85; transform: translateY(-2px); box-shadow: 0 8px 24px rgba(0,255,255,0.2); }
  .btn-ghost { background: transparent; color: var(--cyan); border: 1px solid rgba(0,255,255,0.35); }
  .btn-ghost:hover { background: rgba(0,255,255,0.08); transform: translateY(-2px); }
  .btn-pink { background: transparent; color: var(--pink); border: 1px solid rgba(236,72,153,0.35); }
  .btn-pink:hover { background: rgba(236,72,153,0.08); transform: translateY(-2px); }

  /* FLOATING BADGES */
  .hero-badges {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }
  .tech-badge {
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(255,255,255,0.1);
    border-radius: 8px;
    padding: 9px 16px;
    font-size: 0.65rem;
    letter-spacing: 0.1em;
    color: var(--muted);
    display: flex;
    align-items: center;
    gap: 8px;
    animation: floatBadge 4s ease-in-out infinite;
    white-space: nowrap;
  }
  .tech-badge:nth-child(2) { animation-delay:0.6s; border-color:rgba(139,92,246,0.2); }
  .tech-badge:nth-child(3) { animation-delay:1.2s; border-color:rgba(236,72,153,0.18); }
  .tech-badge:nth-child(4) { animation-delay:1.8s; border-color:rgba(0,255,255,0.18); }
  .tech-badge:nth-child(5) { animation-delay:2.4s; border-color:rgba(139,92,246,0.18); }
  @keyframes floatBadge { 0%,100%{transform:translateY(0)} 50%{transform:translateY(-5px)} }
  .tdot { display:inline-block; width:6px; height:6px; border-radius:50%; }
  .tdot-c { background: var(--cyan); }
  .tdot-p { background: var(--purple); }
  .tdot-pk { background: var(--pink); }

  /* SECTION */
  section { padding: 5rem 2.5rem; }
  .sec-inner { max-width: 1100px; margin: 0 auto; }
  .sec-label {
    font-size: 0.62rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--cyan);
    margin-bottom: 0.4rem;
  }
  .sec-title {
    font-family: 'Syne', sans-serif;
    font-weight: 700;
    font-size: clamp(1.3rem, 3vw, 1.8rem);
    color: #fff;
    margin-bottom: 2.5rem;
  }
  .divider {
    height: 1px;
    background: linear-gradient(90deg, transparent, rgba(0,255,255,0.15), transparent);
    max-width: 1100px;
    margin: 0 auto;
  }

  /* ABOUT */
  #about { background: var(--bg2); }
  .about-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 3rem; align-items: start; }
  .about-text p {
    font-size: 0.72rem;
    color: var(--muted);
    line-height: 1.9;
    margin-bottom: 1rem;
  }
  .about-highlight {
    color: var(--cyan);
    font-weight: 500;
  }
  .info-list { list-style: none; display: flex; flex-direction: column; gap: 10px; }
  .info-list li {
    display: flex;
    gap: 12px;
    font-size: 0.68rem;
    color: var(--muted);
  }
  .info-list .label { color: var(--cyan); min-width: 80px; }

  .edu-card {
    background: rgba(0,255,255,0.04);
    border: 1px solid rgba(0,255,255,0.12);
    border-radius: 12px;
    padding: 1.25rem;
    margin-bottom: 1rem;
  }
  .edu-school { font-family: 'Syne', sans-serif; font-size: 0.9rem; font-weight: 700; color: #fff; margin-bottom: 4px; }
  .edu-degree { font-size: 0.65rem; color: var(--cyan); letter-spacing: 0.08em; margin-bottom: 8px; }
  .edu-courses { font-size: 0.62rem; color: var(--muted); line-height: 1.6; }

  /* SKILLS */
  .skills-cats { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 1.5rem; }
  .scat {
    font-size: 0.58rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    padding: 4px 12px;
    border-radius: 3px;
    border: 1px solid;
  }
  .scat-fe { color: var(--cyan); border-color: rgba(0,255,255,0.3); background: rgba(0,255,255,0.06); }
  .scat-be { color: var(--purple); border-color: rgba(139,92,246,0.3); background: rgba(139,92,246,0.06); }
  .scat-db { color: var(--pink); border-color: rgba(236,72,153,0.3); background: rgba(236,72,153,0.06); }
  .scat-lang { color: #f59e0b; border-color: rgba(245,158,11,0.3); background: rgba(245,158,11,0.06); }
  .scat-tools { color: #34d399; border-color: rgba(52,211,153,0.3); background: rgba(52,211,153,0.06); }

  .skills-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(130px, 1fr));
    gap: 12px;
  }
  .skill-card {
    background: rgba(255,255,255,0.03);
    border: 1px solid rgba(255,255,255,0.07);
    border-radius: 10px;
    padding: 16px 12px;
    text-align: center;
    transition: all 0.3s;
    position: relative;
    overflow: hidden;
  }
  .skill-card::before {
    content: '';
    position: absolute; inset: 0;
    opacity: 0;
    transition: opacity 0.3s;
  }
  .skill-card.fe::before { background: linear-gradient(135deg, rgba(0,255,255,0.07), transparent); }
  .skill-card.be::before { background: linear-gradient(135deg, rgba(139,92,246,0.07), transparent); }
  .skill-card.db::before { background: linear-gradient(135deg, rgba(236,72,153,0.07), transparent); }
  .skill-card.lang::before { background: linear-gradient(135deg, rgba(245,158,11,0.07), transparent); }
  .skill-card.tools::before { background: linear-gradient(135deg, rgba(52,211,153,0.07), transparent); }

  .skill-card:hover { transform: translateY(-3px); }
  .skill-card.fe:hover { border-color: rgba(0,255,255,0.3); box-shadow: 0 0 20px rgba(0,255,255,0.08); }
  .skill-card.be:hover { border-color: rgba(139,92,246,0.3); box-shadow: 0 0 20px rgba(139,92,246,0.08); }
  .skill-card.db:hover { border-color: rgba(236,72,153,0.3); box-shadow: 0 0 20px rgba(236,72,153,0.08); }
  .skill-card.lang:hover { border-color: rgba(245,158,11,0.3); box-shadow: 0 0 20px rgba(245,158,11,0.08); }
  .skill-card.tools:hover { border-color: rgba(52,211,153,0.3); box-shadow: 0 0 20px rgba(52,211,153,0.08); }
  .skill-card:hover::before { opacity: 1; }

  .skill-icon { font-size: 1.5rem; margin-bottom: 8px; display: block; }
  .skill-name { font-size: 0.65rem; letter-spacing: 0.08em; color: var(--muted); display: block; }
  .skill-cat-dot {
    display: inline-block; width: 5px; height: 5px; border-radius: 50%;
    margin-bottom: 8px;
  }
  .dot-fe { background: var(--cyan); }
  .dot-be { background: var(--purple); }
  .dot-db { background: var(--pink); }
  .dot-lang { background: #f59e0b; }
  .dot-tools { background: #34d399; }

  /* PROJECTS */
  #projects { background: var(--bg2); }
  .projects-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 18px; }
  .project-card {
    background: rgba(255,255,255,0.03);
    border: 1px solid rgba(255,255,255,0.08);
    border-radius: 14px;
    padding: 1.5rem;
    position: relative;
    overflow: hidden;
    transition: all 0.3s;
  }
  .project-card::after {
    content: '';
    position: absolute; inset: -1px;
    border-radius: 14px;
    background: linear-gradient(135deg, var(--cyan), var(--purple), var(--pink));
    z-index: -1;
    opacity: 0;
    transition: opacity 0.3s;
  }
  .project-card:hover { transform: translateY(-4px); }
  .project-card:hover::after { opacity: 0.4; }

  .project-num { font-size: 0.6rem; color: rgba(0,255,255,0.45); letter-spacing: 0.18em; margin-bottom: 10px; }
  .project-name { font-family: 'Syne', sans-serif; font-weight: 700; font-size: 1.05rem; color: #fff; margin-bottom: 10px; }
  .project-desc { font-size: 0.68rem; color: var(--muted); line-height: 1.75; margin-bottom: 14px; }
  .project-tags { display: flex; gap: 7px; flex-wrap: wrap; margin-bottom: 14px; }
  .ptag {
    font-size: 0.58rem; padding: 3px 10px; border-radius: 3px;
    background: rgba(139,92,246,0.1); border: 1px solid rgba(139,92,246,0.22); color: var(--purple);
    letter-spacing: 0.07em;
  }
  .project-actions { display: flex; gap: 10px; }
  .pact {
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.62rem; letter-spacing: 0.1em;
    padding: 7px 16px; border-radius: 4px;
    cursor: pointer; text-decoration: none;
    transition: all 0.2s;
    display: inline-flex; align-items: center; gap: 6px;
  }
  .pact-demo { border: 1px solid rgba(0,255,255,0.3); color: var(--cyan); background: transparent; }
  .pact-demo:hover { background: rgba(0,255,255,0.1); }
  .pact-gh { border: 1px solid rgba(255,255,255,0.12); color: var(--muted); background: transparent; }
  .pact-gh:hover { border-color: rgba(255,255,255,0.3); color: #fff; }

  /* ACHIEVEMENTS */
  .ach-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 14px; }
  .ach-card {
    background: rgba(255,255,255,0.03);
    border: 1px solid rgba(255,255,255,0.07);
    border-radius: 10px;
    padding: 1.2rem 1.25rem;
    display: flex; gap: 14px; align-items: flex-start;
    transition: all 0.25s;
  }
  .ach-card:hover { border-color: rgba(139,92,246,0.3); transform: translateX(4px); }
  .ach-icon {
    width: 36px; height: 36px; border-radius: 8px;
    background: rgba(139,92,246,0.12); border: 1px solid rgba(139,92,246,0.2);
    display: flex; align-items: center; justify-content: center;
    font-size: 1rem; flex-shrink: 0;
  }
  .ach-title { font-family: 'Syne', sans-serif; font-size: 0.82rem; font-weight: 700; color: #fff; margin-bottom: 4px; }
  .ach-sub { font-size: 0.62rem; color: var(--muted); }

  /* CERTIFICATIONS */
  #certifications { background: var(--bg2); }
  .cert-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 12px; }
  .cert-card {
    background: rgba(255,255,255,0.03);
    border: 1px solid rgba(255,255,255,0.07);
    border-radius: 10px;
    padding: 1rem 1.1rem;
    transition: all 0.25s;
    position: relative;
    overflow: hidden;
  }
  .cert-card::before {
    content: '';
    position: absolute; top: 0; left: 0; right: 0; height: 2px;
    opacity: 0; transition: opacity 0.3s;
  }
  .cert-card.ibm::before { background: linear-gradient(90deg, #0530ad, #4589ff); }
  .cert-card.coursera::before { background: linear-gradient(90deg, #0056d3, #0ba5e9); }
  .cert-card.hp::before { background: linear-gradient(90deg, #0096d6, #01a0e4); }
  .cert-card.mongo::before { background: linear-gradient(90deg, #00684a, #13aa52); }
  .cert-card:hover { border-color: rgba(139,92,246,0.2); transform: translateY(-2px); }
  .cert-card:hover::before { opacity: 1; }
  .cert-issuer { font-size: 0.58rem; letter-spacing: 0.15em; text-transform: uppercase; color: var(--purple); margin-bottom: 6px; }
  .cert-name { font-family: 'Syne', sans-serif; font-size: 0.78rem; font-weight: 700; color: #e2e8f0; line-height: 1.4; }

  /* CODING PROFILES */
  .profiles-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(140px, 1fr)); gap: 12px; }
  .profile-card {
    background: rgba(255,255,255,0.03);
    border: 1px solid rgba(255,255,255,0.07);
    border-radius: 10px;
    padding: 1.25rem 1rem;
    text-align: center;
    text-decoration: none;
    transition: all 0.3s;
    display: block;
  }
  .profile-card:hover { transform: translateY(-3px); }
  .profile-card.gh:hover { border-color: rgba(255,255,255,0.25); box-shadow: 0 0 20px rgba(255,255,255,0.05); }
  .profile-card.lc:hover { border-color: rgba(245,158,11,0.4); box-shadow: 0 0 20px rgba(245,158,11,0.08); }
  .profile-card.hr:hover { border-color: rgba(0,198,114,0.4); box-shadow: 0 0 20px rgba(0,198,114,0.08); }
  .profile-card.cc:hover { border-color: rgba(0,183,255,0.4); box-shadow: 0 0 20px rgba(0,183,255,0.08); }
  .profile-card.gfg:hover { border-color: rgba(34,197,94,0.4); box-shadow: 0 0 20px rgba(34,197,94,0.08); }
  .p-icon { font-size: 1.6rem; display: block; margin-bottom: 8px; }
  .p-name { font-size: 0.65rem; letter-spacing: 0.1em; color: var(--muted); display: block; }

  /* CONTACT */
  .contact-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 3rem; }
  .contact-info { display: flex; flex-direction: column; gap: 14px; }
  .cinfo-item {
    display: flex; gap: 14px; align-items: center;
    background: rgba(255,255,255,0.03);
    border: 1px solid rgba(255,255,255,0.07);
    border-radius: 10px;
    padding: 1rem 1.2rem;
    transition: all 0.25s;
    text-decoration: none;
  }
  .cinfo-item:hover { border-color: rgba(0,255,255,0.2); transform: translateX(4px); }
  .cinfo-icon {
    width: 36px; height: 36px; border-radius: 8px;
    background: rgba(0,255,255,0.08); border: 1px solid rgba(0,255,255,0.15);
    display: flex; align-items: center; justify-content: center;
    font-size: 1rem; flex-shrink: 0;
  }
  .cinfo-label { font-size: 0.6rem; color: rgba(0,255,255,0.6); letter-spacing: 0.12em; text-transform: uppercase; }
  .cinfo-val { font-size: 0.72rem; color: var(--text); }

  .contact-form { display: flex; flex-direction: column; gap: 12px; }
  .cf-row { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
  .cf-input, .cf-textarea {
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(255,255,255,0.1);
    border-radius: 7px;
    padding: 11px 15px;
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.7rem;
    color: var(--text);
    outline: none;
    transition: border-color 0.2s;
    letter-spacing: 0.04em;
    width: 100%;
  }
  .cf-input:focus, .cf-textarea:focus { border-color: rgba(0,255,255,0.4); }
  .cf-input::placeholder, .cf-textarea::placeholder { color: rgba(226,232,240,0.18); }
  .cf-textarea { resize: vertical; min-height: 110px; }
  .cf-submit {
    display: inline-flex; align-items: center; gap: 8px;
    background: linear-gradient(135deg, rgba(0,255,255,0.14), rgba(139,92,246,0.14));
    border: 1px solid rgba(0,255,255,0.28);
    border-radius: 7px;
    padding: 11px 22px;
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.68rem; letter-spacing: 0.12em; text-transform: uppercase;
    color: var(--cyan);
    cursor: pointer;
    align-self: flex-start;
    transition: all 0.2s;
  }
  .cf-submit:hover { background: rgba(0,255,255,0.15); transform: translateY(-2px); }

  /* SOCIAL + FOOTER */
  .social-row {
    display: flex; justify-content: center; gap: 12px;
    padding: 2rem 2.5rem 1rem;
    border-top: 1px solid rgba(255,255,255,0.04);
  }
  .soc-btn {
    width: 40px; height: 40px; border-radius: 10px;
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(255,255,255,0.08);
    display: flex; align-items: center; justify-content: center;
    font-size: 0.8rem; text-decoration: none; color: var(--muted);
    transition: all 0.2s;
  }
  .soc-btn:hover { transform: translateY(-3px); background: rgba(0,255,255,0.08); border-color: rgba(0,255,255,0.28); color: var(--cyan); }

  footer {
    text-align: center;
    padding: 1rem 2.5rem 2rem;
    font-size: 0.6rem;
    color: rgba(226,232,240,0.18);
    letter-spacing: 0.12em;
  }

  /* BACK TO TOP */
  .btt {
    position: fixed; bottom: 2rem; right: 2rem;
    width: 40px; height: 40px; border-radius: 8px;
    background: rgba(139,92,246,0.2); border: 1px solid rgba(139,92,246,0.4);
    display: flex; align-items: center; justify-content: center;
    font-size: 1rem; color: var(--purple);
    text-decoration: none;
    transition: all 0.2s;
    z-index: 99;
  }
  .btt:hover { background: rgba(139,92,246,0.35); transform: translateY(-2px); }

  /* PROGRESS BAR */
  #progress-bar {
    position: fixed; top: 0; left: 0; height: 2px;
    background: linear-gradient(90deg, var(--cyan), var(--purple));
    z-index: 200;
    width: 0%;
    transition: width 0.1s;
  }

  /* RESPONSIVE */
  @media (max-width: 768px) {
    .hero-inner { grid-template-columns: 1fr; }
    .hero-badges { flex-direction: row; flex-wrap: wrap; }
    .tech-badge { padding: 6px 10px; font-size: 0.6rem; }
    .about-grid { grid-template-columns: 1fr; }
    .contact-grid { grid-template-columns: 1fr; }
    .cf-row { grid-template-columns: 1fr; }
    .nav-links { display: none; }
  }

  /* REVEAL ANIMATION */
  .reveal { opacity: 0; transform: translateY(20px); transition: opacity 0.6s ease, transform 0.6s ease; }
  .reveal.visible { opacity: 1; transform: translateY(0); }
</style>
</head>
<body>

<div id="progress-bar"></div>

<!-- NAV -->
<nav>
  <a class="logo" href="#home">ST.dev</a>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#skills">Skills</a></li>
    <li><a href="#projects">Projects</a></li>
    <li><a href="#achievements">Achievements</a></li>
    <li><a href="#certifications">Certs</a></li>
    <li><a href="#profiles">Profiles</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<!-- HERO -->
<section id="home">
  <div class="hero-bg">
    <div class="blob b1"></div>
    <div class="blob b2"></div>
    <div class="blob b3"></div>
    <div class="grid-overlay"></div>
  </div>
  <div class="hero-inner">
    <div class="hero-content">
      <div class="hero-tag">
        <span class="hero-tag-dot"></span>
        Open to Opportunities
      </div>
      <h1 class="hero-name">
        <span class="grad">Sarathiraj T</span>
      </h1>
      <p class="hero-role">
        Full Stack Developer &amp; AI Enthusiast <span class="cursor-blink"></span>
      </p>
      <p class="hero-desc">
        BSc Computer Science with Artificial Intelligence student at Rathinam College, Coimbatore.
        Building modern web experiences with React, Next.js, and MongoDB. 
        Passionate about AI, hackathons, and solving real-world problems.
      </p>
      <div class="cta-row">
        <a class="btn btn-primary" href="#projects">View Projects ↗</a>
        <a class="btn btn-ghost" href="https://github.com/sarathiraj" target="_blank">GitHub</a>
        <a class="btn btn-pink" href="#contact">Contact Me</a>
      </div>
    </div>
    <div class="hero-badges">
      <div class="tech-badge"><span class="tdot tdot-c"></span>React.js</div>
      <div class="tech-badge"><span class="tdot tdot-p"></span>Next.js</div>
      <div class="tech-badge"><span class="tdot tdot-c"></span>Node.js</div>
      <div class="tech-badge"><span class="tdot tdot-pk"></span>MongoDB</div>
      <div class="tech-badge"><span class="tdot tdot-p"></span>AI / ML</div>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section id="about">
  <div class="sec-inner">
    <p class="sec-label">// 01 — About</p>
    <h2 class="sec-title">Who Am I?</h2>
    <div class="about-grid reveal">
      <div class="about-text">
        <p>
          I'm <span class="about-highlight">Sarathiraj T</span>, a passionate Full Stack Developer and AI enthusiast from 
          <span class="about-highlight">Coimbatore, India</span>. Currently pursuing BSc Computer Science with 
          Artificial Intelligence at Rathinam College of Arts and Science.
        </p>
        <p>
          I specialize in building modern, responsive web applications using 
          <span class="about-highlight">React, Next.js, Node.js, and MongoDB</span>. 
          I'm deeply interested in how AI can be integrated into real-world applications 
          to solve meaningful challenges.
        </p>
        <p>
          A proud participant of the <span class="about-highlight">Smart India Hackathon 2025</span> — 
          one of the largest student innovation competitions. I thrive on building projects 
          that create impact in communities.
        </p>
        <ul class="info-list" style="margin-top:1.5rem;">
          <li><span class="label">📍 Location</span><span>Coimbatore, India</span></li>
          <li><span class="label">📧 Email</span><span>sarathiraj58@gmail.com</span></li>
          <li><span class="label">📞 Phone</span><span>+91 8531007620</span></li>
          <li><span class="label">🌐 LinkedIn</span><span>linkedin.com/in/Sarathi Raj T</span></li>
          <li><span class="label">🗣 Languages</span><span>English &amp; Tamil</span></li>
        </ul>
      </div>
      <div>
        <div class="edu-card">
          <div class="edu-school">Rathinam College of Arts &amp; Science</div>
          <div class="edu-degree">BSc Computer Science with Artificial Intelligence · CGPA: 6.27</div>
          <div class="edu-courses">Coursework: Data Structures &amp; Algorithms · OOP · Database Systems · Computer Networks · Operating Systems</div>
        </div>
        <div class="edu-card">
          <div class="edu-school">Kathiravan Matric School</div>
          <div class="edu-degree">Higher Secondary School Certificate</div>
          <div class="edu-courses">Strong foundation in Science and Mathematics</div>
        </div>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- SKILLS -->
<section id="skills">
  <div class="sec-inner">
    <p class="sec-label">// 02 — Expertise</p>
    <h2 class="sec-title">Skills &amp; Technologies</h2>
    <div class="skills-cats reveal">
      <span class="scat scat-fe">Frontend</span>
      <span class="scat scat-be">Backend</span>
      <span class="scat scat-db">Database</span>
      <span class="scat scat-lang">Languages</span>
      <span class="scat scat-tools">Tools</span>
    </div>
    <div class="skills-grid reveal">
      <!-- Frontend -->
      <div class="skill-card fe"><span class="skill-cat-dot dot-fe"></span><span class="skill-icon">⚛️</span><span class="skill-name">React.js</span></div>
      <div class="skill-card fe"><span class="skill-cat-dot dot-fe"></span><span class="skill-icon">▲</span><span class="skill-name">Next.js</span></div>
      <div class="skill-card fe"><span class="skill-cat-dot dot-fe"></span><span class="skill-icon">🌐</span><span class="skill-name">HTML5 / CSS3</span></div>
      <div class="skill-card fe"><span class="skill-cat-dot dot-fe"></span><span class="skill-icon">🎨</span><span class="skill-name">Tailwind CSS</span></div>
      <!-- Backend -->
      <div class="skill-card be"><span class="skill-cat-dot dot-be"></span><span class="skill-icon">🟢</span><span class="skill-name">Node.js</span></div>
      <div class="skill-card be"><span class="skill-cat-dot dot-be"></span><span class="skill-icon">⚡</span><span class="skill-name">Express.js</span></div>
      <!-- Database -->
      <div class="skill-card db"><span class="skill-cat-dot dot-db"></span><span class="skill-icon">🍃</span><span class="skill-name">MongoDB</span></div>
      <div class="skill-card db"><span class="skill-cat-dot dot-db"></span><span class="skill-icon">🐬</span><span class="skill-name">MySQL</span></div>
      <!-- Languages -->
      <div class="skill-card lang"><span class="skill-cat-dot dot-lang"></span><span class="skill-icon">𝙅𝙎</span><span class="skill-name">JavaScript</span></div>
      <div class="skill-card lang"><span class="skill-cat-dot dot-lang"></span><span class="skill-icon">🐍</span><span class="skill-name">Python</span></div>
      <div class="skill-card lang"><span class="skill-cat-dot dot-lang"></span><span class="skill-icon">☕</span><span class="skill-name">Java</span></div>
      <div class="skill-card lang"><span class="skill-cat-dot dot-lang"></span><span class="skill-icon">©️</span><span class="skill-name">C</span></div>
      <!-- Tools -->
      <div class="skill-card tools"><span class="skill-cat-dot dot-tools"></span><span class="skill-icon">🔧</span><span class="skill-name">Git</span></div>
      <div class="skill-card tools"><span class="skill-cat-dot dot-tools"></span><span class="skill-icon">🐙</span><span class="skill-name">GitHub</span></div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- PROJECTS -->
<section id="projects">
  <div class="sec-inner">
    <p class="sec-label">// 03 — Work</p>
    <h2 class="sec-title">Featured Projects</h2>
    <div class="projects-grid reveal">
      <div class="project-card">
        <div class="project-num">Project 01</div>
        <div class="project-name">Lost &amp; Found Community Platform</div>
        <div class="project-desc">
          A community-driven platform where users can report lost and found items. 
          The system matches items intelligently based on location and keywords to help 
          users recover belongings quickly — originally designed to address challenges 
          faced by Indian farmers.
        </div>
        <div class="project-tags">
          <span class="ptag">Next.js</span>
          <span class="ptag">React</span>
          <span class="ptag">TailwindCSS</span>
          <span class="ptag">MongoDB</span>
        </div>
        <div class="project-actions">
          <a class="pact pact-demo" href="https://github.com/sarathiraj" target="_blank">↗ Live Demo</a>
          <a class="pact pact-gh" href="https://github.com/sarathiraj" target="_blank">GitHub →</a>
        </div>
      </div>

      <div class="project-card">
        <div class="project-num">Project 02</div>
        <div class="project-name">Smart India Hackathon 2025</div>
        <div class="project-desc">
          Participated in Smart India Hackathon 2025 — India's largest student innovation 
          challenge. Developed a solution addressing real government problem statements 
          using modern web technologies and AI integration.
        </div>
        <div class="project-tags">
          <span class="ptag">React</span>
          <span class="ptag">Node.js</span>
          <span class="ptag">AI</span>
          <span class="ptag">MongoDB</span>
        </div>
        <div class="project-actions">
          <a class="pact pact-demo" href="https://github.com/sarathiraj" target="_blank">↗ View Details</a>
          <a class="pact pact-gh" href="https://github.com/sarathiraj" target="_blank">GitHub →</a>
        </div>
      </div>

      <div class="project-card">
        <div class="project-num">Project 03</div>
        <div class="project-name">AI-Powered Application</div>
        <div class="project-desc">
          Leveraging IBM AI and Generative AI knowledge to build intelligent web 
          applications. Integrating large language model APIs into full-stack React 
          and Next.js applications for real-world use cases.
        </div>
        <div class="project-tags">
          <span class="ptag">Next.js</span>
          <span class="ptag">Generative AI</span>
          <span class="ptag">IBM Watson</span>
          <span class="ptag">Python</span>
        </div>
        <div class="project-actions">
          <a class="pact pact-demo" href="https://github.com/sarathiraj" target="_blank">↗ Live Demo</a>
          <a class="pact pact-gh" href="https://github.com/sarathiraj" target="_blank">GitHub →</a>
        </div>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- ACHIEVEMENTS -->
<section id="achievements">
  <div class="sec-inner">
    <p class="sec-label">// 04 — Milestones</p>
    <h2 class="sec-title">Achievements</h2>
    <div class="ach-grid reveal">
      <div class="ach-card">
        <div class="ach-icon">🏆</div>
        <div>
          <div class="ach-title">Smart India Hackathon 2025</div>
          <div class="ach-sub">Participant · National Level Innovation Challenge</div>
        </div>
      </div>
      <div class="ach-card">
        <div class="ach-icon">🚀</div>
        <div>
          <div class="ach-title">Smart India Hackathon 2025</div>
          <div class="ach-sub">Participant · Problem Statement Round</div>
        </div>
      </div>
      <div class="ach-card">
        <div class="ach-icon">🎯</div>
        <div>
          <div class="ach-title">Project Presentation 2026</div>
          <div class="ach-sub">Participant · College-level Tech Showcase</div>
        </div>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- CERTIFICATIONS -->
<section id="certifications">
  <div class="sec-inner">
    <p class="sec-label">// 05 — Credentials</p>
    <h2 class="sec-title">Certifications</h2>
    <div class="cert-grid reveal">
      <div class="cert-card ibm">
        <div class="cert-issuer">IBM</div>
        <div class="cert-name">Introduction to Artificial Intelligence</div>
      </div>
      <div class="cert-card ibm">
        <div class="cert-issuer">IBM</div>
        <div class="cert-name">Generative AI: Introduction &amp; Application</div>
      </div>
      <div class="cert-card coursera">
        <div class="cert-issuer">Coursera</div>
        <div class="cert-name">Introduction to Big Data</div>
      </div>
      <div class="cert-card hp">
        <div class="cert-issuer">HP LIFE</div>
        <div class="cert-name">Introduction to Cybersecurity Awareness</div>
      </div>
      <div class="cert-card hp">
        <div class="cert-issuer">HP LIFE</div>
        <div class="cert-name">Customer Experience for Business Success</div>
      </div>
      <div class="cert-card mongo">
        <div class="cert-issuer">MongoDB</div>
        <div class="cert-name">MongoDB Basics &amp; Effective Presentation for Students</div>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- CODING PROFILES -->
<section id="profiles">
  <div class="sec-inner">
    <p class="sec-label">// 06 — Profiles</p>
    <h2 class="sec-title">Coding Profiles</h2>
    <div class="profiles-grid reveal">
      <a class="profile-card gh" href="https://github.com/sarathiraj" target="_blank">
        <span class="p-icon">🐙</span>
        <span class="p-name">GitHub</span>
      </a>
      <a class="profile-card lc" href="https://leetcode.com/sarathiraj" target="_blank">
        <span class="p-icon">⚡</span>
        <span class="p-name">LeetCode</span>
      </a>
      <a class="profile-card hr" href="https://hackerrank.com/sarathiraj" target="_blank">
        <span class="p-icon">🟢</span>
        <span class="p-name">HackerRank</span>
      </a>
      <a class="profile-card cc" href="https://codechef.com/users/sarathiraj" target="_blank">
        <span class="p-icon">👨‍🍳</span>
        <span class="p-name">CodeChef</span>
      </a>
      <a class="profile-card gfg" href="https://geeksforgeeks.org/user/sarathiraj" target="_blank">
        <span class="p-icon">🧠</span>
        <span class="p-name">GeeksforGeeks</span>
      </a>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- CONTACT -->
<section id="contact" style="background: var(--bg2);">
  <div class="sec-inner">
    <p class="sec-label">// 07 — Connect</p>
    <h2 class="sec-title">Get in Touch</h2>
    <div class="contact-grid reveal">
      <div class="contact-info">
        <a class="cinfo-item" href="mailto:sarathiraj58@gmail.com">
          <div class="cinfo-icon">✉️</div>
          <div>
            <div class="cinfo-label">Email</div>
            <div class="cinfo-val">sarathiraj58@gmail.com</div>
          </div>
        </a>
        <a class="cinfo-item" href="tel:+918531007620">
          <div class="cinfo-icon">📞</div>
          <div>
            <div class="cinfo-label">Phone</div>
            <div class="cinfo-val">+91 8531007620</div>
          </div>
        </a>
        <a class="cinfo-item" href="https://linkedin.com/in/sarathiraj" target="_blank">
          <div class="cinfo-icon">💼</div>
          <div>
            <div class="cinfo-label">LinkedIn</div>
            <div class="cinfo-val">linkedin.com/in/Sarathi Raj T</div>
          </div>
        </a>
        <a class="cinfo-item" href="#">
          <div class="cinfo-icon">📍</div>
          <div>
            <div class="cinfo-label">Location</div>
            <div class="cinfo-val">Coimbatore, Tamil Nadu, India</div>
          </div>
        </a>
      </div>
      <form class="contact-form" onsubmit="handleSubmit(event)">
        <div class="cf-row">
          <input class="cf-input" placeholder="Your name" type="text" required />
          <input class="cf-input" placeholder="Email address" type="email" required />
        </div>
        <input class="cf-input" placeholder="Subject" type="text" />
        <textarea class="cf-textarea" placeholder="Your message..."></textarea>
        <button type="submit" class="cf-submit">
          <span>⬡</span> Send Message
        </button>
      </form>
    </div>
  </div>
</section>

<!-- SOCIAL -->
<div class="social-row">
  <a class="soc-btn" href="https://linkedin.com/in/sarathiraj" target="_blank" title="LinkedIn">in</a>
  <a class="soc-btn" href="https://github.com/sarathiraj" target="_blank" title="GitHub">🐙</a>
  <a class="soc-btn" href="mailto:sarathiraj58@gmail.com" title="Gmail">✉</a>
</div>

<footer>
  © 2026 Sarathiraj T · Built with HTML · CSS · JavaScript · Coimbatore, India
</footer>

<a class="btt" href="#home" title="Back to top">↑</a>

<script>
  // Progress bar
  window.addEventListener('scroll', () => {
    const scrollTop = window.scrollY;
    const docHeight = document.documentElement.scrollHeight - window.innerHeight;
    const pct = (scrollTop / docHeight) * 100;
    document.getElementById('progress-bar').style.width = pct + '%';
  });

  // Reveal on scroll
  const reveals = document.querySelectorAll('.reveal');
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('visible'); });
  }, { threshold: 0.1 });
  reveals.forEach(r => observer.observe(r));

  // Typing animation
  const roles = ['Full Stack Developer', 'AI Enthusiast', 'React Developer', 'Problem Solver', 'Hackathon Participant'];
  let ri = 0, ci = 0, del = false;
  const roleEl = document.querySelector('.hero-role');
  function type() {
    const txt = roles[ri];
    const span = roleEl.querySelector('span:first-child') || (() => { const s = document.createElement('span'); roleEl.prepend(s); return s; })();
    if (!del) {
      span.textContent = txt.slice(0, ++ci);
      if (ci === txt.length) { del = true; setTimeout(type, 1800); return; }
    } else {
      span.textContent = txt.slice(0, --ci);
      if (ci === 0) { del = false; ri = (ri + 1) % roles.length; }
    }
    setTimeout(type, del ? 60 : 90);
  }
  type();

  // Contact form
  function handleSubmit(e) {
    e.preventDefault();
    const btn = e.target.querySelector('.cf-submit');
    btn.textContent = '✓ Message Sent!';
    btn.style.borderColor = 'rgba(52,211,153,0.4)';
    btn.style.color = '#34d399';
    setTimeout(() => { btn.innerHTML = '<span>⬡</span> Send Message'; btn.style.borderColor = ''; btn.style.color = ''; e.target.reset(); }, 3000);
  }
</script>
</body>
</html>
