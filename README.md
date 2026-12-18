# nataliekikotova.github.io
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Natálie Kikoťová – Homepage</title>
<meta name="description" content="Personal homepage and CV of Natálie Kikoťová">
<style>
  :root {
    --bg: #fdf8f4;
    --card: #ffffff;
    --text: #2d2a3e;
    --muted: #6b6880;
    --primary: #5b3e96;
    --accent: #e8608a;
    --soft: #f1e9fb;
    --line: #eadff5;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; }
  body {
    font-family: "Segoe UI", system-ui, -apple-system, Helvetica, Arial, sans-serif;
    background: var(--bg);
    color: var(--text);
    line-height: 1.7;
  }
  a { color: var(--primary); text-decoration: none; border-bottom: 1px solid transparent; transition: .2s; }
  a:hover { color: var(--accent); border-color: var(--accent); }

  nav {
    position: sticky; top: 0; z-index: 10;
    background: rgba(255,255,255,.9); backdrop-filter: blur(8px);
    border-bottom: 1px solid var(--line);
    display: flex; justify-content: center; flex-wrap: wrap; gap: 1.4rem;
    padding: .9rem 1rem;
  }
  nav a { font-weight: 600; font-size: .95rem; color: var(--text); }

  header {
    background: linear-gradient(135deg, #5b3e96 0%, #b0539f 55%, #e8608a 100%);
    color: #fff; text-align: center; padding: 4.5rem 1.5rem 5rem;
  }
  .photo {
    width: 170px; height: 170px; border-radius: 50%;
    object-fit: cover; border: 5px solid rgba(255,255,255,.8);
    box-shadow: 0 8px 24px rgba(0,0,0,.25);
    background: #d9c9f0; margin-bottom: 1.2rem;
  }
  header h1 { font-size: 2.4rem; letter-spacing: .5px; }
  header p { font-size: 1.15rem; opacity: .92; margin-top: .4rem; }

  main { max-width: 860px; margin: -2.5rem auto 3rem; padding: 0 1.2rem; }
  section {
    background: var(--card); border-radius: 16px;
    padding: 2rem 2.2rem; margin-bottom: 1.6rem;
    box-shadow: 0 4px 18px rgba(91,62,150,.08);
  }
  h2 {
    color: var(--primary); font-size: 1.5rem; margin-bottom: 1rem;
    padding-bottom: .4rem; border-bottom: 3px solid var(--accent);
    display: inline-block;
  }
  p + p { margin-top: .8rem; }
  .item { padding: .9rem 0; border-bottom: 1px dashed var(--line); }
  .item:last-child { border-bottom: none; }
  .item h3 { font-size: 1.05rem; color: var(--text); }
  .meta { color: var(--muted); font-size: .92rem; }
  .tag {
    display: inline-block; background: var(--soft); color: var(--primary);
    padding: .15rem .7rem; border-radius: 999px; font-size: .82rem;
    font-weight: 600; margin: .2rem .3rem .2rem 0;
  }
  .date { color: var(--accent); font-weight: 700; margin-right: .5rem; }
  footer { text-align: center; color: var(--muted); font-size: .88rem; padding: 2rem 1rem 3rem; }
  @media (max-width: 600px) {
    header h1 { font-size: 1.8rem; }
    section { padding: 1.4rem 1.2rem; }
  }
</style>
</head>
<body>

<nav>
  <a href="#bio">Bio</a>
  <a href="#news">News</a>
  <a href="#experience">Experience</a>
  <a href="#education">Education</a>
  <a href="#projects">Projects</a>
  <a href="#publications">Publications</a>
  <a href="#skills">Skills</a>
  <a href="#contact">Contact</a>
</nav>

<header>
  <!-- Upload a photo to the repo (e.g. photo.jpg) and keep this line -->
  <img class="photo" src="photo.jpg" alt="Portrait of Natálie Kikoťová">
  <h1>Natálie Kikoťová</h1>
  <p>[Your job title / field] · [Your institution or company] · London, UK</p>
</header>

<main>

  <section id="bio">
    <h2>Bio</h2>
    <p>Hi, I'm Natálie! I'm a [your role] based in London, working on [your main topic or field]. I'm especially interested in [interest 1], [interest 2] and [interest 3].</p>
    <p>Before moving to London, I [short background, e.g. studied at ... in ...]. Away from the keyboard you'll find me [hobby 1], [hobby 2] or [hobby 3].</p>
  </section>

  <section id="news">
    <h2>News &amp; Events</h2>
    <div class="item">
      <span class="date">[Month Year]</span>
      <strong>[Headline, e.g. Talk at ... conference]</strong>
      <p class="meta">[One-sentence description.]</p>
    </div>
    <div class="item">
      <span class="date">[Month Year]</span>
      <strong>[Another update]</strong>
      <p class="meta">[One-sentence description.]</p>
    </div>
  </section>

  <section id="experience">
    <h2>Experience</h2>
    <div class="item">
      <h3>[Job title] – [Organisation]</h3>
      <p class="meta">[Start year] – Present · London, UK</p>
      <p>[One or two sentences on what you do and achieved.]</p>
    </div>
    <div class="item">
      <h3>[Previous job title] – [Organisation]</h3>
      <p class="meta">[Start year] – [End year]</p>
      <p>[Short description.]</p>
    </div>
  </section>

  <section id="education">
    <h2>Education</h2>
    <div class="item">
      <h3>[Degree, e.g. MSc ...] – [University]</h3>
      <p class="meta">[Start year] – [End year]</p>
    </div>
    <div class="item">
      <h3>[Degree, e.g. BA ...] – [University]</h3>
      <p class="meta">[Start year] – [End year]</p>
    </div>
  </section>

  <section id="projects">
    <h2>Projects</h2>
    <div class="item">
      <h3>[Project name]</h3>
      <p class="meta">Role: [your role] · [Funder / team, if any]</p>
      <p>[What the project is about.] <a href="#">Project website</a></p>
    </div>
    <div class="item">
      <h3>[Project name]</h3>
      <p class="meta">Role: [your role]</p>
      <p>[Short description.] <a href="#">Link</a></p>
    </div>
  </section>

  <section id="publications">
    <h2>Publications</h2>
    <div class="item">
      <strong>Kikoťová, N.</strong>, [Co-author, A.] ([Year]). [Title of the paper]. <em>[Journal / Conference]</em>. <a href="#">DOI</a>
    </div>
    <div class="item">
      <strong>Kikoťová, N.</strong> ([Year]). [Title of the paper]. <em>[Journal / Conference]</em>. <a href="#">PDF</a>
    </div>
  </section>

  <section id="skills">
    <h2>Skills &amp; Tools</h2>
    <p>
      <span class="tag">[Skill 1]</span>
      <span class="tag">[Skill 2]</span>
      <span class="tag">Python</span>
      <span class="tag">[Skill 4]</span>
      <span class="tag">Czech (native)</span>
      <span class="tag">English ([level])</span>
    </p>
  </section>

  <section id="contact">
    <h2>Get in touch</h2>
    <p>If you'd like to collaborate or just say hello, feel free to reach out:</p>
    <p>
      ✉️ <a href="mailto:your.email@example.com">your.email@example.com</a><br>
      💼 <a href="https://www.linkedin.com/in/your-profile">LinkedIn</a><br>
      🐙 <a href="https://github.com/your-username">GitHub</a>
    </p>
  </section>

</main>

<footer>
  © 2026 Natálie Kikoťová · Built with GitHub Pages
</footer>

</body>
</html>
