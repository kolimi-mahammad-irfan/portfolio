<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#080d18">
<meta name="description" content="Portfolio of Kolimi Mahammad Irfan — Computer Science and Engineering student, developer and project builder.">
<title>Kolimi Mahammad Irfan | 3D Developer Portfolio</title>
<style>
:root{color-scheme:dark;--bg:#080d18;--panel:#101a2b;--panel2:#0d1524;--text:#edf4ff;--muted:#9eacc2;--line:rgba(180,205,240,.15);--cyan:#62e6e0;--blue:#79aaff;--gold:#f3c879;--grid:rgba(150,190,230,.07);--card-glass:rgba(13,21,36,.88)}
body.light-mode{color-scheme:light;--bg:#f3f7fc;--panel:#ffffff;--panel2:#edf3fa;--text:#142238;--muted:#52647c;--line:rgba(33,58,90,.16);--cyan:#087f83;--blue:#315fa8;--gold:#9a6814;--grid:rgba(45,75,110,.075);--card-glass:rgba(255,255,255,.92)}
body.light-mode{background:radial-gradient(ellipse at 78% 8%,rgba(49,95,168,.12),transparent 35%),radial-gradient(ellipse at 8% 48%,rgba(8,127,131,.09),transparent 32%),var(--bg)}
body.light-mode:before{background-image:linear-gradient(var(--grid) 1px,transparent 1px),linear-gradient(90deg,var(--grid) 1px,transparent 1px)}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:radial-gradient(ellipse at 78% 8%,rgba(40,100,150,.18),transparent 35%),radial-gradient(ellipse at 8% 48%,rgba(31,83,111,.15),transparent 32%),var(--bg);color:var(--text);font-family:Inter,ui-sans-serif,system-ui,-apple-system,"Segoe UI",sans-serif;overflow-x:hidden}
body:before{content:"";position:fixed;inset:0;pointer-events:none;opacity:.18;background-image:linear-gradient(var(--grid) 1px,transparent 1px),linear-gradient(90deg,var(--grid) 1px,transparent 1px);background-size:54px 54px;mask-image:linear-gradient(to bottom,black,transparent 90%);z-index:-1}
a{color:inherit;text-decoration:none}.wrap{width:min(1120px,calc(100% - 40px));margin:auto}.topbar{height:76px;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid var(--line)}.brand{font-weight:850;letter-spacing:.08em;font-size:1rem}.brand span{color:var(--cyan)}nav{display:flex;gap:26px;align-items:center}nav a{font-size:.88rem;color:var(--muted);transition:.2s}nav a:hover{color:var(--cyan)}.menu{display:none;background:none;border:1px solid var(--line);color:var(--text);border-radius:8px;padding:8px 12px}
.theme-toggle{background:transparent;border:1px solid var(--line);color:var(--text);border-radius:8px;padding:9px 12px;min-height:40px;cursor:pointer;font:inherit;font-size:.82rem;font-weight:700;transition:.2s}
.theme-toggle:hover{border-color:var(--cyan);color:var(--cyan)}
body.light-mode .panel,body.light-mode .skill{background:linear-gradient(145deg,rgba(255,255,255,.96),rgba(237,243,250,.96))}
body.light-mode .tag,body.light-mode .stack span,body.light-mode .fact{background:rgba(20,34,56,.035);color:var(--text)}
body.light-mode .status{color:var(--muted)}
body.light-mode .face{background:linear-gradient(135deg,rgba(8,127,131,.10),rgba(49,95,168,.045));box-shadow:inset 0 0 45px rgba(8,127,131,.06)}
body.light-mode .float-card{box-shadow:0 16px 40px rgba(30,55,85,.12)}
.hero{min-height:650px;display:grid;grid-template-columns:1.08fr .92fr;align-items:center;gap:40px;padding:70px 0 80px}.eyebrow{color:var(--cyan);text-transform:uppercase;letter-spacing:.2em;font-size:.72rem;font-weight:800}.hero h1{font-size:clamp(2.7rem,6vw,5.6rem);line-height:.98;letter-spacing:-.065em;margin:18px 0 20px}.hero h1 span{color:var(--cyan);display:block}.intro{color:var(--muted);font-size:1.08rem;line-height:1.8;max-width:570px}.meta{display:flex;flex-wrap:wrap;gap:10px;margin:26px 0}.tag{border:1px solid var(--line);background:rgba(255,255,255,.035);border-radius:7px;padding:8px 11px;color:#c6d4e8;font-size:.78rem}.actions{display:flex;flex-wrap:wrap;gap:12px;margin-top:28px}.btn{display:inline-flex;align-items:center;justify-content:center;min-height:46px;padding:0 18px;border-radius:7px;font-weight:750;font-size:.9rem;border:1px solid var(--line);transition:transform .2s,border-color .2s,background .2s}.btn:hover{transform:translateY(-3px);border-color:var(--cyan)}.btn.primary{background:var(--cyan);color:#061318;border-color:var(--cyan)}.visual{height:440px;display:grid;place-items:center;perspective:1000px;position:relative}.orb{position:absolute;width:310px;height:310px;border-radius:50%;background:radial-gradient(circle at 35% 30%,rgba(98,230,224,.23),rgba(50,107,162,.09) 42%,transparent 70%);filter:blur(2px)}.cube-scene{width:250px;height:250px;perspective:800px;position:relative;z-index:1}.cube{width:100%;height:100%;position:relative;transform-style:preserve-3d;animation:rotate 18s linear infinite}.face{position:absolute;inset:0;border:1px solid rgba(98,230,224,.6);background:linear-gradient(135deg,rgba(98,230,224,.11),rgba(121,170,255,.035));box-shadow:inset 0 0 45px rgba(98,230,224,.08);display:grid;place-items:center;backdrop-filter:blur(3px)}.face strong{font-size:2.2rem;letter-spacing:.08em;color:var(--cyan)}.front{transform:translateZ(125px)}.back{transform:rotateY(180deg) translateZ(125px)}.right{transform:rotateY(90deg) translateZ(125px)}.left{transform:rotateY(-90deg) translateZ(125px)}.top{transform:rotateX(90deg) translateZ(125px)}.bottom{transform:rotateX(-90deg) translateZ(125px)}@keyframes rotate{from{transform:rotateX(-18deg) rotateY(0)}to{transform:rotateX(-18deg) rotateY(360deg)}}.float-card{position:absolute;padding:13px 16px;border:1px solid var(--line);background:var(--card-glass);border-radius:9px;box-shadow:0 16px 40px rgba(0,0,0,.25);font-size:.78rem;color:#c8d7e9;backdrop-filter:blur(12px)}.float-card b{display:block;color:var(--cyan);font-size:.9rem;margin-bottom:3px}.fc1{top:45px;right:0}.fc2{bottom:54px;left:0}.fc3{bottom:5px;right:12px}
section{padding:76px 0;border-top:1px solid var(--line)}.section-head{display:flex;align-items:end;justify-content:space-between;gap:20px;margin-bottom:32px}.section-head h2{font-size:clamp(1.8rem,4vw,2.7rem);letter-spacing:-.045em;margin:8px 0 0}.section-head p{color:var(--muted);max-width:430px;line-height:1.65;margin:0}.about-grid{display:grid;grid-template-columns:1.15fr .85fr;gap:18px}.panel{background:linear-gradient(145deg,rgba(18,30,49,.92),rgba(11,19,33,.92));border:1px solid var(--line);border-radius:13px;padding:25px}.panel p{color:var(--muted);line-height:1.8;margin:0}.facts{display:grid;grid-template-columns:1fr 1fr;gap:12px}.fact{padding:16px;border:1px solid var(--line);border-radius:9px;background:rgba(255,255,255,.025)}.fact small{display:block;color:var(--muted);font-size:.72rem;margin-bottom:8px}.fact strong{font-size:.92rem;line-height:1.4}
.skills{display:grid;grid-template-columns:repeat(4,1fr);gap:13px}.skill{border:1px solid var(--line);background:rgba(16,26,43,.75);padding:19px;border-radius:10px;transition:.25s}.skill:hover{transform:translateY(-5px);border-color:rgba(98,230,224,.55)}.skill .num{font-size:.72rem;color:var(--cyan);letter-spacing:.12em}.skill h3{font-size:1rem;margin:13px 0 6px}.skill p{font-size:.8rem;color:var(--muted);line-height:1.5;margin:0}
.projects{display:grid;grid-template-columns:repeat(2,1fr);gap:18px}.project{position:relative;overflow:hidden;min-height:275px;display:flex;flex-direction:column;justify-content:space-between}.project:after{content:"";position:absolute;width:190px;height:190px;border:1px solid rgba(98,230,224,.16);border-radius:50%;right:-65px;top:-70px;box-shadow:0 0 0 22px rgba(98,230,224,.025),0 0 0 46px rgba(98,230,224,.02)}.project-top{display:flex;justify-content:space-between;gap:15px;position:relative;z-index:1}.project-index{color:var(--cyan);font-size:.76rem;letter-spacing:.15em}.status{font-size:.7rem;color:#c4d7e8;border:1px solid var(--line);padding:6px 9px;border-radius:5px}.project h3{font-size:1.45rem;margin:25px 0 10px;letter-spacing:-.03em;position:relative;z-index:1}.project p{color:var(--muted);line-height:1.7;font-size:.9rem;max-width:490px;position:relative;z-index:1}.stack{display:flex;gap:7px;flex-wrap:wrap;margin:16px 0 20px;position:relative;z-index:1}.stack span{font-size:.7rem;color:#c8d6e9;background:rgba(255,255,255,.05);padding:6px 8px;border-radius:5px}.project-link{display:inline-flex;align-items:center;gap:9px;color:var(--cyan);font-weight:750;font-size:.84rem;position:relative;z-index:1}
.education{display:grid;grid-template-columns:10px 1fr;gap:18px}.timeline{width:2px;background:linear-gradient(var(--cyan),transparent);margin-left:4px}.edu-content h3{margin:0 0 8px;font-size:1.15rem}.edu-content p{margin:0;color:var(--muted);line-height:1.7}.contact-box{display:flex;align-items:center;justify-content:space-between;gap:25px;background:linear-gradient(115deg,rgba(98,230,224,.1),rgba(121,170,255,.055));border:1px solid rgba(98,230,224,.25);border-radius:14px;padding:30px}.contact-box h2{font-size:clamp(1.6rem,4vw,2.5rem);margin:0 0 8px;letter-spacing:-.04em}.contact-box p{color:var(--muted);margin:0;line-height:1.6}.email{color:var(--cyan);overflow-wrap:anywhere}.footer{padding:25px 0 35px;color:var(--muted);font-size:.78rem;display:flex;justify-content:space-between;gap:15px;flex-wrap:wrap}.reveal{opacity:0;transform:translateY(22px);transition:opacity .7s ease,transform .7s ease}.reveal.visible{opacity:1;transform:none}
@media(max-width:800px){.hero{grid-template-columns:1fr;padding-top:55px;gap:10px}.visual{height:360px}.cube-scene{width:205px;height:205px}.front{transform:translateZ(102px)}.back{transform:rotateY(180deg) translateZ(102px)}.right{transform:rotateY(90deg) translateZ(102px)}.left{transform:rotateY(-90deg) translateZ(102px)}.top{transform:rotateX(90deg) translateZ(102px)}.bottom{transform:rotateX(-90deg) translateZ(102px)}.about-grid{grid-template-columns:1fr}.skills{grid-template-columns:repeat(2,1fr)}.section-head{align-items:start;flex-direction:column}.contact-box{align-items:flex-start;flex-direction:column}}
@media(max-width:560px){.wrap{width:min(100% - 28px,1120px)}.topbar{height:66px}nav{display:none;position:absolute;top:66px;left:14px;right:14px;background:#101a2b;border:1px solid var(--line);border-radius:9px;padding:16px;flex-direction:column;align-items:flex-start;z-index:5}nav.open{display:flex}.menu{display:block}.hero{min-height:auto;padding:55px 0 60px}.hero h1{font-size:3.15rem}.visual{height:320px}.float-card{font-size:.7rem;padding:10px}.fc1{right:0}.fc2{left:0}.projects{grid-template-columns:1fr}.skills{grid-template-columns:1fr 1fr}.facts{grid-template-columns:1fr 1fr}.panel{padding:19px}section{padding:58px 0}.contact-box{padding:22px}}
@media(prefers-reduced-motion:reduce){html{scroll-behavior:auto}*,*:before,*:after{animation-duration:.01ms!important;animation-iteration-count:1!important;transition-duration:.01ms!important}.reveal{opacity:1;transform:none}}
</style>
</head>
<body>
<header class="wrap topbar">
  <a class="brand" href="#home" aria-label="Go to home">IRFAN<span>.</span></a>
  <nav id="nav" aria-label="Main navigation"><a href="#about">About</a><a href="#skills">Skills</a><a href="#projects">Projects</a><a href="#education">Education</a><a href="#contact">Contact</a></nav>
  <div style="display:flex;align-items:center;gap:9px">
    <button class="theme-toggle" id="themeToggle" type="button" aria-label="Switch to light mode">☀ Light</button>
    <button class="menu" id="menu" type="button" aria-expanded="false" aria-controls="nav">Menu</button>
  </div>
</header>
<main>
<div class="wrap">
<section class="hero" id="home" style="border:0">
  <div>
    <div class="eyebrow">Computer Science · Developer Portfolio</div>
    <h1>Kolimi Mahammad <span>Irfan.</span></h1>
    <p class="intro">I’m a Computer Science and Engineering student who enjoys turning practical problems into useful software. I explore web development, programming, connected systems and the efficient use of AI.</p>
    <div class="meta"><span class="tag">B.E. CSE · 2nd Year</span><span class="tag">Ballari, Karnataka</span><span class="tag">Project-focused</span></div>
    <div class="actions"><a class="btn primary" href="#projects">Explore my work ↗</a><a class="btn" href="mailto:kolimimahammadirfan.cse.rymec@gmail.com">Contact me</a></div>
  </div>
  <div class="visual" aria-label="Animated 3D cube with developer initials">
    <div class="orb"></div><div class="cube-scene"><div class="cube"><div class="face front"><strong>KM</strong></div><div class="face back"><strong>AI</strong></div><div class="face right"><strong>DEV</strong></div><div class="face left"><strong>CS</strong></div><div class="face top"><strong>{ }</strong></div><div class="face bottom"><strong>01</strong></div></div></div>
    <div class="float-card fc1"><b>BUILD</b>Ideas into projects</div><div class="float-card fc2"><b>LEARN</b>Code · Create · Improve</div><div class="float-card fc3"><b>FOCUS</b>Practical technology</div>
  </div>
</section>

<section id="about" class="reveal">
  <div class="section-head"><div><div class="eyebrow">01 / About</div><h2>A little about me</h2></div><p>Curious about technology, motivated by real-world problems, and focused on learning by building.</p></div>
  <div class="about-grid">
    <div class="panel"><p>I am pursuing a Bachelor of Engineering in Computer Science and Engineering. My project work has helped me explore programming fundamentals, embedded systems and application development. I’m interested in creating clear, practical solutions and using AI thoughtfully where it adds value.</p></div>
    <div class="facts"><div class="fact"><small>EDUCATION</small><strong>B.E. Computer Science & Engineering</strong></div><div class="fact"><small>CURRENT YEAR</small><strong>2nd Year</strong></div><div class="fact"><small>COLLEGE</small><strong>Rao Bahadur Y Mahabaleshwarappa College</strong></div><div class="fact"><small>LOCATION</small><strong>Ballari, Karnataka, India</strong></div></div>
  </div>
</section>

<section id="skills" class="reveal">
  <div class="section-head"><div><div class="eyebrow">02 / Toolkit</div><h2>Technologies & skills</h2></div><p>A growing toolkit across software development, programming and applied technology.</p></div>
  <div class="skills">
    <article class="skill"><span class="num">01</span><h3>HTML & CSS</h3><p>Responsive interfaces and web layouts.</p></article>
    <article class="skill"><span class="num">02</span><h3>JavaScript</h3><p>Interactive web experiences and application logic.</p></article>
    <article class="skill"><span class="num">03</span><h3>Python</h3><p>Programming, problem solving and backend exploration.</p></article>
    <article class="skill"><span class="num">04</span><h3>FastAPI</h3><p>Building and exploring Python API backends.</p></article>
    <article class="skill"><span class="num">05</span><h3>C Programming</h3><p>Core programming and data structures.</p></article>
    <article class="skill"><span class="num">06</span><h3>Flutter</h3><p>Cross-platform application development.</p></article>
    <article class="skill"><span class="num">07</span><h3>Efficient Use of AI</h3><p>Applying AI as a practical development aid.</p></article>
    <article class="skill"><span class="num">08</span><h3>Problem Solving</h3><p>Breaking problems into logical steps.</p></article>
  </div>
</section>

<section id="projects" class="reveal">
  <div class="section-head"><div><div class="eyebrow">03 / Selected work</div><h2>Projects I’ve worked on</h2></div><p>A focused selection of implemented academic projects. No made-up metrics or client claims.</p></div>
  <div class="projects">
    <article class="panel project">
      <div><div class="project-top"><span class="project-index">PROJECT 01</span><span class="status">Implemented project</span></div><h3>Smart Parking Management System</h3><p>An Arduino-based parking system designed to detect vehicle presence, manage parking slots and display availability. The build uses sensors and a servo-controlled entry mechanism.</p><div class="stack"><span>Arduino Uno</span><span>IR Sensors</span><span>Servo Motor</span><span>LCD</span><span>C/C++</span></div></div>
      <a class="project-link" href="mailto:kolimimahammadirfan.cse.rymec@gmail.com?subject=Smart%20Parking%20Project">Discuss this project ↗</a>
    </article>
    <article class="panel project">
      <div><div class="project-top"><span class="project-index">PROJECT 02</span><span class="status">Implemented academic project</span></div><h3>If-Else Crop Recommendation System</h3><p>A rule-based crop recommendation project that uses soil type and environmental inputs such as temperature, humidity and rainfall to suggest suitable crops through conditional logic.</p><div class="stack"><span>C Programming</span><span>If-Else Logic</span><span>Rule-based System</span></div></div>
      <a class="project-link" href="mailto:kolimimahammadirfan.cse.rymec@gmail.com?subject=Crop%20Recommendation%20Project">Discuss this project ↗</a>
    </article>
    <article class="panel project">
      <div><div class="project-top"><span class="project-index">PROJECT 03</span><span class="status">Project</span></div><h3>Canal Bin</h3><p>A canal-side waste collection concept focused on helping collect and manage floating or nearby waste, supporting cleaner waterways and better waste handling.</p><div class="stack"><span>Waste Management</span><span>Environmental Solution</span><span>Project Design</span></div></div>
      <a class="project-link" href="mailto:kolimimahammadirfan.cse.rymec@gmail.com?subject=Canal%20Bin%20Project">Discuss this project ↗</a>
    </article>
    <article class="panel project">
      <div><div class="project-top"><span class="project-index">PROJECT 04</span><span class="status">Project</span></div><h3>RFID-Based Attendance System</h3><p>An attendance tracking system that uses RFID cards or tags to identify users and record attendance electronically, reducing the need for manual attendance marking.</p><div class="stack"><span>RFID</span><span>Embedded Systems</span><span>Attendance Tracking</span></div></div>
      <a class="project-link" href="mailto:kolimimahammadirfan.cse.rymec@gmail.com?subject=RFID%20Attendance%20System">Discuss this project ↗</a>
    </article>
  </div>
</section>

<section id="education" class="reveal">
  <div class="section-head"><div><div class="eyebrow">04 / Education</div><h2>Learning journey</h2></div></div>
  <div class="panel education"><div class="timeline"></div><div class="edu-content"><h3>Bachelor of Engineering — Computer Science and Engineering</h3><p><strong>Rao Bahadur Y Mahabaleshwarappa College, Ballari</strong><br>Currently pursuing 2nd year. Building a foundation in programming, software development and practical engineering projects.</p></div></div>
</section>

<section id="contact" class="reveal">
  <div class="contact-box"><div><div class="eyebrow">05 / Get in touch</div><h2>Let’s connect.</h2><p>For project discussions, collaboration or professional enquiries, reach me by email.</p><p style="margin-top:12px"><a class="email" href="mailto:kolimimahammadirfan.cse.rymec@gmail.com">kolimimahammadirfan.cse.rymec@gmail.com ↗</a></p></div><a class="btn primary" href="mailto:kolimimahammadirfan.cse.rymec@gmail.com">Send an email</a></div>
</section>
<footer class="footer"><span>© <span id="year"></span> Kolimi Mahammad Irfan</span><span>Designed with code, curiosity & purpose.</span><a href="#home">Back to top ↑</a></footer>
</div>
</main>
<script>
const menu=document.getElementById('menu'),nav=document.getElementById('nav');
menu.addEventListener('click',()=>{const open=nav.classList.toggle('open');menu.setAttribute('aria-expanded',String(open));});
const themeToggle=document.getElementById('themeToggle');
function setTheme(mode){
  const light=mode==='light';
  document.body.classList.toggle('light-mode',light);
  themeToggle.textContent=light?'☾ Dark':'☀ Light';
  themeToggle.setAttribute('aria-label',light?'Switch to dark mode':'Switch to light mode');
  try{localStorage.setItem('irfan-portfolio-theme',mode);}catch(e){}
}
let savedTheme='dark';
try{savedTheme=localStorage.getItem('irfan-portfolio-theme')||'dark';}catch(e){}
setTheme(savedTheme);
themeToggle.addEventListener('click',()=>setTheme(document.body.classList.contains('light-mode')?'dark':'light'));
nav.querySelectorAll('a').forEach(a=>a.addEventListener('click',()=>{nav.classList.remove('open');menu.setAttribute('aria-expanded','false');}));
document.getElementById('year').textContent=new Date().getFullYear();
const items=document.querySelectorAll('.reveal');
if('IntersectionObserver' in window && !window.matchMedia('(prefers-reduced-motion: reduce)').matches){
 const observer=new IntersectionObserver(entries=>entries.forEach(entry=>{if(entry.isIntersecting){entry.target.classList.add('visible');observer.unobserve(entry.target);}}),{threshold:.12});
 items.forEach(item=>observer.observe(item));
}else{items.forEach(item=>item.classList.add('visible'));}
</script>
</body>
</html>
