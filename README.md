<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Kashid Kiyad – Aspiring AI Engineer</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@500;700;800&family=IBM+Plex+Sans:wght@400;500&display=swap" rel="stylesheet">
<style>
:root{
  color-scheme: light;
  --bg:#F1F5F4; --surface:#FFFFFF; --ink:#10232E; --muted:#51636C; --line:#CAD6D6;
  --accent:#0B6E6E; --mark:#E0A526; --on-accent:#FFFFFF;
  box-sizing:border-box;
  padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){
    color-scheme: dark;
    --bg:#0E1A20; --surface:#14262E; --ink:#E7EFEE; --muted:#9FB2B5; --line:#2A4048;
    --accent:#4FC3C0; --mark:#E0A526; --on-accent:#0E1A20;
  }
}
:root[data-theme="dark"]{
  color-scheme: dark;
  --bg:#0E1A20; --surface:#14262E; --ink:#E7EFEE; --muted:#9FB2B5; --line:#2A4048;
  --accent:#4FC3C0; --mark:#E0A526; --on-accent:#0E1A20;
}
html{scroll-padding-top:env(safe-area-inset-top,0px);scroll-behavior:smooth}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:400 1rem/1.6 "IBM Plex Sans",system-ui,-apple-system,"Segoe UI",sans-serif}
a{color:var(--accent)}
a:focus-visible{outline:3px solid var(--mark);outline-offset:3px;border-radius:2px}
.wrap{max-width:62rem;margin:0 auto;padding:0 1.25rem}
header.top{display:flex;justify-content:space-between;align-items:center;padding:1.25rem 0;gap:1rem;flex-wrap:wrap}
.logo{font:800 1.1rem "Bricolage Grotesque",system-ui,sans-serif;letter-spacing:-.01em}
nav a{margin-left:1.25rem;color:var(--ink);text-decoration:none;font-weight:500}
nav a:hover{color:var(--accent);text-decoration:underline}

.hero{padding:4rem 0 3.5rem;border-bottom:2px solid var(--ink)}
.hero h1{font:800 clamp(2.8rem,10vw,6.5rem)/.95 "Bricolage Grotesque",system-ui,sans-serif;letter-spacing:-.035em;margin:0 0 1.5rem}
.hero h1 span{display:block;background:linear-gradient(transparent 62%,var(--mark) 62%,var(--mark) 90%,transparent 90%);width:fit-content}
.hero p{max-width:38rem;font-size:1.15rem;color:var(--muted);margin:0 0 1.75rem}
.btns{display:flex;gap:.75rem;flex-wrap:wrap}
.btn{display:inline-block;padding:.75rem 1.25rem;border-radius:4px;font-weight:500;text-decoration:none;border:2px solid var(--ink);color:var(--ink)}
.btn.primary{background:var(--accent);border-color:var(--accent);color:var(--on-accent)}
.btn:hover{transform:translateY(-2px)}
.btn{transition:transform .15s}

section{padding:3.5rem 0;border-bottom:1px solid var(--line)}
h2{font:700 1.9rem/1.15 "Bricolage Grotesque",system-ui,sans-serif;letter-spacing:-.02em;margin:0 0 .5rem}
.sub{color:var(--muted);margin:0 0 2rem;max-width:40rem}

/* ledger-style project table */
.ledger{border-top:2px solid var(--ink)}
.row{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,2fr) minmax(0,1.2fr);gap:1.5rem;padding:1.4rem 0;border-bottom:1px solid var(--line)}
.row h3{font:700 1.2rem/1.25 "Bricolage Grotesque",system-ui,sans-serif;margin:0}
.row h3 small{display:block;font:400 .85rem "IBM Plex Sans",sans-serif;color:var(--muted);margin-top:.25rem}
.row p{margin:0}
.tags{display:flex;flex-wrap:wrap;gap:.4rem;align-content:flex-start}
.tags span{border:1px solid var(--line);background:var(--surface);padding:.1rem .55rem;border-radius:3px;font-size:.85rem}
@media (max-width:48rem){.row{grid-template-columns:1fr;gap:.6rem}}

.cols{display:grid;grid-template-columns:repeat(auto-fit,minmax(16rem,1fr));gap:2rem}
.cols h3{font:700 1.05rem "Bricolage Grotesque",sans-serif;margin:0 0 .6rem}
.cols ul{margin:0;padding-left:1.1rem}
.cols li{margin:.2rem 0}
.edu{border-left:4px solid var(--accent);padding-left:1rem}
.edu strong{display:block;font:700 1.15rem "Bricolage Grotesque",sans-serif}

