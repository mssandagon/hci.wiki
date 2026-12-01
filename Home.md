<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Sample professional portfolio for a BSIT or BSCS student.">
<title>Jose Mari Sandagon | IT Student Portfolio</title>
<style>
:root{--navy:#14263d;--blue:#245b83;--teal:#18a69d;--ink:#26364a;--muted:#68788b;--bg:#f4f7fa;--white:#fff;--line:#e1e8ef;--pale:#eaf6f5}
*{box-sizing:border-box;scroll-behavior:smooth}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.7 "Segoe UI",Arial,sans-serif}
a{color:inherit}
header{background:var(--navy);color:#fff;position:sticky;top:0;z-index:10;box-shadow:0 3px 15px #10223822}
.nav{max-width:1120px;margin:auto;padding:15px 24px;display:flex;align-items:center;justify-content:space-between;gap:18px}
.brand{font-weight:800;letter-spacing:1px}.brand span{color:#70d8d0}
nav{display:flex;gap:21px;flex-wrap:wrap}nav a{text-decoration:none;color:#e8eff6;font-size:.9rem;font-weight:600}nav a:hover{color:#70d8d0}
.hero{background:linear-gradient(120deg,#14263d,#245b83);color:#fff;padding:76px 24px}
.hero-inner{max-width:1072px;margin:auto;display:grid;grid-template-columns:1.5fr .7fr;gap:45px;align-items:center}
.kicker,.eyebrow{color:#71d8d0;text-transform:uppercase;font-size:.76rem;font-weight:800;letter-spacing:2px}
h1{font-size:clamp(2.5rem,5vw,4.2rem);line-height:1.08;letter-spacing:-1.5px;margin:12px 0}
.hero p{max-width:680px;color:#e0e9f2;margin:18px 0 27px}
.btn{display:inline-block;background:var(--teal);color:#092f37;text-decoration:none;font-weight:800;padding:11px 19px;border-radius:7px}.btn:hover{background:#75ded6}
.profile{background:#ffffff12;border:1px solid #ffffff35;border-radius:17px;padding:27px;text-align:center}
.avatar{height:112px;width:112px;margin:0 auto 15px;border-radius:50%;display:grid;place-items:center;background:#d9f4f1;color:var(--navy);font-size:2.5rem;font-weight:800}
.profile h2{font-size:1.2rem;margin:5px 0}.profile p{margin:0;font-size:.9rem}
main{max-width:1072px;margin:auto;padding:18px 24px 65px}
section{padding:38px 0 10px;scroll-margin-top:78px}
.section-head{margin-bottom:20px}.section-head .eyebrow{color:var(--teal)}.section-head h2{color:var(--navy);font-size:1.8rem;margin:2px 0}.section-head p{color:var(--muted);margin:3px 0}
.card{background:var(--white);border:1px solid var(--line);border-radius:12px;padding:23px;box-shadow:0 5px 18px #14263d08}
.card p:first-child{margin-top:0}.card p:last-child{margin-bottom:0}
.two-col{display:grid;grid-template-columns:1.15fr .85fr;gap:17px}
.info-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:12px;margin-top:19px}
.info{background:#f1f6fa;padding:11px 14px;border-radius:8px}.info b{display:block;color:var(--blue);font-size:.72rem;text-transform:uppercase;letter-spacing:.7px}.info span{font-weight:600}
ul.clean{padding-left:19px;margin:8px 0}li{margin:5px 0}
.skill-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}
.skill h3,.project h3,.experience h3{margin:0 0 5px;color:var(--navy);font-size:1.04rem}
.skill p,.project p,.experience p{margin:0;color:var(--muted);font-size:.92rem}
.tags{display:flex;flex-wrap:wrap;gap:7px;margin-top:13px}.tag{background:var(--pale);color:#08776f;padding:3px 9px;border-radius:20px;font-size:.75rem;font-weight:700}
.timeline{display:grid;gap:14px}
.experience{border-left:3px solid var(--teal);padding:2px 0 3px 18px}
.meta{color:var(--teal);font-size:.8rem;font-weight:800;letter-spacing:.3px;margin-bottom:5px}
.project-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:15px}
.project{border-top:3px solid var(--teal)}
.project .role{font-size:.8rem;color:var(--blue);font-weight:800;margin:8px 0}
.project ul{font-size:.9rem;margin:8px 0 0;padding-left:19px}
.presentation-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:14px}
.contact{display:flex;justify-content:space-between;align-items:center;gap:20px}
.contact p{color:var(--muted);margin:4px 0}
.links{display:flex;gap:9px;flex-wrap:wrap}.links a{border:1px solid #cbd9e5;color:var(--blue);padding:8px 12px;border-radius:7px;text-decoration:none;font-weight:700;font-size:.88rem}.links a:hover{background:#eaf5f7;border-color:var(--teal)}
.note{font-size:.84rem;color:var(--muted);background:#fff8e8;border:1px solid #f0dfb9;border-radius:8px;padding:12px 15px;margin-top:16px}
.back{display:block;text-align:center;margin:28px auto 0;color:var(--blue);font-weight:700;text-decoration:none}
footer{background:var(--navy);color:#dce7f1;text-align:center;padding:22px 15px;font-size:.85rem}footer p{margin:3px}
@media(max-width:760px){.nav{flex-direction:column}nav{justify-content:center;gap:10px 16px}.hero{padding:55px 22px}.hero-inner,.two-col{grid-template-columns:1fr}.profile{max-width:340px}.skill-grid{grid-template-columns:repeat(2,1fr)}.contact{align-items:flex-start;flex-direction:column}}
@media(max-width:520px){.skill-grid,.project-grid,.presentation-grid,.info-grid{grid-template-columns:1fr}main{padding-left:18px;padding-right:18px}nav a{font-size:.82rem}.card{padding:18px}}
</style>
</head>
<body>
<header id="top"><div class="nav">
  <div class="brand">JOSEMARI<span>SANDAGON.DEV</span></div>
  <nav aria-label="Main navigation">
    <a href="#home">Home</a><a href="#about">About</a><a href="#skills">Skills</a>
    <a href="#experience">Experience</a><a href="#projects">Projects</a><a href="#research">Research</a><a href="#contact">Contact</a>
  </nav>
</div></header>

<section class="hero" id="home"><div class="hero-inner">
  <div>
    <div class="kicker">BSIT Student · Aspiring IT Professional</div>
    <h1>Hi,I'm Jose Mari <br>Sandagon.</h1>
    <p>I'm a fourth-year Information Technology student interested in web development, database systems, and practical technology solutions. I enjoy working with teams, learning new tools, and turning ideas into useful applications.</p>
    <a class="btn" href="#projects">View My Projects</a>
  </div>
  <div class="profile"><div class="avatar">AR</div><h2>Jose Mari Sandagon </h2><p>BS Information Technology</p><p>Web Developer · Team Collaborator</p></div>
</div></section>

<main>
<section id="about">
  <div class="section-head"><div class="eyebrow">Introduction</div><h2>About Me</h2><p>A brief overview of my academic background and career direction.</p></div>
  <div class="two-col">
    <div class="card">
      <p>I am a motivated BSIT student at <strong>Sample State University</strong>, with a growing foundation in software development, information management, and IT support. Through coursework and collaborative projects, I have practiced analyzing user needs, planning application features, developing prototypes, testing solutions, and presenting technical work.</p>
      <p>I value clear communication, accountability, continuous learning, and teamwork. My goal is to begin my career as a junior web or software developer and contribute to technology projects that solve real-world problems.</p>
    </div>
    <div class="card">
      <div class="info-grid" style="margin-top:0">
        <div class="info"><b>Program</b><span>BSIT</span></div>
        <div class="info"><b>Year Level</b><span>4th Year</span></div>
        <div class="info"><b>University</b><span>Sample State University</span></div>
        <div class="info"><b>Location</b><span>Philippines</span></div>
        <div class="info"><b>Career Interest</b><span>Web / Software Development</span></div>
        <div class="info"><b>Availability</b><span>OJT / Internship</span></div>
      </div>
    </div>
  </div>
</section>

<section id="skills">
  <div class="section-head"><div class="eyebrow">Capabilities</div><h2>Technical & Professional Skills</h2><p>Practical skills developed through classes, independent learning, and team-based activities.</p></div>
  <div class="skill-grid">
    <div class="card skill"><h3>Web Development</h3><p>Create structured, responsive web pages and basic interactive features.</p><div class="tags"><span class="tag">HTML5</span><span class="tag">CSS3</span><span class="tag">JavaScript</span></div></div>
    <div class="card skill"><h3>Programming</h3><p>Write and debug beginner-to-intermediate programs using structured logic.</p><div class="tags"><span class="tag">Python</span><span class="tag">Java</span><span class="tag">Problem Solving</span></div></div>
    <div class="card skill"><h3>Database Management</h3><p>Design simple relational tables, write queries, and maintain organized records.</p><div class="tags"><span class="tag">MySQL</span><span class="tag">SQL</span><span class="tag">ERD</span></div></div>
    <div class="card skill"><h3>Systems Analysis</h3><p>Gather requirements, map workflows, and document system specifications.</p><div class="tags"><span class="tag">Use Cases</span><span class="tag">DFD</span><span class="tag">UML</span></div></div>
    <div class="card skill"><h3>Testing & Documentation</h3><p>Prepare test cases, record issues, and write clear technical documentation.</p><div class="tags"><span class="tag">Test Cases</span><span class="tag">User Guides</span><span class="tag">QA Basics</span></div></div>
    <div class="card skill"><h3>Productivity Tools</h3><p>Prepare reports, presentations, project schedules, and collaborative documents.</p><div class="tags"><span class="tag">MS Office</span><span class="tag">Google Workspace</span><span class="tag">GitHub</span></div></div>
  </div>
  <div class="card" style="margin-top:14px"><strong>Professional skills</strong><div class="tags"><span class="tag">Team Collaboration</span><span class="tag">Communication</span><span class="tag">Time Management</span><span class="tag">Critical Thinking</span><span class="tag">Research</span><span class="tag">Problem Solving</span><span class="tag">Adaptability</span><span class="tag">Presentation</span></div></div>
</section>

<section id="experience">
  <div class="section-head"><div class="eyebrow">Learning through practice</div><h2>Relevant Experience</h2><p>Examples of academic, team, and workplace-readiness experience.</p></div>
  <div class="card timeline">
    <div class="experience">
      <div class="meta">ACADEMIC TEAM EXPERIENCE · 2025–2026</div>
      <h3>Student Project Team Member</h3>
      <p><strong>Sample State University</strong></p>
      <ul class="clean">
        <li>Collaborated with four classmates to plan and develop a prototype for a web-based student services system.</li>
        <li>Helped identify user requirements, divide tasks, track progress, and coordinate project milestones.</li>
        <li>Contributed to interface development, database planning, testing, and preparation of project documentation.</li>
        <li>Used shared documents and GitHub to coordinate files, review changes, and communicate updates.</li>
      </ul>
    </div>
    <div class="experience">
      <div class="meta">RESEARCH EXPERIENCE · 2025–2026</div>
      <h3>Undergraduate Research Team Member</h3>
      <p><strong>Course Research Project</strong></p>
      <ul class="clean">
        <li>Assisted in reviewing related literature and identifying the problem, objectives, and scope of a technology-focused study.</li>
        <li>Helped prepare survey questions, organize responses, and summarize findings using tables and charts.</li>
        <li>Contributed to research writing, formatting, proofreading, and preparation of the final presentation.</li>
        <li>Practiced responsible use of sources, proper citation, data privacy, and academic integrity.</li>
      </ul>
    </div>
    <div class="experience">
      <div class="meta">OJT / INTERNSHIP · SAMPLE EXPERIENCE</div>
      <h3>IT Support / Web Development Intern</h3>
      <p><strong>ABC Solutions — Sample Company</strong> |  OJT Trainee</p>
      <ul class="clean">
        <li>Assisted staff with basic computer setup, software installation, printer connectivity, and routine troubleshooting.</li>
        <li>Updated website content and checked pages for broken links, formatting issues, and usability concerns.</li>
        <li>Recorded support requests, documented completed tasks, and escalated issues beyond assigned responsibilities.</li>
        <li>Followed workplace procedures for professional communication, data confidentiality, and responsible use of equipment.</li>
      </ul>
    </div>
    <div class="experience">
      <div class="meta">PRESENTATION & COMMUNICATION · 2024–2026</div>
      <h3>Project Presenter</h3>
      <p><strong>Class Demonstrations and Project Defenses</strong></p>
      <ul class="clean">
        <li>Presented system objectives, features, workflows, and results to instructors and classmates.</li>
        <li>Prepared slide decks and live demonstrations, explained technical concepts in clear language, and answered questions.</li>
        <li>Used feedback from presentations to refine project features and improve documentation.</li>
      </ul>
    </div>
  </div>
  <div class="note"><strong>Sample-content reminder:</strong> The OJT company, duties, dates, and experience above are illustrative examples. Replace them with your actual internship or practicum details. If you have not completed OJT, rename this entry to “OJT Preparation” and list relevant training or expected responsibilities instead.</div>
</section>

<section id="projects">
  <div class="section-head"><div class="eyebrow">Selected academic work</div><h2>Projects & Team Collaboration</h2><p>Sample projects that demonstrate planning, development, teamwork, and testing.</p></div>
  <div class="project-grid">
    <article class="card project">
      <div class="eyebrow">PROJECT 01 · TEAM OF 4</div><h3>Campus Student Services Portal</h3>
      <div class="role">Role: Front-End Developer & Documentation Support</div>
      <p>A responsive web prototype where students can view announcements, submit service requests, and check request status.</p>
      <ul><li>Worked with teammates to define features and user flows.</li><li>Built page layouts using HTML and CSS.</li><li>Helped test navigation and document user requirements.</li></ul>
      <div class="tags"><span class="tag">HTML</span><span class="tag">CSS</span><span class="tag">JavaScript</span></div>
    </article>
    <article class="card project">
      <div class="eyebrow">PROJECT 02 · TEAM OF 3</div><h3>Inventory Management System</h3>
      <div class="role">Role: Database Designer & Tester</div>
      <p>A basic system concept for recording products, monitoring stock levels, and generating inventory summaries.</p>
      <ul><li>Designed sample database tables and relationships.</li><li>Prepared test scenarios for adding, editing, and searching records.</li><li>Coordinated findings and revisions with the development team.</li></ul>
      <div class="tags"><span class="tag">MySQL</span><span class="tag">SQL</span><span class="tag">System Testing</span></div>
    </article>
    <article class="card project">
      <div class="eyebrow">PROJECT 03 · INDIVIDUAL</div><h3>Personal Portfolio Website</h3>
      <div class="role">Role: Designer & Developer</div>
      <p>A professional portfolio website presenting academic background, technical skills, projects, and contact information.</p>
      <ul><li>Organized content into clear website sections.</li><li>Applied responsive layouts and consistent visual styling.</li><li>Added internal navigation and accessible link labels.</li></ul>
      <div class="tags"><span class="tag">HTML5</span><span class="tag">CSS3</span><span class="tag">Responsive Design</span></div>
    </article>
    <article class="card project">
      <div class="eyebrow">PROJECT 04 · PROGRAMMING</div><h3>Python Student Grade Analyzer</h3>
      <div class="role">Role: Programmer</div>
      <p>A command-line program that accepts student scores, calculates averages, and displays corresponding grade results.</p>
      <ul><li>Applied variables, conditions, loops, and functions.</li><li>Validated user input and handled basic errors.</li><li>Tested sample data to check calculation accuracy.</li></ul>
      <div class="tags"><span class="tag">Python</span><span class="tag">Logic</span><span class="tag">Testing</span></div>
    </article>
  </div>
</section>

<section id="research">
  <div class="section-head"><div class="eyebrow">Academic inquiry</div><h2>Research & Presentation</h2><p>Sample research and communication contributions.</p></div>
  <div class="presentation-grid">
    <div class="card">
      <h3>Sample Research Study</h3>
      <p><strong>“Usability Evaluation of a Web-Based Student Services Portal”</strong></p>
      <p style="margin-top:9px">A sample undergraduate study exploring how students evaluate the usability, accessibility, and usefulness of an online campus service prototype.</p>
      <ul class="clean"><li>Reviewed related studies and summarized key findings.</li><li>Helped prepare a user feedback questionnaire.</li><li>Organized responses and summarized usability observations.</li><li>Contributed to the conclusion and recommendations.</li></ul>
    </div>
    <div class="card">
      <h3>Presentation Contributions</h3>
      <ul class="clean">
        <li>Research proposal presentation and problem justification.</li>
        <li>System analysis and design walkthrough using diagrams.</li>
        <li>Prototype demonstration and explanation of key features.</li>
        <li>Final project presentation, question-and-answer session, and response to panel feedback.</li>
      </ul>
      <p style="margin-top:12px"><strong>Strengths:</strong> organized slides, clear explanations, teamwork, and professional communication.</p>
    </div>
  </div>
</section>

<section id="education">
  <div class="section-head"><div class="eyebrow">Academic background</div><h2>Education & Development</h2></div>
  <div class="card">
    <div class="meta">2022–PRESENT · EXPECTED GRADUATION 2026</div>
    <h3 style="margin:0;color:var(--navy)">Bachelor of Science in Information Technology</h3>
    <p style="margin:3px 0;color:var(--muted)">Sample State University · Philippines</p>
    <p>Relevant coursework: Web Development, Object-Oriented Programming, Database Management, Systems Analysis and Design, Software Engineering, Networking, Information Assurance, and Research Methods.</p>
    <hr style="border:0;border-top:1px solid var(--line);margin:18px 0">
    <strong>Professional Development</strong>
    <ul class="clean"><li>Introductory training in web development and responsive design.</li><li>Class workshops on software testing, documentation, and version control.</li><li>Academic seminars on cybersecurity awareness, data privacy, and responsible technology use.</li></ul>
  </div>
</section>

<section id="contact">
  <div class="section-head"><div class="eyebrow">Get in touch</div><h2>Contact</h2><p>I'm open to OJT opportunities, internships, collaboration, and entry-level opportunities.</p></div>
  <div class="card contact">
    <div><strong>Jose Mari Sandagon</strong><p>Email: alex.rivera@example.com</p><p>Location: Philippines</p></div>
    <div class="links"><a href="mailto:alex.rivera@example.com">Email Me</a><a href="https://github.com/" target="_blank" rel="noopener">GitHub</a><a href="https://www.linkedin.com/" target="_blank" rel="noopener">LinkedIn</a></div>
  </div>
  <div class="note">Before publishing, replace the sample name, school, dates, contact details, project descriptions, and OJT information. Add only skills and accomplishments you can confidently discuss in an interview.</div>
</section>
<a class="back" href="#top">Back to top ↑</a>
</main>
<footer><p>© 2026 Jose Mari Sandagon · BSIT Student Portfolio</p><p>Designed with HTML5 and Internal CSS</p></footer>
</body>
</html>
