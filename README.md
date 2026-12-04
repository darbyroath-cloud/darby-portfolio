# darby-portfolio

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Darby Roath | Geography & Environmental Portfolio</title>
<meta name="description" content="The professional portfolio of Darby Roath, an Anthropology and Geography undergraduate interested in GIS, environmental restoration, and visual storytelling.">

<style>
:root {
  --forest: #304c40;
  --sage: #a6b9a0;
  --cream: #f7f5ed;
  --paper: #eeece2;
  --terracotta: #bd7559;
  --ink: #26362f;
  --muted: #68756c;
}

* { box-sizing: border-box; }

html { scroll-behavior: smooth; }

body {
  margin: 0;
  background: var(--cream);
  color: var(--ink);
  font-family: 'Trebuchet MS', Arial, sans-serif;
  line-height: 1.7;
}

h1, h2, h3 {
  font-family: Georgia, 'Times New Roman', serif;
  font-weight: normal;
  line-height: 1.15;
}

a { color: inherit; }

nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 7%;
  background: var(--cream);
  position: sticky;
  top: 0;
  z-index: 10;
  border-bottom: 1px solid #dedfd5;
}

.logo {
  font-family: Georgia, serif;
  font-size: 23px;
  color: var(--forest);
  text-decoration: none;
}

.nav-links {
  display: flex;
  gap: 23px;
}

.nav-links a {
  font-size: 12px;
  text-decoration: none;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.nav-links a:hover { color: var(--terracotta); }

.hero {
  min-height: 620px;
  padding: 100px 10%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  color: white;
  background:
    linear-gradient(90deg, rgba(27,49,39,.86), rgba(27,49,39,.25)),
    url('images/hero-landscape.jpg') center/cover;
}

.eyebrow {
  text-transform: uppercase;
  letter-spacing: 3px;
  font-size: 11px;
  color: #d8c4a6;
}

.hero h1 {
  font-size: clamp(55px, 9vw, 100px);
  margin: 18px 0;
}

.hero p {
  max-width: 550px;
  font-size: 17px;
  color: #f0f0e9;
}

.cta {
  display: inline-block;
  width: fit-content;
  padding: 13px 25px;
  margin-top: 20px;
  background: var(--sage);
  color: var(--forest);
  text-decoration: none;
  font-size: 12px;
  text-transform: uppercase;
  letter-spacing: 1px;
}

section {
  padding: 95px 10%;
  scroll-margin-top: 75px;
}

.section-label {
  color: var(--terracotta);
  font-size: 11px;
  letter-spacing: 3px;
  text-transform: uppercase;
}

.section-title {
  font-size: clamp(35px, 5vw, 54px);
  color: var(--forest);
  margin: 12px 0 30px;
}

.about-grid {
  display: grid;
  grid-template-columns: 1.2fr .8fr;
  gap: 55px;
  align-items: center;
}

.about-image {
  width: 100%;
  min-height: 350px;
  object-fit: cover;
  background: var(--paper);
}

.about-text { max-width: 600px; }

.skills {
  background: var(--forest);
  color: white;
}

.skills .section-title { color: white; }

.skill-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 15px;
  margin-top: 35px;
}

.skill {
  border: 1px solid #718478;
  padding: 25px;
  font-family: Georgia, serif;
  font-size: 19px;
}

.skill small {
  display: block;
  font-family: Arial, sans-serif;
  font-size: 11px;
  color: #c6d1c6;
  margin-top: 8px;
}

.project {
  margin-top: 65px;
  padding-bottom: 55px;
  border-bottom: 1px solid #d9d9ce;
}

.project-top {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 40px;
  align-items: center;
}

.project-number {
  color: var(--terracotta);
  letter-spacing: 3px;
  font-size: 12px;
}

.project h3 {
  color: var(--forest);
  font-size: 35px;
  margin: 12px 0;
}

.project-photo {
  width: 100%;
  height: 310px;
  object-fit: cover;
  background: var(--paper);
}

.project-details {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 25px;
  margin-top: 25px;
}

.project-details h4 {
  color: var(--terracotta);
  font-size: 11px;
  letter-spacing: 2px;
  text-transform: uppercase;
}

.project-details p { font-size: 14px; }

.gallery {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
  margin-top: 20px;
}

.gallery img {
  width: 100%;
  height: 170px;
  object-fit: cover;
  background: var(--paper);
}

.resume {
  background: var(--paper);
  text-align: center;
}

.resume p {
  max-width: 550px;
  margin: 15px auto;
}

.resume .cta {
  background: var(--forest);
  color: white;
}

.ai-note {
  max-width: 750px;
  padding: 30px;
  border-left: 4px solid var(--terracotta);
  background: white;
}

