<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Natálie Kikoťová - Homepage</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #174a43;
    --bg-line: #2a645b;
    --white: #ffffff;
    --text: #bcd3cd;
    --muted: #8fb0a8;
    --accent: #6fd3bd;
    --rule: #7fa39a;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; background: var(--bg); }
  body {
    font-family: "Inter", "Segoe UI", system-ui, -apple-system, Helvetica, Arial, sans-serif;
    background: var(--bg); color: var(--text);
    line-height: 1.85; font-size: 1.02rem;
    width: 100%; max-width: none; margin: 0; padding: 0;
  }
  body > header:not(.hero), body > .site-header, body > .wrapper > header { display: none !important; }
  h1, h2, h3 { border: none !important; }

  a { color: var(--accent); text-decoration: none; border-bottom: 1px solid transparent; word-break: break-word; }
  a:hover { color: var(--white); border-bottom-color: var(--white); }
  strong { color: var(--white); font-weight: 600; }

  .hero {
    height: 260px; width: 100%;
    background-color: var(--bg);
    background-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='1600' height='260' viewBox='0 0 1600 260'><g stroke='%232a645b' stroke-width='1.2' fill='none'><line x1='760' y1='0' x2='1060' y2='210'/><line x1='1180' y1='0' x2='880' y2='190'/><line x1='1230' y1='0' x2='1420' y2='250'/><line x1='340' y1='140' x2='540' y2='250'/><line x1='1500' y1='120' x2='1600' y2='100'/></g></svg>");
    background-size: cover; background-position: center;
    display: flex; align-items: flex-end; justify-content: center; padding-bottom: 2rem;
  }
  .hero h1 { color: var(--white); font-size: 1.05rem; font-weight: 600; letter-spacing: .28em; text-transform: uppercase; }

  .sidebar { position: fixed; top: 290px; left: 0; width: 300px; padding-left: 32px; }
  .sidebar a {
    display: block; text-align: right; padding: 1.3rem 0 .4rem;
    font-size: .75rem; font-weight: 700; letter-spacing: .2em; text-transform: uppercase;
    color: var(--muted); border-bottom: none; line-height: 1.4; margin-bottom: .45rem;
  }
  .sidebar a::after { content: ""; display: block; height: 3px; background: var(--rule); margin-top: 1rem; opacity: .75; }
  .sidebar a:hover, .sidebar a.active { color: var(--white); }
  .sidebar a.active::after { background: var(--accent); opacity: 1; }

  main { margin-left: 360px; padding: 1.5rem 4vw 6rem 0; width: auto; max-width: none; }
  section { padding: 2rem 0 4.5rem; scroll-margin-top: 20px; }
  h2 { color: var(--white); font-size: 2.4rem; font-weight: 700; line-height: 1.2; margin-bottom: 2rem; }
  h3 { color: var(--white); font-size: 1.1rem; font-weight: 600; margin: 2.2rem 0 1rem; letter-spacing: .02em; }
  p { margin-bottom: 1.2rem; }

  .bio { display: flex; gap: 3rem; align-items: flex-start; }
  .bio .text { flex: 1 1 0; min-width: 0; text-align: justify; }
  .bio .photo {
    flex: 0 0 clamp(200px, 26%, 340px); width: clamp(200px, 26%, 340px);
    aspect-ratio: 4 / 5; height: auto; object-fit: cover;
    background: var(--bg-line); border-radius: 2px;
  }

  .entry { margin-bottom: 1.4rem; padding-left: 1.1rem; border-left: 3px solid var(--bg-line); }
  .entry:hover { border-left-color: var(--accent); }
  .note { color: var(--muted); font-size: .9rem; }
  ul { list-style: none; margin: 0 0 1.5rem; }
  li::before { content: "—"; color: var(--accent); margin-right: .7rem; }

  .channels { display: flex; flex-wrap: wrap; gap: .8rem; margin-top: 1rem; }
  .channels a {
    border: 2px solid var(--accent); color: var(--accent);
    padding: .5rem 1.3rem; border-radius: 2px; font-weight: 600;
    font-size: .82rem; letter-spacing: .14em; text-transform: uppercase;
  }
  .channels a:hover { background: var(--accent); color: var(--bg); }

  footer { margin-left: 360px; padding: 0 0 3rem; color: var(--muted); font-size: .85rem; }

  @media (max-width: 900px) {
    .sidebar {
      position: sticky; top: 0; width: 100%; padding: .8rem 1rem; z-index: 10;
      background: var(--bg); display: flex; flex-wrap: wrap; justify-content: center; gap: .2rem 1.2rem;
      border-bottom: 1px solid var(--bg-line);
    }
    .sidebar a { padding: .4rem 0; margin: 0; text-align: center; }
    .sidebar a::after { margin-top: .4rem; height: 2px; }
    .hero { height: 160px; }
    main { margin-left: 0; padding: 1rem 1.4rem 4rem; }
    footer { margin-left: 0; padding: 0 1.4rem 3rem; }
    .bio { flex-direction: column-reverse; }
    .bio .photo { width: 100%; max-width: 320px; flex: none; }
    h2 { font-size: 1.9rem; }
  }