footer{padding:2.5rem 0 3rem;color:var(--muted);font-size:.9rem}
@media (prefers-reduced-motion:reduce){html{scroll-behavior:auto}.btn{transition:none}}
</style>
</head>
<body>
<div class="wrap">
  <header class="top">
    <div class="logo">Kashid Kiyad</div>
    <nav aria-label="Main">
      <a href="#projects">Projects</a>
      <a href="#skills">Skills</a>
      <a href="#education">Education</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <main>
    <div class="hero">
      <h1>Kashid<span>Kiyad</span></h1>
      <p>Aspiring AI engineer reading for a BSc (Hons) in Artificial Intelligence at Kingston University (UK) through ESOFT Metro Campus. I build practical software and I’m looking for an internship where I can work on real-world projects.</p>
      <div class="btns">
        <a class="btn primary" href="#projects">See my projects</a>
        <a class="btn" href="https://www.linkedin.com/in/kashid-kiyad-a74488311/" target="_blank" rel="noopener">View LinkedIn</a>
      </div>
    </div>

    <section id="projects">
      <h2>Projects</h2>
      <p class="sub">A mix of working tools and coursework builds, from payroll software to voice assistants.</p>
      <div class="ledger">
        <div class="row">
          <h3>Student Registration System<small>Desktop app</small></h3>
          <p>A system for managing student registration and records, with database operations handled in MySQL.</p>
          <div class="tags"><span>C#</span><span>MySQL</span></div>
        </div>
        <div class="row">
          <h3>Leave Management System<small>Desktop app</small></h3>
          <p>An application for handling employee leave requests, with records stored and managed in MySQL.</p>
          <div class="tags"><span>C#</span><span>MySQL</span></div>
        </div>
        <div class="row">
          <h3>Ledger HRMS<small>Web app</small></h3>
          <p>A complete HR management system in a single file. Covers payroll, attendance, employee management and admin management.</p>
          <div class="tags"><span>HTML</span><span>CSS</span><span>JavaScript</span></div>
        </div>
        <div class="row">
          <h3>JARVIS-style AI assistant<small>AI tool</small></h3>
          <p>A desktop assistant you control by voice, with the Claude API handling its answers.</p>
          <div class="tags"><span>Python</span><span>Voice control</span><span>Claude API</span></div>
        </div>
        <div class="row">
          <h3>PrimeForce and ForceLink<small>Websites</small></h3>
          <p>Two websites for staffing and manpower companies.</p>
          <div class="tags"><span>HTML</span><span>CSS</span><span>JavaScript</span></div>
        </div>
        <div class="row">
          <h3>Payment gateway system<small>Backend</small></h3>
          <p>A payment gateway designed with PCI-DSS requirements in mind.</p>
          <div class="tags"><span>Java</span><span>Secure architecture</span></div>
        </div>
        <div class="row">
          <h3>Manpower review deck generator<small>Automation</small></h3>
          <p>A generator that produces a “Manpower Review Meeting” presentation for ExForce HR Solutions.</p>
          <div class="tags"><span>PowerPoint</span><span>HR reporting</span></div>
        </div>
        <div class="row">
          <h3>Dream Book Shop<small>HND coursework</small></h3>
          <p>A data analysis project on a real BNB book dataset, with charts, a unit-test suite, SOLID design and UML diagrams (use case, ER, class).</p>
          <div class="tags"><span>Python</span><span>pandas</span><span>matplotlib</span><span>unittest</span><span>pytest</span></div>
        </div>
        <div class="row">
          <h3>Doctor channelling system<small>HND coursework</small></h3>
          <p>A command-line booking app built on custom linked-list queues and stacks, with sorting and shortest-path algorithms.</p>
          <div class="tags"><span>Java</span><span>Data structures</span><span>Algorithms</span></div>
        </div>
      </div>
    </section>

    <section id="skills">
      <h2>Skills</h2>
      <p class="sub">What I use across my projects.</p>
      <div class="cols">
        <div><h3>Languages</h3><ul><li>C#</li><li>Python</li><li>Java</li><li>JavaScript</li><li>HTML and CSS</li><li>MySQL</li></ul></div>
        <div><h3>Data and testing</h3><ul><li>pandas and matplotlib</li><li>unittest and pytest</li><li>SOLID design principles</li><li>UML modelling</li></ul></div>
        <div><h3>Computing foundations</h3><ul><li>Data structures and algorithms</li><li>Discrete mathematics</li><li>Research skills</li><li>Communication</li><li>Microsoft Office 365</li></ul></div>
        <div><h3>Spoken languages</h3><ul><li>English (fluent)</li><li>Sinhala (fluent)</li><li>Tamil (fluent)</li></ul></div>
        <div><h3>Applied areas</h3><ul><li>AI-integrated applications</li><li>HR and staffing systems</li><li>Secure payment design</li></ul></div>
      </div>
    </section>

    <section id="education">
      <h2>Education</h2>
      <div class="edu">
        <strong>BSc (Hons) in Artificial Intelligence</strong>
        Kingston University (UK), studied at ESOFT Metro Campus, 2026–2027 (reading)
      </div>
      <div class="edu" style="margin-top:1.25rem">
        <strong>HND in Software Engineering</strong>
        ESOFT Metro Campus, 2024–2026, Pearson certified
      </div>
      <div class="edu" style="margin-top:1.25rem">
        <strong>Diploma in IT</strong>
        ESOFT Metro Campus, 2023–2024, Pearson certified
      </div>
      <div class="edu" style="margin-top:1.25rem">
        <strong>G.C.E. Advanced Level, Commerce stream</strong>
        Zahira College Colombo, 2026 (results pending)
      </div>
    </section>

    <section id="contact">
      <h2>Contact</h2>
      <p class="sub">I’m open to internship opportunities. Email me or message me on LinkedIn.</p>
      <div class="btns">
        <a class="btn primary" href="mailto:kashidkiyad@gmail.com">kashidkiyad@gmail.com</a>
        <a class="btn" href="https://www.linkedin.com/in/kashid-kiyad-a74488311/" target="_blank" rel="noopener">LinkedIn</a>
      </div>
    </section>
  </main>

  <footer>© 2026 Kashid Kiyad</footer>
</div>
</body>
</html>