footer {
  padding: 40px 10%;
  background: var(--forest);
  color: white;
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 20px;
}

footer a { color: #d5dfd3; }

@media(max-width: 700px) {
  nav { flex-direction: column; gap: 12px; }
  .nav-links { flex-wrap: wrap; justify-content: center; gap: 12px; }
  .hero { min-height: 500px; padding: 70px 7%; }
  section { padding: 65px 7%; }
  .about-grid, .project-top { grid-template-columns: 1fr; }
  .skill-grid { grid-template-columns: repeat(2, 1fr); }
  .project-details { grid-template-columns: 1fr; gap: 5px; }
  .gallery { grid-template-columns: repeat(2, 1fr); }
}
</style>
</head>

<body>

<nav>
  <a class="logo" href="#home">Darby Roath.</a>
  <div class="nav-links">
    <a href="#about">About</a>
    <a href="#skills">Skills</a>
    <a href="#projects">Projects</a>
    <a href="#resume">Resume</a>
    <a href="#contact">Contact</a>
  </div>
</nav>

<header class="hero" id="home">
  <span class="eyebrow">Anthropology · Geography · Environment</span>
  <h1>Darby<br>Roath.</h1>
  <p>
    Exploring the connections between people, places, and the natural
    environment through research, geographic information systems,
    and creative visual storytelling.
  </p>
  <a href="#projects" class="cta">Explore My Work ↓</a>
</header>

<section id="about">
  <div class="about-grid">
    <div class="about-text">
      <span class="section-label">A Little About Me</span>
      <h2 class="section-title">Curious about the world around me.</h2>
      <p>
        I am an undergraduate student studying Anthropology and
        Geography with a passion for understanding landscapes,
        environmental relationships, and the ways people interact
        with the world around them.
      </p>
      <p>
        My interests include environmental restoration, outdoor
        exploration, GIS and cartography, and creative approaches
        to representing geographic information. I enjoy combining
        analytical thinking with artistic expression through
        photography, painting, drawing, and mapmaking.
      </p>
      <p>
        I hope to pursue a career that allows me to work outdoors,
        explore environmental and geographic questions, and use
        creative and technical skills to communicate meaningful
        information about the world.
      </p>
    </div>
    <img class="about-image"
      src="images/darby-photo.jpg"
      alt="Darby outdoors or working in the field">
  </div>
</section>

<section class="skills" id="skills">
  <span class="section-label">What I Bring to the Table</span>
  <h2 class="section-title">Skills & Interests</h2>
  <p>Combining geographic knowledge, research, technical tools,
     and creative communication.</p>

  <div class="skill-grid">
    <div class="skill">GIS & Mapping
      <small>ArcGIS Pro · Cartography</small>
    </div>
    <div class="skill">Digital Design
      <small>Adobe Photoshop · Image editing</small>
    </div>
    <div class="skill">Environmental Studies
      <small>Native plants · Restoration interests</small>
    </div>
    <div class="skill">Research
      <small>Anthropology · Geography</small>
    </div>
    <div class="skill">Visual Storytelling
      <small>Photography · Painting · Drawing</small>
    </div>
    <div class="skill">Communication
      <small>Writing · Presentations · Visual communication</small>
    </div>
  </div>
</section>

<section id="projects">
  <span class="section-label">Selected Academic & Fieldwork</span>
  <h2 class="section-title">Projects & Experiences</h2>
  <p>A collection of projects exploring environmental restoration,
     aerial imagery, and geographic patterns.</p>

  <article class="project">
    <div class="project-top">
      <div>
        <span class="project-number">PROJECT 01 / ENVIRONMENT</span>
        <h3>Native Plant Garden Restoration</h3>
        <p>
          A garden restoration project at my high school focused
          on incorporating native plants into the landscape.
          This experience introduced me to the importance of
          native vegetation and the role of local plant communities
          in environmental stewardship.
        </p>
      </div>
      <img class="project-photo"
        src="images/native-garden.jpg"
        alt="Native plant garden restoration">
    </div>
    <div class="project-details">
      <div>
        <h4>My Contribution</h4>
        <p>Participated in restoring a high school garden through
           the use of native plants.</p>
      </div>
      <div>
        <h4>Methods & Tools</h4>
        <p>Native plant selection and hands-on garden restoration.
           Add specific plant species and activities here.</p>
      </div>
      <div>
        <h4>Skills Demonstrated</h4>
        <p>Environmental stewardship, ecological awareness,
           teamwork, and hands-on project experience.</p>
      </div>
    </div>
    <div class="gallery">
      <img src="images/garden-1.jpg" alt="Garden restoration photograph 1">
      <img src="images/garden-2.jpg" alt="Garden restoration photograph 2">
      <img src="images/garden-3.jpg" alt="Garden restoration photograph 3">
    </div>
  </article>

  <article class="project">
    <div class="project-top">
      <div>
        <span class="project-number">PROJECT 02 / GIS & FIELDWORK</span>
        <h3>Coastal Restoration & Drone Mapping</h3>
        <p>
          An aerial photography project focused on documenting
          progress in the removal of invasive ice plant along
          Grover Beach, California. Drone imagery provided
          a bird's-eye perspective for observing changes in
          the coastal landscape during herbicide-based removal
          efforts.
        </p>
      </div>
      <img class="project-photo"
        src="images/grover-aerial.jpg"
        alt="Aerial photograph of Grover Beach">
    </div>
    <div class="project-details">
      <div>
        <h4>My Contribution</h4>
        <p>Worked with drone aerial photography to document
           coastal restoration progress.</p>
      </div>
      <div>
        <h4>Methods & Tools</h4>
        <p>Drone aerial photography and visual documentation
           of ice plant removal. Add the specific GIS and
           image-processing tools you used.</p>
      </div>
      <div>
        <h4>Skills Demonstrated</h4>
        <p>Aerial observation, visual documentation, geographic
           thinking, environmental awareness, and photography.</p>
      </div>
    </div>
    <div class="gallery">
      <img src="images/grover-1.jpg" alt="Grover Beach aerial view 1">
      <img src="images/grover-2.jpg" alt="Grover Beach aerial view 2">
      <img src="images/grover-3.jpg" alt="Grover Beach aerial view 3">
    </div>
  </article>

  <article class="project">
    <div class="project-top">
      <div>
        <span class="project-number">PROJECT 03 / CARTOGRAPHY</span>
        <h3>Population & Geological Fault Lines</h3>
        <p>
          A geographic mapping project comparing population
          distribution with the locations of geological fault
          lines. The project explores how human settlement
          patterns and physical geographic features can be
          represented and examined together through spatial data.
        </p>
      </div>
      <img class="project-photo"
        src="images/fault-map.jpg"
        alt="Population and geological fault line map">
    </div>
    <div class="project-details">
      <div>
        <h4>My Contribution</h4>
        <p>Created a map comparing population information
           with the distribution of geological fault lines.</p>
      </div>
      <div>
        <h4>Methods & Tools</h4>
        <p>Geographic data mapping and spatial comparison.
           Add the datasets, ArcGIS Pro tools, and map
           techniques you actually used.</p>
      </div>
      <div>
        <h4>Skills Demonstrated</h4>
        <p>Cartography, spatial thinking, geographic data
           visualization, and visual communication.</p>
      </div>
    </div>
    <div class="gallery">
      <img src="images/fault-1.jpg" alt="Map detail 1">
      <img src="images/fault-2.jpg" alt="Map detail 2">
      <img src="images/fault-3.jpg" alt="Map detail 3">
    </div>
  </article>
</section>

<section class="resume" id="resume">
  <span class="section-label">Professional Background</span>
  <h2 class="section-title">Resume</h2>
  <p>
    Interested in learning more about my education, experience,
    and qualifications? View or download my resume below.
  </p>
  <a href="resume.pdf" class="cta" target="_blank">View My Resume ↗</a>
</section>

<section id="contact">
  <span class="section-label">Let's Connect</span>
  <h2 class="section-title">Stay in Touch.</h2>
  <p>
    I am interested in opportunities involving geography,
    environmental work, GIS, cartography, and outdoor exploration.
  </p>
  <p>
    <strong>LinkedIn:</strong>
    <a href="https://www.linkedin.com/in/darby-roath-18296a451/"
       target="_blank" rel="noopener noreferrer">
      Connect with me on LinkedIn ↗
    </a>
  </p>
</section>

<section style="background:#eeece2;">
  <span class="section-label">Transparency & Technology</span>
  <h2 class="section-title">AI Use Statement</h2>
  <div class="ai-note">
    <p>
      ChatGPT (OpenAI) was used as an AI-assisted tool in the
      development of this professional portfolio. AI helped
      brainstorm the website's structure and visual design,
      organize project descriptions, refine written content,
      and generate HTML and CSS code. I reviewed and customized
      the content to reflect my own academic experiences,
      interests, and skills. The projects and photographs
      featured in this portfolio represent my own work and
      experiences.
    </p>
  </div>
</section>

<footer id="footer">
  <div>
    <h3>Darby Roath.</h3>
    <p>Anthropology · Geography · Environmental Exploration</p>
  </div>
  <p>© 2026 Darby Roath · Professional Portfolio</p>
</footer>

</body>
</html>
