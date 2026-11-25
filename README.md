# Wilson-Ngene-Portfolio
My Web Page


A clean, responsive, dark-themed personal portfolio showcasing my professional work, key competencies, enterprise experience, and technical projects. Built with modern HTML5, CSS3, and vanilla JavaScript.

---

## 🚀 Live Demo

- **URL:** [https://wilsonngene.github.io/portfolio](https://github.com/JaymieW/Wilson-Ngene-Portfolio.git) 
- **LinkedIn:** [linkedin.com/in/wilson-ngene](https://www.linkedin.com/in/wilson-n-2a9b6689/) 

---

## 🛠️ Built With

* **HTML5** – Structured semantic layout.
* **CSS3** – Custom flexbox architecture, responsive breakpoints, and dark-mode styling.
* **JavaScript (ES6+)** – Interactive tabbed navigation (`opentab` function) and dynamic DOM manipulations.
* **Font Awesome** – Vector icons for UI elements and social integrations.

---

## 💼 Featured Sections

1. **Hero Section:** High-impact professional headline, domain badges, brief overview, and direct CTA links (CV download, contact, and LinkedIn).
2. **About Me:** Interactive tabbed interface covering:
   - **Main Competencies:** Core technical strengths across enterprise architecture and data infrastructure.
   - **Experience:** Overview of roles across key international scientific and humanitarian organizations (SKAO, Save the Children, NRC).
   - **Certifications & Education:** Professional qualifications including Scrum Master,BI certificate, Google project mangement certificate and systems specialization.
3. **Services & Projects:** Breakdown of technical offerings and key deliverables.
4. **Contact Form:** Direct communication form with focused input states.

# Personal Portfolio

Personal portfolio website showcasing projects, technical capabilities, and interactive demos.

## Featured Project: Football Club Revenue Bar Chart Race

Interactive visualization demo integrated into the portfolio, backed by a separately hosted Python/Flask service.

- **Repository:** `https://github.com/JaymieW/football-club-revenue-race`
- **Live Backend:** `https://football-club-revenue-race.onrender.com`

### How the Demo Connects
- The portfolio frontend calls the hosted Flask endpoint on Render and renders the generated animation in `#python-demo-output`[cite: 12].
- Because the backend runs on a Render free instance, the first request after inactivity can take around 50 seconds to wake up[cite: 1].
- Cross-origin requests are enabled on the backend so the portfolio domain can fetch the output directly.

## Local Preview

```powershell
python -m http.server 8000
---

## 📁 Repository Structure

```text
├── index.html            # Main site structure & content
├── style.css             # Global styles, layout flexbox, & themes
├── js/                   # Interactive scripts (tab switching)
├── images/               # Optimized site assets, background textures, & headshots
└── README.md             # Project documentation