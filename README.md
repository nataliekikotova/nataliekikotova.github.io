<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
  :root {
    --bg: #eef4f2;
    --card: #ffffff;
    --text: #16302c;
    --muted: #577670;
    --deep: #174a43;
    --green: #2e8b74;
    --blue: #2a6f7c;
    --line: #cfe0dc;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; scroll-padding-top: 60px; }
  body {
    font-family: "Segoe UI", system-ui, -apple-system, Helvetica, Arial, sans-serif;
    background: var(--bg); color: var(--text); line-height: 1.65;
  }
  a { color: var(--blue); text-decoration: none; border-bottom: 1px solid transparent; word-break: break-word; }
  a:hover { color: var(--deep); border-bottom-color: var(--deep); }

  nav {
    position: sticky; top: 0; z-index: 10;
    background: var(--card); border-bottom: 2px solid var(--line);
    display: flex; justify-content: center; flex-wrap: wrap; gap: .4rem 1.4rem;
    padding: .8rem 1rem;
  }
  nav a { font-weight: 600; font-size: .92rem; color: var(--deep); }
  nav a:hover { color: var(--green); border-bottom-color: var(--green); }

  header { background: var(--deep); color: #fff; text-align: center; padding: 3.5rem 1.5rem; }
  header h1 { font-size: 2.5rem; letter-spacing: .5px; }

  main { max-width: 880px; margin: 2rem auto 3rem; padding: 0 1.2rem; }
  section {
    background: var(--card); border: 1px solid var(--line);
    border-left: 6px solid var(--green);
    border-radius: 8px; padding: 1.8rem 2.1rem; margin-bottom: 1.5rem;
  }
  h2 { color: var(--deep); font-size: 1.4rem; margin-bottom: 1rem; }
  h3 { color: var(--blue); font-size: 1.02rem; margin: 1.3rem 0 .5rem; }
  p + p { margin-top: .9rem; }
  .entry { padding: .65rem 0; border-bottom: 1px solid var(--line); }
  .entry:last-of-type { border-bottom: none; }
  .note { color: var(--muted); font-size: .9rem; margin-top: .6rem; }
  .email { font-size: 1.1rem; font-weight: 600; display: inline-block; margin: .3rem 0 1rem; }
  .channels { display: flex; flex-wrap: wrap; gap: .6rem; margin-top: .5rem; }
  .channels a {
    background: var(--blue); color: #fff; padding: .45rem 1.1rem;
    border-radius: 6px; font-weight: 600; border: none;
  }
  .channels a:hover { background: var(--green); color: #fff; }
  footer { text-align: center; color: var(--muted); font-size: .88rem; padding: 0 1rem 2.5rem; }
  @media (max-width: 600px) {
    header h1 { font-size: 1.9rem; }
    section { padding: 1.3rem 1.1rem; }
  }
</style>
</head>
<body>

<nav>
  <a href="#bio">Bio</a>
  <a href="#publications">Publications</a>
  <a href="#conferences">Conference Presentations</a>
  <a href="#outreach">Public Outreach</a>
  <a href="#contact">Get in touch</a>
</nav>

<header>
  <h1>Natálie Kikoťová</h1>
</header>

<main>

<section id="bio">
  <h2>Bio</h2>
  <p>Hi, I'm Natalie! I'm a research assistant at the Sainsbury Wellcome Centre at University College London, working in Sonja Hofer's group, where I investigate predictive processing in the mouse visual cortex.</p>
  <p>I first got involved in research in high school, when I joined the lab of Katerina Chladkova and investigated how regional dialect and foreign accent affect how we choose friends. In the same group, I went on to investigate how the brain processes emotion in speech, and I collaborated on projects that used EEG and fNIRS to study language acquisition and development in infants and young children. Working at the border of developmental psychology and cognitive neuroscience motivated me to understand the brain on a deeper level, across its different levels of complexity.</p>
  <p>After moving to Germany to study Neuroscience at the University of Tübingen, I joined the Schwarz lab to work on mouse models and study how the brain integrates tactile perception with movement, and the predictive mechanisms that shape how the brain receives and processes information during motor behavior. After graduating, I moved to London to continue investigating the predictive mechanisms that govern brain function, with the aim of extending my training in systems neuroscience and mouse models. I'm interested in bridging basic animal research and human studies to gain a complex understanding of brain function in health and disease – I believe interdisciplinary research and collaboration is the way to achieve that!</p>
</section>

<section id="publications">
  <h2>Publications</h2>
  <div class="entry">Kikoťová, N., &amp; Chládková, K. (under review). When words hit harder: trade-offs between EEG power and phase coherence in the processing of neutral and angry speech. Preprint available: <a href="https://doi.org/10.31234/osf.io/ezf5a_v1">https://doi.org/10.31234/osf.io/ezf5a_v1</a></div>
  <div class="entry">Dvorakova, M., Kikoťová, N., Götz, A., &amp; Chladkova, K. (in press). Detecting foreign rhythm in native-language speech at birth. <em>Developmental Science</em>. Preprint available: <a href="https://doi.org/10.31234/osf.io/jrm32">https://doi.org/10.31234/osf.io/jrm32</a></div>
  <div class="entry">Svoboda, M., Kikoťová, N., Kučerová, M., Dršata, J., Krtičková, J., Chrobok, V., &amp; Chládková, K. (2026). Limited cross-modal activation to visual language in the auditory cortices of hearing-impaired children. <em>NeuroImage</em>, 121835. <a href="https://doi.org/10.1016/j.neuroimage.2026.121835">https://doi.org/10.1016/j.neuroimage.2026.121835</a></div>
  <div
