<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Natálie Kikoťová – Neuroscience Researcher</title>
<meta name="description" content="Neuroscience researcher interested in sensory perception. Rodent neurophysiology, human cognitive neuroscience and science communication.">
<style>
  :root {
    --bg: #f3f9f8;
    --card: #ffffff;
    --text: #1f3338;
    --muted: #5d7a80;
    --deep: #0e4d57;
    --teal: #138a8a;
    --green: #4fb286;
    --blue: #3a7ca5;
    --soft: #e0f1ee;
    --line: #d3e6e3;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; scroll-padding-top: 60px; }
  body {
    font-family: "Segoe UI", system-ui, -apple-system, Helvetica, Arial, sans-serif;
    background: var(--bg); color: var(--text); line-height: 1.65;
  }
  a { color: var(--blue); text-decoration: none; border-bottom: 1px solid transparent; transition: .2s; word-break: break-word; }
  a:hover { color: var(--teal); border-color: var(--teal); }

  nav {
    position: sticky; top: 0; z-index: 10;
    background: rgba(255,255,255,.93); backdrop-filter: blur(8px);
    border-bottom: 1px solid var(--line);
    display: flex; justify-content: center; flex-wrap: wrap; gap: .4rem 1.3rem;
    padding: .8rem 1rem;
  }
  nav a { font-weight: 600; font-size: .9rem; color: var(--deep); }

  header {
    background: linear-gradient(135deg, var(--deep) 0%, var(--teal) 55%, var(--green) 100%);
    color: #fff; text-align: center; padding: 4rem 1.5rem 5.5rem;
  }
  header h1 { font-size: 2.6rem; letter-spacing: .5px; }
  .role { font-size: 1.15rem; margin-top: .4rem; opacity: .95; }
  .tagline { max-width: 680px; margin: 1.2rem auto 0; font-size: 1.02rem; opacity: .92; }
  .links { margin-top: 1.4rem; display: flex; justify-content: center; flex-wrap: wrap; gap: .6rem; }
  .links a {
    color: #fff; border: 1.5px solid rgba(255,255,255,.7);
    padding: .35rem 1rem; border-radius: 999px; font-size: .9rem; font-weight: 600;
  }
  .links a:hover { background: #fff; color: var(--deep); }

  main { max-width: 900px; margin: -3rem auto 3rem; padding: 0 1.2rem; }
  section {
    background: var(--card); border-radius: 14px;
    padding: 1.9rem 2.2rem; margin-bottom: 1.5rem;
    box-shadow: 0 4px 18px rgba(14,77,87,.08);
    border-top: 4px solid var(--green);
  }
  h2 {
    color: var(--deep); font-size: 1.35rem; margin-bottom: 1rem;
    text-transform: uppercase; letter-spacing: 1px;
  }
  h3 { font-size: 1rem; color: var(--teal); margin: 1.2rem 0 .4rem; text-transform: uppercase; letter-spacing: .6px; }
  .item { padding: .9rem 0; border-bottom: 1px dashed var(--line); }
  .item:last-child { border-bottom: none; }
  .head { display: flex; justify-content: space-between; gap: 1rem; flex-wrap: wrap; }
  .title { font-weight: 700; color: var(--text); }
  .date { color: var(--blue); font-weight: 600; font-size: .9rem; white-space: nowrap; }
  .place { color: var(--muted); font-size: .93rem; }
  ul { margin: .4rem 0 0 1.2rem; }
  li { margin: .25rem 0; }
  li::marker { color: var(--green); }
  .tag {
    display: inline-block; background: var(--soft); color: var(--deep);
    padding: .1rem .65rem; border-radius: 999px; font-size: .82rem;
    font-weight: 600; margin: .15rem .2rem .15rem 0;
  }
  .skill { margin: .5rem 0; }
  .skill b { color: var(--deep); }
  .pub { padding: .6rem 0; border-bottom: 1px dashed var(--line); }
  .pub:last-child { border-bottom: none; }
  .note { color: var(--muted); font-size: .88rem; margin-top: .6rem; }
  footer { text-align: center; color: var(--muted); font-size: .88rem; padding: 1rem 1rem 3rem; }
  @media (max-width: 600px) {
    header h1 { font-size: 1.9rem; }
    section { padding: 1.3rem 1.1rem; }
    .date { white-space: normal; }
  }
</style>
</head>
<body>

<nav>
  <a href="#about">About</a>
  <a href="#education">Education</a>
  <a href="#research">Research</a>
  <a href="#publications">Publications</a>
  <a href="#conferences">Conferences</a>
  <a href="#awards">Awards</a>
  <a href="#outreach">Outreach</a>
  <a href="#skills">Skills</a>
</nav>

<header>
  <h1>Natálie Kikoťová</h1>
  <p class="role">Neuroscience Researcher · Research Assistant, Hofer Lab, UCL</p>
  <p class="tagline">Sensory perception · rodent neurophysiology · human cognitive neuroscience · science communication</p>
  <div class="links">
    <a href="mailto:your.email@example.com">Email</a>
    <a href="https://www.instagram.com/mozek.strucne/">Instagram</a>
    <a href="#">LinkedIn</a>
    <a href="#">Google Scholar</a>
  </div>
</header>

<main>

<section id="about">
  <h2>About</h2>
  <p>Neuroscience researcher interested in sensory perception, with hands-on experience in rodent neurophysiology and human cognitive neuroscience. I make neuroscience accessible to broader audiences through science communication and public outreach.</p>
</section>

<section id="education">
  <h2>Education</h2>
  <div class="item">
    <div class="head"><span class="title">M.Sc. in Neural and Behavioral Sciences</span><span class="date">10/2024 – 10/2026</span></div>
    <div class="place">Graduate Training Centre of Neuroscience (GTC), Faculty of Medicine, University of Tübingen · Tübingen, Germany</div>
    <ul>
      <li>Master thesis: “Role of local GABAergic neurons in cuneate nucleus in modulating tactile signal flow” (Advisor: Prof. Cornelius Schwarz), GPA: 1.15/5.0 (1.0 = best)</li>
      <li>Tutor of student-organized Neurophysiology tutorials &amp; assistant in the Electrophysiology Course</li>
    </ul>
  </div>
  <div class="item">
    <div class="head"><span class="title">B.A. in Psychology</span><span class="date">10/2021 – 6/2024</span></div>
    <div class="place">Faculty of Arts, Charles University · Prague, Czechia</div>
    <ul>
      <li>Bachelor thesis: “The effect of negative emotion on neural speech tracking and lexical processing” (Advisor: Kateřina Chládková, Ph.D.), GPA: 1.17/4.0 (1.0 = best), graduated with honors</li>
      <li>Student assistant in research projects of faculty members Dr. Tereza Nekovářová and Prof. Tomáš Nikolai</li>
    </ul>
  </div>
</section>

<section id="research">
  <h2>Research Experience</h2>

  <div class="item">
    <div class="head"><span class="title">Research Assistant</span><span class="date">11/2026 – Now</span></div>
    <div class="place">Hofer Lab (PI: Sonja Hofer), Sainsbury Wellcome Centre, University College London · London, United Kingdom</div>
    <ul>
      <li>Sensory prediction error neurons and representation neurons in the mouse primary visual cortex</li>
      <li>Methods: 2-photon calcium imaging, behavioral training</li>
    </ul>
  </div>

  <div class="item">
    <div class="head"><span class="title">Master Student Researcher</span><span class="date">3/2025 – 9/2026</span></div>
    <div class="place">Systems Neurophysiology Lab, AG Prof. Cornelius Schwarz, Center for Integrative Neuroscience, Universitätsklinikum Tübingen · Tübingen, Germany</div>
    <ul>
      <li>Master thesis investigating the cuneate nucleus as a candidate structure for gating ascending tactile signals from the forelimb; establishing methodology for optogenetic manipulation of cuneate GABAergic neurons in VGAT-Cre mice</li>
      <li>Methods: animal handling, stereotaxic surgery, acute experiments, S1 and brainstem in vivo electrophysiology, optogenetics, viral injection, perfusion, histology</li>
    </ul>
  </div>

  <div class="item">
    <div class="head"><span class="title">Research Assistant</span><span class="date">8/2021 – 6/2026</span></div>
    <div class="place">SPEAKin Lab (PI: Dr. Kateřina Chládková), Department of Cognitive Psychology, Institute of Psychology, Czech Academy of Sciences · Prague, Czechia</div>
    <ul>
      <li>Projects on speech and language processing across development</li>
      <li>Experimental design, data acquisition using EEG, fNIRS and eye-tracker, neural data processing, statistical analysis, manuscript preparation, science communication</li>
    </ul>
  </div>

  <div class="item">
    <div class="head"><span class="title">Rotation Student</span><span class="date">1/2026 – 3/2026</span></div>
    <div class="place">Prof. Olga Garaschuk, Chair of Neurophysiology, Institute of Physiology, University of Tübingen · Tübingen, Germany</div>
    <ul>
      <li>Role of inward rectifying and voltage-gated potassium channel for differentiation of adult-born granule cells in the olfactory bulb</li>
      <li>Data processing and statistical analysis of intracellular recordings from granule cells (in Igor and R)</li>
    </ul>
  </div>

  <div class="item">
    <div class="head"><span class="title">Rotation Student</span><span class="date">10/2025 – 12/2025</span></div>
    <div class="place">Systems Neurophysiology Lab, AG Prof. Cornelius Schwarz, Center for Integrative Neuroscience, Universitätsklinikum Tübingen · Tübingen, Germany</div>
    <ul>
      <li>Methods for precise injection of viral tracer into the brainstem dorsal column nuclei</li>
    </ul>
  </div>

  <div class="item">
    <div class="head"><span class="title">Student Assistant</span><span class="date">4/2025 – 9/2025</span></div>
    <div class="place">Brain Networks and Plasticity Lab, AG Prof. Ulf Ziemann, Hertie Institute for Clinical Brain Research, Universitätsklinikum Tübingen · Tübingen, Germany</div>
    <ul>
      <li>Assisting with EEG-TMS experiments with human subjects investigating the effect of neurostimulation on neural plasticity and motor behavior</li>
    </ul>
  </div>

  <div class="item">
    <div class="head"><span class="title">High School Internship Open Science</span><span class="date">2020 – 2021</span></div>
    <div class="place">SPEAKin Lab (PI: Dr. Kateřina Chládková), Department of Cognitive Psychology, Institute of Psychology, Czech Academy of Sciences · Prague, Czechia</div>
    <ul>
      <li>Project: Language-based social preferences, the effect of dialect on friendship choices</li>
      <li>Experimental design, methodology, data collection, statistical analysis, manuscript preparation</li>
    </ul>
  </div>
</section>

<section id="publications">
  <h2>Publications &amp; Manuscripts</h2>
  <div class="pub">
    <strong>Kikoťová, N.</strong>, &amp; Chládková, K. (under review). When words hit harder: trade-offs between EEG power and phase coherence in the processing of neutral and angry speech. Preprint: <a href="https://doi.org/10.31234/osf.io/ezf5a_v1">doi.org/10.31234/osf.io/ezf5a_v1</a>
  </div>
  <div class="pub">
    Dvorakova, M., <strong>Kikoťová, N.</strong>, Götz, A., &amp; Chladkova, K. (in press). Detecting foreign rhythm in native-language speech at birth. <em>Developmental Science</em>. Preprint: <a href="https://doi.org/10.31234/osf.io/jrm32">doi.org/10.31234/osf.io/jrm32</a>
  </div>
  <div class="pub">
    Svoboda, M., <strong>Kikoťová, N.</strong>, Kučerová, M., Dršata, J., Krtičková, J., Chrobok, V., &amp; Chládková, K. (2026). Limited cross-modal activation to visual language in the auditory cortices of hearing-impaired children. <em>NeuroImage</em>, 121835. <a href="https://doi.org/10.1016/j.neuroimage.2026.121835">doi.org/10.1016/j.neuroimage.2026.121835</a>
  </div>
  <div class="pub">
    <strong>Kikoťová, N.</strong>, &amp; Chladkova, K. (2024). Neural oscillatory and ERP indices of prediction in emotional speech. In <em>Proceedings of the Annual Meeting of the Cognitive Science Society</em> (Vol. 46). <a href="https://escholarship.org/uc/item/65n2t2hz">escholarship.org</a>
  </div>
  <div class="pub">
    <strong>Kikoťová, N.</strong>, Nudga, N., Šimsová, J., Maršíková, Z., &amp; Chládková, K. (2023). Language-based social preferences: the effect of dialect on friendship choices. <em>Československá psychologie</em>, 67(3-4), 166-178. <a href="https://doi.org/10.51561/cspsych.67.3-4.166">doi.org/10.51561/cspsych.67.3-4.166</a>
  </div>
</section>

<section id="conferences">
  <h2>Conference Presentations</h2>

  <h3>Poster presentations</h3>
  <div class="pub">Chang, M.*, <strong>Kikoťová, N.</strong>* &amp; Schwarz, C. (2026). “Towards neural mechanism of sensory gating in the mouse forepaw tactile system.” Brain LOOPS, Potsdam, Germany.</div>
  <div class="pub">*<strong>Kikoťová, N.</strong> &amp; Chládková, K. (2025). “When words hit harder: Neural speech tracking at the word rate is stronger for angry than for neutral speech.” Systems Neuroscience Symposium, Tübingen, Germany.</div>
  <div class="pub">*<strong>Kikoťová, N.</strong> &amp; Chládková, K. (2025). “When words hit harder: Neural speech tracking at the word rate is stronger for angry than for neutral speech.” Annual Meeting of the Society for the Neurobiology of Language, Washington, D.C., USA.</div>
  <div class="pub">*<strong>Kikoťová, N.</strong> &amp; Chládková, K. (2024). “Neural oscillatory and ERP indices of prediction in emotional speech.” Annual Meeting of the Cognitive Science Society, Rotterdam, the Netherlands.</div>

  <h3>Oral presentations</h3>
  <div class="pub">*<strong>Kikoťová, N.</strong> &amp; Chládková, K. (2024). “Neural oscillatory and ERP indices of prediction in emotional speech.” 5th Workshop on Cognitive Neuroscience of Auditory and Cross-Modal Perception, Košice, Slovakia.</div>
  <div class="pub">*<strong>Kikoťová, N.</strong> &amp; Chládková, K. (2024). “Neural oscillatory and ERP indices of prediction in emotional speech.” International Student Days of Psychology, Prague, Czechia.</div>
  <div class="pub">*<strong>Kikoťová, N.</strong> &amp; Chládková, K. (2024). “The effect of negative emotion on neural speech tracking and lexical processing.” Winter School of Cognitive Psychology, Malá Skála, Czechia.</div>
  <div class="pub">*<strong>Kikoťová, N.</strong>, *Jarůšková, L. &amp; Chládková, K. (2023). “Dialect and accent-based biases: how language affects social cognition.” Young Linguists' Meeting, Poznań, Poland.</div>
  <div class="pub">*<strong>Kikoťová, N.</strong>, *Jarůšková, L. &amp; *Chládková, K. (2023). “Dialect and accent-based biases: how language affects social cognition.” Winter School of Cognitive Psychology, Malá Skála, Czechia.</div>
  <div class="pub">*<strong>Kikoťová, N.</strong> &amp; Chládková, K. (2022). “The effect of dialect on friendship choices in Czech children.” International Student Days of Psychology, Olomouc, Czechia.</div>
  <p class="note">* Presenting author</p>
</section>

<section id="awards">
  <h2>Awards, Scholarships &amp; Honors</h2>
  <div class="item"><div class="head"><span class="title">Best presentation award, GTC Neuroscience Seminar</span><span class="date">2025</span></div>
    <div class="place">“Methods for precise injection of viral tracer in the dorsal column nuclei”</div></div>
  <div class="item"><div class="head"><span class="title">DAAD Study Scholarship for Master’s degree programmes</span><span class="date">2024</span></div>
    <div class="place">Deutscher Akademischer Austauschdienst; awarded for the entire duration of the programme</div></div>
  <div class="item"><div class="head"><span class="title">Department of Psychology Research Publication Stipend</span><span class="date">2024</span></div>
    <div class="place">For publishing a first-author article in a peer-reviewed journal with an impact factor</div></div>
  <div class="item"><div class="head"><span class="title">Best presentation award, International Student Days of Psychology</span><span class="date">2024</span></div>
    <div class="place">“Neural oscillatory and ERP indices of prediction in emotional speech”</div></div>
  <div class="item"><div class="head"><span class="title">Merit stipend for academic excellence</span><span class="date">2022</span></div>
    <div class="place">1st year: GPA 1.0, Faculty of Arts, Charles University</div></div>
  <div class="item"><div class="head"><span class="title">3rd place České hlavičky · 2nd place Středoškolská odborná činnost (SOČ)</span><span class="date">2021</span></div>
    <div class="place">National high-school research competitions, Psychology category; behavioral study on emotional desensitization towards violence in films</div></div>
  <div class="item"><div class="head"><span class="title">Best presentation award, Open Science student research conference</span><span class="date">2020</span></div>
    <div class="place">Social Sciences &amp; Humanities section: “The effect of dialect on friendship choices in Czech children”</div></div>
</section>

<section id="outreach">
  <h2>Public Outreach</h2>

  <h3>Media appearances</h3>
  <ul>
    <li>Guest in podcast <em>5:59</em>, Seznam Zprávy. September 2026. <a href="https://www.seznamzpravy.cz/clanek/audio-podcast-5-59-na-detailni-zmapovani-mozku-nam-chybi-vypocetni-kapacity-rika-expertka-316552">Link</a></li>
    <li>The effect of accent or dialect on children’s friendship choices. <em>Věda24</em>, Česká televize. April 2024. <a href="https://www.ceskatelevize.cz/porady/11633975240-veda-24/223411058340017/cast/979591/">Interview (Czech)</a></li>
    <li>Brain Awareness Week: The brain as a filter. <em>Sama doma</em>, Česká televize. March 2026. <a href="https://www.ceskatelevize.cz/porady/1148499747-sama-doma/226562220600037/cast/1174280/">Interview (Czech)</a></li>
    <li>Magazine interview about the brain and neuroscientific research. iDNES. April 2026. <a href="https://www.idnes.cz/onadnes/zdravi/natalie-kikotova-vedkyne-mozek-veda-zkoumani.A260421_102019_zdravi_job">Link</a></li>
  </ul>

  <h3>Debates &amp; talks</h3>
  <ul>
    <li>Panelist, debate: Emotion in language. Ask a Scientist! Prague, Czech Republic. September 2026.</li>
    <li>Presenter: The brain from neurons to behaviour. Žárovky, Opero, Prague, Czech Republic. September 2026.</li>
    <li>Presenter: The brain as a filter: Why we don’t feel every touch. Brain Awareness Week, Czech Academy of Sciences. March 2026. <a href="https://www.tydenmozku.cz/program/akce?id=470&a=mozek-jako-filtr-proc-pri-pohybu-necitime-kazdy-dotek">Abstract</a></li>
    <li>Panelist, live debate: Labyrinth of communication. Czech Academy of Sciences Podcast, Academia Film Olomouc. May 2026. <a href="https://open.spotify.com/episode/64tJtSfYL252PXHAlXEXqF">Podcast (Czech)</a></li>
    <li>Panelist, live debate: How emotions and touch shape communication. Ask a Scientist! Prague, Czech Republic. May 2026.</li>
  </ul>

  <h3>Science communication</h3>
  <ul>
    <li>Social media content creator and volunteer for Soapbox Science Tübingen</li>
    <li>Volunteer at science communication events such as Science Fair, European Day of Languages and Researchers’ Night</li>
    <li>Content creator on Instagram <a href="https://www.instagram.com/mozek.strucne/">@mozek.strucne</a>, introducing brain research to general audiences (in Czech)</li>
    <li>Member of the organizing team of the Winter School of Cognitive Psychology, Czechia (2024)</li>
    <li>Member of the organizing team of the Summer School of Behavioral Economics, CEBEX, Czechia (2022)</li>
  </ul>
</section>

<section id="skills">
  <h2>Skills</h2>
  <div class="skill"><b>Laboratory methods:</b> stereotaxic surgery, viral injection, in vivo electrophysiology, perfusion, vibratome, basic histology, Leica DMi8 wide-field microscope</div>
  <div class="skill"><b>Laboratory animal science:</b> theoretical and practical qualification to perform experiments with laboratory animals (mice) according to Directive 2010/63/EU</div>
  <div class="skill"><b>Human research:</b> EEG, fNIRS, EMG, behavioral designs</div>
  <div class="skill"><b>Data processing:</b> intracellular and extracellular recordings, EEG, fNIRS, behavioral data; statistical analysis</div>
  <div class="skill"><b>Programming:</b>
    <span class="tag">R</span><span class="tag">Matlab</span><span class="tag">Simulink</span></div>
  <div class="skill"><b>Languages:</b>
    <span class="tag">Czech (native)</span><span class="tag">English (C2)</span><span class="tag">German (B2)</span></div>

  <h3>Additional training</h3>
  <ul>
    <li><b>2025</b> · Neural Engineering Summer School, CEITEC BUT &amp; MUNI, Brno, Czechia</li>
    <li><b>2022</b> · Complex Structures in Language and Cognition Summer School, fNIRS workshop, Heidelberg, Germany</li>
    <li><b>2022</b> · Winter School on EEG Data Analysis CuttingEEG, Aix-en-Provence, France</li>
  </ul>
</section>

</main>

<footer>© 2026 Natálie Kikoťová · London, UK</footer>

</body>
</html>