</style>
</head>
<body>

<div class="hero"><h1>Natálie Kikoťová</h1></div>

<nav class="sidebar" id="menu">
  <a href="#bio" class="active">Bio</a>
  <a href="#publications">Publications</a>
  <a href="#conferences">Conference Presentations</a>
  <a href="#outreach">Public Outreach</a>
  <a href="#contact">Get in touch</a>
</nav>

<main>

<section id="bio">
  <h2>Bio</h2>
  <div class="bio">
    <div class="text">
      <p>Hi, I'm Natalie! I'm a research assistant at the <strong>Sainsbury Wellcome Centre</strong> at University College London, working in Sonja Hofer's group, where I investigate predictive processing in the mouse visual cortex.</p>
      <p>I first got involved in research in high school, when I joined the lab of Katerina Chladkova and investigated how regional dialect and foreign accent affect how we choose friends. In the same group, I went on to investigate how the brain processes emotion in speech, and I collaborated on projects that used EEG and fNIRS to study language acquisition and development in infants and young children. Working at the border of developmental psychology and cognitive neuroscience motivated me to understand the brain on a deeper level, across its different levels of complexity.</p>
      <p>After moving to Germany to study Neuroscience at the University of Tübingen, I joined the Schwarz lab to work on mouse models and study how the brain integrates tactile perception with movement, and the predictive mechanisms that shape how the brain receives and processes information during motor behavior. After graduating, I moved to London to continue investigating the predictive mechanisms that govern brain function, with the aim of extending my training in systems neuroscience and mouse models. I'm interested in bridging basic animal research and human studies to gain a complex understanding of brain function in health and disease – I believe interdisciplinary research and collaboration is the way to achieve that!</p>
    </div>
    <!-- Upload your photo to the repository as photo.jpg -->
    <img class="photo" src="photo.jpg" alt="Portrait of Natálie Kikoťová">
  </div>
</section>

