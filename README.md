<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Natálie Kikoťová - Homepage</title>
<style>
  :root {
    --bg: #ffffff;
    --soft: #eef4f2;
    --text: #16302c;
    --muted: #577670;
    --deep: #174a43;
    --green: #2e8b74;
    --blue: #2a6f7c;
    --line: #cfe0dc;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; scroll-padding-top: 70px; }
  body {
    font-family: "Segoe UI", system-ui, -apple-system, Helvetica, Arial, sans-serif;
    background: var(--bg); color: var(--text); line-height: 1.7; font-size: 1.02rem;
  }
  a { color: var(--blue); text-decoration: none; border-bottom: 1px solid var(--line); word-break: break-word; }
  a:hover { color: var(--green); border-bottom-color: var(--green); }

  nav {
    position: sticky; top: 0; z-index: 10;
    background: var(--deep);
    display: flex; justify-content: center; flex-wrap: wrap; gap: .3rem 1.6rem;
    padding: .9rem 1rem;
  }
  nav a { color: #fff; font-weight: 600; font-size: .92rem; border-bottom: 2px solid transparent; }
  nav a:hover { color: #fff; border-bottom-color: var(--green); }

  .wrap { max-width: 820px; margin: 0 auto; padding: 0 1.4rem 3rem; }

  section { padding: 2.6rem 0 1.2rem; border-bottom: 1px solid var(--line); }
  section:last-of-type { border-bottom: none; }
  h1 { color: var(--deep); font-size: 2.2rem; margin: 2.4rem 0 .2rem; }
  h2 { color: var(--deep); font-size: 1.7rem; margin-bottom: 1.2rem; }
  h2::after { content: ""; display: block; width: 56px; height: 4px; background: var(--green); margin-top: .4rem; }
  h3 { color: var(--blue); font-size: 1.1rem; margin: 1.6rem 0 .6rem; }
  p { margin-bottom: 1rem; }

  .bio { overflow: hidden; }
  .photo {
    float: right; width: 210px; height: 260px; object-fit: cover;
    margin: 0 0 1rem 1.6rem; border-radius: 4px; background: var(--soft);
    border: 1px solid var(--line);
  }
  .item { margin-bottom: 1.1rem; }
  .note { color: var(--muted); font-size: .9rem; }
  ul { margin: .4rem 0 1rem 1.3rem; }
  li { margin: .3rem 0; }
  li::marker { color: var(--green); }
  .channels { display: flex; flex-wrap: wrap; gap: .6rem; margin-top: .6rem; }
  .channels a {
    background: var(--deep); color: #fff; padding: .45rem 1.1rem;
    border-radius: 4px; font-weight: 600; border: none;
  }
  .channels a:hover { background: var(--green); color: #fff; }
  footer { text-align: center; color: var(--muted); font-size: .88rem; padding: 1.5rem 1rem 2.5rem; background: var(--soft); }
  @media (max-width: 600px) {
    .photo { float: none; display: block; margin: 0 auto 1.2rem; }
    h1 { font-size: 1.8rem; }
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

<div class="wrap">

<h1>Natálie Kikoťová</h1>

<section id="bio">
  <h2>Bio</h2>
  <div class="bio">
    <!-- Upload your photo to the repository as photo.jpg -->
    <img class="photo" src="photo.jpg" alt="Portrait of Natálie Kikoťová">
    <p>Hi, I'm Natalie! I'm a research assistant at the <strong>Sainsbury Wellcome Centre</strong> at University College London, working in Sonja Hofer's group, where I investigate predictive processing in the mouse visual cortex.</p>
    <p>I first got involved in research in high school, when I joined the lab of Katerina Chladkova and investigated how regional dialect and foreign accent affect how we choose friends. In the same group, I went on to investigate how the brain processes emotion in speech, and I collaborated on projects that used EEG and fNIRS to study language acquisition and development in infants and young children. Working at the border of developmental psychology and cognitive neuroscience motivated me to understand the brain on a deeper level, across its different levels of complexity.</p>
    <p>After moving to Germany to study Neuroscience at the University of Tübingen, I joined the Schwarz lab to work on mouse models and study how the brain integrates tactile perception with movement, and the predictive mechanisms that shape how the brain receives and processes information during motor behavior. After graduating, I moved to London to continue investigating the predictive mechanisms that govern brain function, with the aim of extending my training in systems neuroscience and mouse models. I'm interested in bridging basic animal research and human studies to gain a complex understanding of brain function in health and disease – I believe interdisciplinary research and collaboration is the way to achieve that!</p>
  </div>
</section>

<section id="publications">
  <h2>Publications</h2>
  <p class="item">Kikoťová, N., &amp; Chládková, K. (under review). When words hit harder: trade-offs between EEG power and phase coherence in the processing of neutral and angry speech. Preprint available: <a href="https://doi.org/10.31234/osf.io/ezf5a_v1">https://doi.org/10.31234/osf.io/ezf5a_v1</a></p>
  <p class="item">Dvorakova, M., Kikoťová, N., Götz, A., &amp; Chladkova, K. (in press). Detecting foreign rhythm in native-language speech at birth. <em>Developmental Science</em>. Preprint available: <a href="https://doi.org/10.31234/osf.io/jrm32">https://doi.org/10.31234/osf.io/jrm32</a></p>
  <p class="item">Svoboda, M., Kikoťová, N., Kučerová, M., Dršata, J., Krtičková, J., Chrobok, V., &amp; Chládková, K. (2026). Limited cross-modal activation to visual language in the auditory cortices of hearing-impaired children. <em>NeuroImage</em>, 121835. <a href="https://doi.org/10.1016/j.neuroimage.2026.121835">https://doi.org/10.1016/j.neuroimage.2026.121835</a></p>
  <p class="item">Kikoťová, N., &amp; Chladkova, K. (2024). Neural oscillatory and ERP indices of prediction in emotional speech. In <em>Proceedings of the Annual Meeting of the Cognitive Science Society</em> (Vol. 46). <a href="https://escholarship.org/uc/item/65n2t2hz">https://escholarship.org/uc/item/65n2t2hz</a></p>
  <p class="item">Kikoťová N., Nudga N., Šimsová J., Maršíková Z., &amp; Chládková K. (2023). Language-based social preferences: the effect of dialect on friendship choices. <em>Československá psychologie</em>, 67(3-4), 166-178. <a href="https://doi.org/10.51561/cspsych.67.3-4.166">https://doi.org/10.51561/cspsych.67.3-4.166</a></p>
</section>

<section id="conferences">
  <h2>Conference Presentations</h2>

  <h3>Poster presentations</h3>
  <p class="item">Chang, M.*, Kikoťová, N.* &amp; Schwarz, C. (2026). “Towards neural mechanism of sensory gating in the mouse forepaw tactile system.” Brain LOOPS, Potsdam, Germany.</p>
  <p class="item">*Kikoťová, N. &amp; Chládková, K. (2025). "When words hit harder: Neural speech tracking at the word rate is stronger for angry than for neutral speech." Systems Neuroscience Symposium, Tübingen, Germany.</p>
  <p class="item">*Kikoťová, N. &amp; Chládková, K. (2025). "When words hit harder: Neural speech tracking at the word rate is stronger for angry than for neutral speech." Annual Meeting of the Society for the Neurobiology of Language, Washington, D.C., USA.</p>
  <p class="item">*Kikoťová, N. &amp; Chládková, K. (2024). "Neural oscillatory and ERP indices of prediction in emotional speech." Annual Meeting of the Cognitive Science Society, Rotterdam, the Netherlands.</p>

  <h3>Oral presentations</h3>
  <p class="item">*Kikoťová, N. &amp; Chládková, K. (2024). "Neural oscillatory and ERP indices of prediction in emotional speech." 5th Workshop on Cognitive Neuroscience of Auditory and Cross-Modal Perception, Košice, Slovakia.</p>
  <p class="item">*Kikoťová, N. &amp; Chládková, K. (2024). "Neural oscillatory and ERP indices of prediction in emotional speech." International Student Days of Psychology, Prague, Czechia.</p>
  <p class="item">*Kikoťová, N. &amp; Chládková, K. (2024). "The effect of negative emotion on neural speech tracking and lexical processing." Winter School of Cognitive Psychology, Malá Skála, Czechia.</p>
  <p class="item">*Kikoťová, N., *Jarůšková, L. &amp; Chládková, K. (2023). "Dialect and accent-based biases: how language affects social cognition." Young Linguists' Meeting, Poznań, Poland.</p>
  <p class="item">*Kikoťová, N., *Jarůšková, L. &amp; *Chládková, K. (2023). "Dialect and accent-based biases: how language affects social cognition." Winter School of Cognitive Psychology, Malá Skála, Czechia.</p>
  <p class="item">*Kikoťová, N. &amp; Chládková, K. (2022). "The effect of dialect on friendship choices in Czech children." International Student Days of Psychology, Olomouc, Czechia.</p>
  <p class="note">* Presenting author</p>
</section>

<section id="outreach">
  <h2>Public Outreach</h2>

  <h3>Media appearances</h3>
  <p class="item">Guest in podcast 5:59. Seznam Zprávy. September 2026. <a href="https://www.seznamzpravy.cz/clanek/audio-podcast-5-59-na-detailni-zmapovani-mozku-nam-chybi-vypocetni-kapacity-rika-expertka-316552">Link</a></p>
  <p class="item">The effect of accent or dialect on children’s friendship choices. Věda24, Česká televize. April 2024. <a href="https://www.ceskatelevize.cz/porady/11633975240-veda-24/223411058340017/cast/979591/">Interview in Czech</a></p>
  <p class="item">Brain Awareness Week — The brain as a filter. Sama doma, Česká televize. March 2026. <a href="https://www.ceskatelevize.cz/porady/1148499747-sama-doma/226562220600037/cast/1174280/">Interview in Czech</a></p>
  <p class="item">Magazine interview about the brain and neuroscientific research. iDNES. April 2026. <a href="https://www.idnes.cz/onadnes/zdravi/natalie-kikotova-vedkyne-mozek-veda-zkoumani.A260421_102019_zdravi_job">Link</a></p>

  <h3>Debates / Talks</h3>
  <p class="item">Panelist, debate. Emotion in language. Zeptej se vědce! (Ask a Scientist!) Prague, Czech Republic. September 2026.</p>
  <p class="item">Presenter. The brain from neurons to behaviour. Žárovky, Opero, Prague, Czech Republic. September 2026.</p>
  <p class="item">Presenter. The brain as a filter: Why we don’t feel every touch. Brain Awareness Week, Czech Academy of Sciences. March 2026. <a href="https://www.tydenmozku.cz/program/akce?id=470&amp;a=mozek-jako-filtr-proc-pri-pohybu-necitime-kazdy-dotek">Abstract</a></p>
  <p class="item">Panelist, live debate. Labyrinth of communication. Czech Academy of Sciences Podcast, Academia Film Olomouc. May 2026. <a href="https://open.spotify.com/episode/64tJtSfYL252PXHAlXEXqF">Podcast in Czech</a></p>
  <p class="item">Panelist, live debate. How emotions and touch shape communication. Zeptej se vědce! (Ask a Scientist!) Prague, Czech Republic. May 2026.</p>

  <h3>Science communication</h3>
  <p class="item">Social Media content creator and volunteer for Soapbox Science Tübingen</p>
  <p class="item">Volunteer at science communication events such as Science fair, European Day of Languages or Researchers’ night</p>
  <p class="item">Content creator on Instagram <a href="https://www.instagram.com/mozek.strucne/">@mozek.strucne</a> focused on neuroscience; introducing research about the brain to general audiences</p>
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

</div>

<footer>© 2026 Natálie Kikoťová</footer>

</body>
</html>
