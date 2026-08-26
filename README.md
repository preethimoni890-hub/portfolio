<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Preethi N — CSE Student | AI & Full-Stack Enthusiast</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=Inter:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root{
    --bg: #0B1120;
    --bg-soft: #0E1526;
    --card: #111827;
    --card-hi: #151F32;
    --line: #1E293B;
    --cyan: #22D3EE;
    --cyan-dim: rgba(34,211,238,0.14);
    --text: #E7ECF3;
    --text-dim: #94A3B8;
    --text-faint: #5B6B84;
    --radius: 14px;
  }
  *{box-sizing:border-box; margin:0; padding:0;}
  html{scroll-behavior:smooth;}
  body{
    background:var(--bg);
    color:var(--text);
    font-family:'Inter', sans-serif;
    line-height:1.6;
    overflow-x:hidden;
  }
  h1,h2,h3,h4{font-family:'Space Grotesk', sans-serif; letter-spacing:-0.02em;}
  .mono{font-family:'IBM Plex Mono', monospace;}
  a{color:inherit; text-decoration:none;}
  img{max-width:100%; display:block;}

  /* background circuit trace */
  .trace-bg{
    position:fixed; inset:0; z-index:0; opacity:0.5; pointer-events:none;
  }

  /* nav */
  nav{
    position:sticky; top:0; z-index:50;
    display:flex; align-items:center; justify-content:space-between;
    padding:18px 6vw;
    background:rgba(11,17,32,0.72);
    backdrop-filter:blur(14px);
    border-bottom:1px solid var(--line);
  }
  .logo{font-weight:700; font-size:1.15rem; letter-spacing:0.02em;}
  .logo span{color:var(--cyan);}
  .nav-links{display:flex; gap:32px; font-size:0.92rem; color:var(--text-dim);}
  .nav-links a:hover{color:var(--cyan);}
  .nav-toggle{display:none; flex-direction:column; gap:5px; cursor:pointer; background:none; border:none;}
  .nav-toggle span{width:22px; height:2px; background:var(--text);}

  section{position:relative; z-index:1; padding:110px 6vw;}
  .eyebrow{
    font-family:'IBM Plex Mono', monospace; font-size:0.78rem; color:var(--cyan);
    letter-spacing:0.12em; text-transform:uppercase; margin-bottom:14px;
    display:flex; align-items:center; gap:10px;
  }
  .eyebrow::before{content:''; width:22px; height:1px; background:var(--cyan);}

  /* HERO */
  .hero{
    min-height:92vh; display:flex; flex-direction:column; justify-content:center;
    padding-top:60px;
  }
  .hero-tag{font-family:'IBM Plex Mono',monospace; color:var(--cyan); font-size:0.88rem; margin-bottom:22px;}
  .hero h1{font-size:clamp(2.6rem, 7vw, 5rem); font-weight:700; line-height:1.02; margin-bottom:20px;}
  .hero h1 .accent{color:var(--cyan);}
  .hero p.role{font-size:clamp(1.1rem,2.4vw,1.5rem); color:var(--text-dim); max-width:640px; margin-bottom:34px; font-weight:500;}
  .hero-actions{display:flex; gap:16px; flex-wrap:wrap; margin-bottom:56px;}
  .btn{
    padding:13px 28px; border-radius:8px; font-weight:600; font-size:0.94rem;
    cursor:pointer; border:1px solid transparent; transition:all .25s ease;
  }
  .btn-primary{background:var(--cyan); color:#03131A;}
  .btn-primary:hover{background:#67e2f4; transform:translateY(-2px);}
  .btn-outline{border-color:var(--line); color:var(--text);}
  .btn-outline:hover{border-color:var(--cyan); color:var(--cyan); transform:translateY(-2px);}
  .hero-stats{display:flex; gap:0; flex-wrap:wrap; border-top:1px solid var(--line); padding-top:26px; max-width:720px;}
  .stat{padding-right:36px; margin-right:36px; border-right:1px solid var(--line);}
  .stat:last-child{border-right:none;}
  .stat b{display:block; font-family:'Space Grotesk'; font-size:0.95rem; color:var(--text);}
  .stat span{font-size:0.8rem; color:var(--text-faint); font-family:'IBM Plex Mono', monospace;}

  /* section heading */
  .sec-head{margin-bottom:52px; max-width:640px;}
  .sec-head h2{font-size:clamp(1.8rem,3.6vw,2.6rem); font-weight:700;}

  /* ABOUT */
  .about-grid{display:grid; grid-template-columns:1.3fr 1fr; gap:60px; align-items:start;}
  .about-grid p{color:var(--text-dim); margin-bottom:16px; font-size:1.02rem;}
  .edu-card{
    background:var(--card); border:1px solid var(--line); border-radius:var(--radius);
    padding:26px;
  }
  .edu-card .eyebrow{margin-bottom:16px;}
  .edu-card h4{font-size:1.05rem; margin-bottom:6px;}
  .edu-card .school{color:var(--text-dim); font-size:0.92rem; margin-bottom:10px;}
  .edu-card .meta{display:flex; justify-content:space-between; font-family:'IBM Plex Mono',monospace; font-size:0.8rem; color:var(--cyan);}

  /* SKILLS */
  .skills-grid{display:grid; grid-template-columns:repeat(auto-fit,minmax(230px,1fr)); gap:18px;}
  .skill-card{
    background:var(--card); border:1px solid var(--line); border-radius:var(--radius);
    padding:24px; transition:border-color .2s ease, transform .2s ease;
  }
  .skill-card:hover{border-color:var(--cyan); transform:translateY(-4px);}
  .skill-card h4{font-size:0.98rem; margin-bottom:14px; color:var(--cyan); font-family:'IBM Plex Mono',monospace; text-transform:uppercase; letter-spacing:0.06em; font-weight:500;}
  .skill-tags{display:flex; flex-wrap:wrap; gap:8px;}
  .tag{
    font-size:0.8rem; padding:5px 11px; border-radius:6px; background:var(--cyan-dim);
    color:#B7F0FA; font-family:'IBM Plex Mono',monospace;
  }

  /* PROJECTS */
  .project{
    display:grid; grid-template-columns:1fr 1fr; gap:50px; align-items:center;
    padding:48px 0; border-bottom:1px solid var(--line);
  }
  .project:last-child{border-bottom:none;}
  .project:nth-child(even) .project-visual{order:2;}
  .project-index{font-family:'IBM Plex Mono',monospace; color:var(--text-faint); font-size:0.85rem; margin-bottom:12px;}
  .project h3{font-size:1.65rem; margin-bottom:6px;}
  .project .subtitle{color:var(--cyan); font-size:0.95rem; margin-bottom:16px; font-weight:500;}
  .project p.desc{color:var(--text-dim); margin-bottom:20px;}
  .project-tech{display:flex; flex-wrap:wrap; gap:8px; margin-bottom:20px;}
  .project-features{list-style:none; margin-bottom:24px;}
  .project-features li{
    color:var(--text-dim); font-size:0.92rem; padding-left:20px; position:relative; margin-bottom:8px;
  }
  .project-features li::before{content:'→'; position:absolute; left:0; color:var(--cyan);}
  .project-visual{
    height:280px; border-radius:var(--radius); border:1px solid var(--line);
    background:linear-gradient(145deg, var(--card-hi), var(--bg-soft));
    display:flex; align-items:center; justify-content:center; position:relative; overflow:hidden;
  }
  .project-visual .glyph{font-size:4.2rem; opacity:0.9;}
  .project-visual::after{
    content:''; position:absolute; inset:0;
    background:radial-gradient(circle at 30% 20%, var(--cyan-dim), transparent 60%);
  }
  .link-btn{font-size:0.9rem; color:var(--cyan); font-weight:600; display:inline-flex; align-items:center; gap:6px;}

  /* WHAT I DO */
  .do-grid{display:grid; grid-template-columns:repeat(auto-fit,minmax(220px,1fr)); gap:18px;}
  .do-card{
    background:var(--card); border:1px solid var(--line); border-radius:var(--radius); padding:28px;
  }
  .do-card .icon{font-size:1.8rem; margin-bottom:16px; display:block;}
  .do-card h4{font-size:1.05rem; margin-bottom:8px;}
  .do-card p{color:var(--text-dim); font-size:0.9rem;}

  /* TIMELINE */
  .timeline{display:flex; overflow-x:auto; gap:0; padding-bottom:20px; scrollbar-width:thin;}
  .tl-item{
    min-width:200px; padding:0 26px 0 0; position:relative;
  }
  .tl-item .tl-year{font-family:'IBM Plex Mono',monospace; color:var(--cyan); font-size:0.85rem; margin-bottom:10px;}
  .tl-item .tl-dot{
    width:10px; height:10px; border-radius:50%; background:var(--cyan); margin-bottom:14px;
    box-shadow:0 0 0 4px var(--cyan-dim);
  }
  .tl-item .tl-line{
    position:absolute; top:32px; left:5px; width:100%; height:1px; background:var(--line);
  }
  .tl-item:last-child .tl-line{display:none;}
  .tl-item p{font-size:0.9rem; color:var(--text-dim); max-width:180px;}

  /* CERTS */
  .cert-grid{display:grid; grid-template-columns:repeat(auto-fit,minmax(260px,1fr)); gap:18px;}
  .cert-card{
    background:var(--card); border:1px solid var(--line); border-radius:var(--radius); padding:24px;
    display:flex; flex-direction:column; gap:10px;
  }
  .cert-card .cert-icon{color:var(--cyan); font-size:1.4rem;}
  .cert-card h4{font-size:1rem;}
  .cert-card .org{color:var(--text-dim); font-size:0.88rem;}
  .cert-card .year{font-family:'IBM Plex Mono',monospace; font-size:0.78rem; color:var(--text-faint);}

  /* HACKATHON */
  .hack-card{
    background:var(--card); border:1px solid var(--line); border-radius:var(--radius);
    padding:32px; display:grid; grid-template-columns:1fr 2fr; gap:32px;
  }
  .hack-card h3{font-size:1.3rem; margin-bottom:6px;}
  .hack-card .role{color:var(--cyan); font-size:0.9rem; margin-bottom:16px;}
  .hack-tags{display:flex; flex-wrap:wrap; gap:8px;}

  /* CONTACT */
  .contact-wrap{display:grid; grid-template-columns:1fr 1fr; gap:60px;}
  .contact-info p{color:var(--text-dim); margin-bottom:30px; max-width:420px;}
  .contact-item{
    display:flex; align-items:center; gap:14px; margin-bottom:18px; font-size:0.98rem;
  }
  .contact-item .ic{
    width:38px; height:38px; border-radius:8px; background:var(--card); border:1px solid var(--line);
    display:flex; align-items:center; justify-content:center; color:var(--cyan); font-size:1rem;
  }
  form{display:flex; flex-direction:column; gap:16px;}
  input, textarea{
    background:var(--card); border:1px solid var(--line); border-radius:8px; padding:14px 16px;
    color:var(--text); font-family:'Inter'; font-size:0.95rem;
  }
  input:focus, textarea:focus{outline:none; border-color:var(--cyan);}
  textarea{resize:vertical; min-height:120px;}

  footer{
    text-align:center; padding:36px 6vw; color:var(--text-faint); font-size:0.85rem;
    border-top:1px solid var(--line); font-family:'IBM Plex Mono',monospace;
  }

  @media (max-width:840px){
    .nav-links{display:none;}
    .about-grid, .contact-wrap{grid-template-columns:1fr;}
    .project{grid-template-columns:1fr;}
    .project:nth-child(even) .project-visual{order:0;}
    .hack-card{grid-template-columns:1fr;}
    section{padding:80px 6vw;}
  }
</style>
</head>
<body>

<svg class="trace-bg" id="traceBg" xmlns="http://www.w3.org/2000/svg"></svg>

<nav>
  <div class="logo">PREETHI <span>N</span></div>
  <div class="nav-links">
    <a href="#about">About</a>
    <a href="#skills">Skills</a>
    <a href="#projects">Projects</a>
    <a href="#certs">Certificates</a>
    <a href="#contact">Contact</a>
  </div>
</nav>

<section class="hero" id="home">
  <div class="hero-tag mono">// cse_student.init()</div>
  <h1>Hi, I'm Preethi<span class="accent">.</span><br>I build with <span class="accent">AI</span> & code.</h1>
  <p class="role">Computer Science & Engineering student focused on AI, full‑stack development, and turning real‑world problems into working systems.</p>
  <div class="hero-actions">
    <a class="btn btn-primary" href="#projects">View My Projects</a>
    <a class="btn btn-outline" href="#contact">Contact Me</a>
  </div>
  <div class="hero-stats">
    <div class="stat"><b>CSE Student</b><span>2024 – 2028</span></div>
    <div class="stat"><b>AI / ML</b><span>Gen AI · RAG</span></div>
    <div class="stat"><b>Web Dev</b><span>Flask · Full‑Stack</span></div>
    <div class="stat"><b>8.77 CGPA</b><span>current</span></div>
  </div>
</section>

<section id="about">
  <div class="sec-head">
    <div class="eyebrow">About</div>
    <h2>The short version</h2>
  </div>
  <div class="about-grid">
    <div>
      <p>I'm a Computer Science and Engineering student passionate about software development, artificial intelligence, and building technology-driven solutions to real-world problems.</p>
      <p>I enjoy exploring emerging technologies, developing practical projects, participating in hackathons, and continuously improving my technical skills. My goal is to grow as a software developer while creating innovative and meaningful applications — the kind that actually get used, not just demoed.</p>
    </div>
    <div class="edu-card">
      <div class="eyebrow">Education</div>
      <h4>B.E. Computer Science and Engineering</h4>
      <div class="school">VSB College of Engineering Technical Campus, Coimbatore</div>
      <div class="meta"><span>2024 – 2028</span><span>CGPA 8.77</span></div>
    </div>
  </div>
</section>

<section id="skills">
  <div class="sec-head">
    <div class="eyebrow">Skills</div>
    <h2>What I work with</h2>
  </div>
  <div class="skills-grid">
    <div class="skill-card">
      <h4>Programming</h4>
      <div class="skill-tags">
        <span class="tag">Python</span><span class="tag">Java</span><span class="tag">C</span><span class="tag">JavaScript</span>
      </div>
    </div>
    <div class="skill-card">
      <h4>Web Development</h4>
      <div class="skill-tags">
        <span class="tag">HTML</span><span class="tag">CSS</span><span class="tag">JavaScript</span><span class="tag">Flask</span>
      </div>
    </div>
    <div class="skill-card">
      <h4>Database</h4>
      <div class="skill-tags">
        <span class="tag">MySQL</span><span class="tag">SQLite</span>
      </div>
    </div>
    <div class="skill-card">
      <h4>AI & Machine Learning</h4>
      <div class="skill-tags">
        <span class="tag">Generative AI</span><span class="tag">Machine Learning</span><span class="tag">RAG</span><span class="tag">Recommendation Systems</span><span class="tag">AI Chatbots</span>
      </div>
    </div>
    <div class="skill-card">
      <h4>Tools & Platforms</h4>
      <div class="skill-tags">
        <span class="tag">Git</span><span class="tag">GitHub</span><span class="tag">VS Code</span><span class="tag">Google Colab</span>
      </div>
    </div>
  </div>
</section>

<section id="projects">
  <div class="sec-head">
    <div class="eyebrow">Featured Projects</div>
    <h2>Things I've built</h2>
  </div>

  <div class="project">
    <div>
      <div class="project-index mono">01 / civic tech</div>
      <h3>CivicAssist AI</h3>
      <div class="subtitle">AI-Powered Government Scheme Recommendation System</div>
      <p class="desc">An intelligent platform that helps citizens discover government schemes relevant to their personal profile — using AI-based eligibility analysis, document verification, and a multilingual chatbot to simplify access to public benefits.</p>
      <div class="project-tech">
        <span class="tag">Python</span><span class="tag">Flask</span><span class="tag">MySQL</span><span class="tag">Generative AI</span><span class="tag">RAG</span><span class="tag">Multi-Agent AI</span><span class="tag">HTML/CSS/JS</span>
      </div>
      <ul class="project-features">
        <li>Personalized citizen profile & AI-based scheme matching</li>
        <li>Eligibility analysis and document verification</li>
        <li>Multilingual AI chatbot with personalized dashboard</li>
      </ul>
      <a class="link-btn" href="https://github.com/preethimoni890-hub" target="_blank">View Project ↗</a>
    </div>
    <div class="project-visual"><span class="glyph">🏛️</span></div>
  </div>

  <div class="project">
    <div class="project-visual"><span class="glyph">🌊</span></div>
    <div>
      <div class="project-index mono">02 / iot + ai</div>
      <h3>FloodWise AI</h3>
      <div class="subtitle">IoT & Generative AI-Assisted Smart Drain Monitoring System</div>
      <p class="desc">A smart flood and drainage monitoring solution combining IoT sensors with AI-based decision support — tracking water levels and rainfall to flag flooding risk before it becomes a crisis.</p>
      <div class="project-tech">
        <span class="tag">ESP32 IoT</span><span class="tag">Python</span><span class="tag">Flask</span><span class="tag">SQLite</span><span class="tag">Generative AI</span><span class="tag">HTML/CSS/JS</span>
      </div>
      <ul class="project-features">
        <li>Real-time water-level & rainfall detection</li>
        <li>Buzzer alerts and AI-assisted decision support</li>
        <li>Live web dashboard for flood-risk monitoring</li>
      </ul>
      <a class="link-btn" href="https://github.com/preethimoni890-hub" target="_blank">View Project ↗</a>
    </div>
  </div>

  <div class="project">
    <div>
      <div class="project-index mono">03 / optimization</div>
      <h3>AI-Powered Train Traffic Control</h3>
      <div class="subtitle">Maximizing Section Throughput Using Precise Train Traffic Control</div>
      <p class="desc">A technology-driven railway traffic management concept focused on improving section throughput through intelligent traffic control and optimized train movement.</p>
      <div class="project-tech">
        <span class="tag">AI/ML</span><span class="tag">Python</span><span class="tag">Data Analysis</span><span class="tag">Optimization</span>
      </div>
      <ul class="project-features">
        <li>Train scheduling and traffic optimization</li>
        <li>Improved section utilization, reduced congestion</li>
        <li>Intelligent, data-driven decision-making</li>
      </ul>
      <a class="link-btn" href="https://github.com/preethimoni890-hub" target="_blank">View Project ↗</a>
    </div>
    <div class="project-visual"><span class="glyph">🚆</span></div>
  </div>
</section>

<section id="hackathons">
  <div class="sec-head">
    <div class="eyebrow">Hackathons & Activities</div>
    <h2>Building under pressure</h2>
  </div>
  <div class="hack-card">
    <div>
      <h3>Prasunethon 2.0</h3>
      <div class="role mono">Participant / Project Contributor · 2026</div>
    </div>
    <div>
      <p style="color:var(--text-dim); margin-bottom:16px;">Worked on an AI-based solution concept and prepared project documentation, presentation, and technical approach for hackathon submission.</p>
      <div class="hack-tags">
        <span class="tag">AI-based Civic Assistance</span><span class="tag">Smart Flood Monitoring</span><span class="tag">Railway Traffic Optimization</span><span class="tag">AI/ML Solution Development</span>
      </div>
    </div>
  </div>
</section>

<section id="certs">
  <div class="sec-head">
    <div class="eyebrow">Certifications</div>
    <h2>Credentials</h2>
  </div>
  <div class="cert-grid">
    <div class="cert-card">
      <div class="cert-icon">📜</div>
      <h4>Advanced Diploma in Python Programming</h4>
      <div class="org">Certification Body</div>
      <div class="year mono">Add year</div>
    </div>
    <div class="cert-card">
      <div class="cert-icon">📜</div>
      <h4>Diploma in Computer Applications</h4>
      <div class="org">Certification Body</div>
      <div class="year mono">Add year</div>
    </div>
    <div class="cert-card">
      <div class="cert-icon">📜</div>
      <h4>Typing — English Lower</h4>
      <div class="org">Certification Body</div>
      <div class="year mono">Add year</div>
    </div>
  </div>
</section>

<section id="what-i-do">
  <div class="sec-head">
    <div class="eyebrow">What I Do</div>
    <h2>Where I add value</h2>
  </div>
  <div class="do-grid">
    <div class="do-card"><span class="icon">💻</span><h4>Software Development</h4><p>Developing practical applications using modern programming and web technologies.</p></div>
    <div class="do-card"><span class="icon">🤖</span><h4>Artificial Intelligence</h4><p>Exploring AI, Generative AI, RAG, recommendation systems and intelligent automation.</p></div>
    <div class="do-card"><span class="icon">🌐</span><h4>Web Development</h4><p>Building responsive and user-friendly web applications.</p></div>
    <div class="do-card"><span class="icon">🚀</span><h4>Problem Solving</h4><p>Turning real-world problems into practical technology-based solutions.</p></div>
  </div>
</section>

<section id="journey">
  <div class="sec-head">
    <div class="eyebrow">Learning Journey</div>
    <h2>From first year to graduation</h2>
  </div>
  <div class="timeline">