<section id="publications">
  <h2>Publications</h2>
  <div class="entry">Kikoťová, N., &amp; Chládková, K. (under review). When words hit harder: trade-offs between EEG power and phase coherence in the processing of neutral and angry speech. Preprint available: <a href="https://doi.org/10.31234/osf.io/ezf5a_v1">https://doi.org/10.31234/osf.io/ezf5a_v1</a></div>
  <div class="entry">Dvorakova, M., Kikoťová, N., Götz, A., &amp; Chladkova, K. (in press). Detecting foreign rhythm in native-language speech at birth. <em>Developmental Science</em>. Preprint available: <a href="https://doi.org/10.31234/osf.io/jrm32">https://doi.org/10.31234/osf.io/jrm32</a></div>
  <div class="entry">Svoboda, M., Kikoťová, N., Kučerová, M., Dršata, J., Krtičková, J., Chrobok, V., &amp; Chládková, K. (2026). Limited cross-modal activation to visual language in the auditory cortices of hearing-impaired children. <em>NeuroImage</em>, 121835. <a href="https://doi.org/10.1016/j.neuroimage.2026.121835">https://doi.org/10.1016/j.neuroimage.2026.121835</a></div>
  <div class="entry">Kikoťová, N., &amp; Chladkova, K. (2024). Neural oscillatory and ERP indices of prediction in emotional speech. In <em>Proceedings of the Annual Meeting of the Cognitive Science Society</em> (Vol. 46). <a href="https://escholarship.org/uc/item/65n2t2hz">https://escholarship.org/uc/item/65n2t2hz</a></div>
  <div class="entry">Kikoťová N., Nudga N., Šimsová J., Maršíková Z., &amp; Chládková K. (2023). Language-based social preferences: the effect of dialect on friendship choices. <em>Československá psychologie</em>, 67(3-4), 166-178. <a href="https://doi.org/10.51561/cspsych.67.3-4.166">https://doi.org/10.51561/cspsych.67.3-4.166</a></div>
</section>

<section id="conferences">
  <h2>Conference Presentations</h2>

  <h3>Poster presentations</h3>
  <div class="entry">Chang, M.*, Kikoťová, N.* &amp; Schwarz, C. (2026). “Towards neural mechanism of sensory gating in the mouse forepaw tactile system.” Brain LOOPS, Potsdam, Germany.</div>
  <div class="entry">*Kikoťová, N. &amp; Chládková, K. (2025). "When words hit harder: Neural speech tracking at the word rate is stronger for angry than for neutral speech." Systems Neuroscience Symposium, Tübingen, Germany.</div>
  <div class="entry">*Kikoťová, N. &amp; Chládková, K. (2025). "When words hit harder: Neural speech tracking at the word rate is stronger for angry than for neutral speech." Annual Meeting of the Society for the Neurobiology of Language, Washington, D.C., USA.</div>
  <div class="entry">*Kikoťová, N. &amp; Chládková, K. (2024). "Neural oscillatory and ERP indices of prediction in emotional speech." Annual Meeting of the Cognitive Science Society, Rotterdam, the Netherlands.</div>

  <h3>Oral presentations</h3>
  <div class="entry">*Kikoťová, N. &amp; Chládková, K. (2024). "Neural oscillatory and ERP indices of prediction in emotional speech." 5th Workshop on Cognitive Neuroscience of Auditory and Cross-Modal Perception, Košice, Slovakia.</div>
  <div class="entry">*Kikoťová, N. &amp; Chládková, K. (2024). "Neural oscillatory and ERP indices of prediction in emotional speech." International Student Days of Psychology, Prague, Czechia.</div>
  <div class="entry">*Kikoťová, N. &amp; Chládková, K. (2024). "The effect of negative emotion on neural speech tracking and lexical processing." Winter School of Cognitive Psychology, Malá Skála, Czechia.</div>
  <div class="entry">*Kikoťová, N., *Jarůšková, L. &amp; Chládková, K. (2023). "Dialect and accent-based biases: how language affects social cognition." Young Linguists' Meeting, Poznań, Poland.</div>
  <div class="entry">*Kikoťová, N., *Jarůšková, L. &amp; *Chládková, K. (2023). "Dialect and accent-based biases: how language affects social cognition." Winter School of Cognitive Psychology, Malá Skála, Czechia.</div>
  <div class="entry">*Kikoťová, N. &amp; Chládková, K. (2022). "The effect of dialect on friendship choices in Czech children." International Student Days of Psychology, Olomouc, Czechia.</div>
  <p class="note">* Presenting author</p>
</section>

<section id="outreach">
  <h2>Public Outreach</h2>

  <h3>Media appearances</h3>
  <div class="entry">Guest in podcast 5:59. Seznam Zprávy. September 2026. <a href="https://www.seznamzpravy.cz/clanek/audio-podcast-5-59-na-detailni-zmapovani-mozku-nam-chybi-vypocetni-kapacity-rika-expertka-316552">Link</a></div>
  <div class="entry">The effect of accent or dialect on children’s friendship choices. Věda24, Česká televize. April 2024. <a href="https://www.ceskatelevize.cz/porady/11633975240-veda-24/223411058340017/cast/979591/">Interview in Czech</a></div>
  <div class="entry">Brain Awareness Week — The brain as a filter. Sama doma, Česká televize. March 2026. <a href="https://www.ceskatelevize.cz/porady/1148499747-sama-doma/226562220600037/cast/1174280/">Interview in Czech</a></div>
  <div class="entry">Magazine interview about the brain and neuroscientific research. iDNES. April 2026. <a href="https://www.idnes.cz/onadnes/zdravi/natalie-kikotova-vedkyne-mozek-veda-zkoumani.A260421_102019_zdravi_job">Link</a></div>

  <h3>Debates / Talks</h3>
  <div class="entry">Panelist, debate. Emotion in language. Zeptej se vědce! (Ask a Scientist!) Prague, Czech Republic. September 2026.</div>
  <div class="entry">Presenter. The brain from neurons to behaviour. Žárovky, Opero, Prague, Czech Republic. September 2026.</div>
  <div class="entry">Presenter. The brain as a filter: Why we don’t feel every touch. Brain Awareness Week, Czech Academy of Sciences. March 2026. <a href="https://www.tydenmozku.cz/program/akce?id=470&amp;a=mozek-jako-filtr-proc-pri-pohybu-necitime-kazdy-dotek">Abstract</a></div>
  <div class="entry">Panelist, live debate. Labyrinth of communication. Czech Academy of Sciences Podcast, Academia Film Olomouc. May 2026. <a href="https://open.spotify.com/episode/64tJtSfYL252PXHAlXEXqF">Podcast in Czech</a></div>
  <div class="entry">Panelist, live debate. How emotions and touch shape communication. Zeptej se vědce! (Ask a Scientist!) Prague, Czech Republic. May 2026.</div>

  <h3>Science communication</h3>
  <div class="entry">Social Media content creator and volunteer for Soapbox Science Tübingen</div>
  <div class="entry">Volunteer at science communication events such as Science fair, European Day of Languages or Researchers’ night</div>
  <div class="entry">Content creator on Instagram <a href="https://www.instagram.com/mozek.strucne/">@mozek.strucne</a> focused on neuroscience; introducing research about the brain to general audiences</div>
</section>

<section id="contact">
  <h2>Get in touch</h2>
  <p>If you are interested in research or public outreach collaboration, reach out using the email addresses below:</p>
  <ul>
    <li><a href="mailto:natalie.kikotova@gmail.com">natalie.kikotova@gmail.com</a></li>
  </ul>
  <h3>Other channels</h3>
  <div class="channels">
    <a href="https://www.linkedin.com/in/natálie-kikoťová-4907bb201/">LinkedIn</a>
    <a href="https://www.researchgate.net/profile/Natalie-Kikotova">ResearchGate</a>
    <a href="https://www.instagram.com/mozek.strucne/">Instagram</a>
  </div>
</section>

</main>

<footer>© 2026 Natálie Kikoťová</footer>

<script>
  const links = document.querySelectorAll('#menu a');
  const sections = [...links].map(a => document.querySelector(a.getAttribute('href')));
  function setActive() {
    const y = window.scrollY + window.innerHeight * 0.35;
    let current = 0;
    sections.forEach((s, i) => { if (s.offsetTop <= y) current = i; });
    links.forEach((a, i) => a.classList.toggle('active', i === current));
  }
  window.addEventListener('scroll', setActive, { passive: true });
  setActive();
</script>

</body>
</html>
