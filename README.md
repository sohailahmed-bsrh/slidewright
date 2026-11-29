# SlideWright: Multi-Agent Autonomous Presentation Studio

[![React](https://img.shields.io/badge/Frontend-React%20%2B%20Tailwind-61DAFB?style=flat-square&logo=react)](https://react.dev/)
[![Python](https://img.shields.io/badge/Backend-Python%20FastAPI-3776AB?style=flat-square&logo=python)](https://fastapi.tiangolo.com/)
[![Multi-Agent](https://img.shields.io/badge/Architecture-Multi--Agent%20Swarm-purple?style=flat-square)](https://github.com/sohailahmed-bsrh)
[![License: MIT](https://img.shields.io/badge/License-MIT-emerald?style=flat-square)](LICENSE)

An autonomous multi-agent presentation design studio that transforms complex briefs, research documents, and outlines into executive-ready slide decks. Employs a specialized team of AI agents—Content Strategist, Layout Architect, and Visual Critic—to iterate on narrative pacing, typography, and visual hierarchy.

---

## Multi-Agent Architecture

```mermaid
flowchart TD
    A[User Brief / Research Document] --> B[Content Strategist Agent: Narrative Arc & Slide Breakdown]
    B --> C[Layout Architect Agent: Spatial Composition & Visual Flow]
    C --> D[Visual Critic Agent: Aesthetic Evaluation & Quality Audit]
    D -->|Refinement Needed| C
    D -->|Passed Review| E[Rendering Engine: PPTX & Interactive Web Deck]
```

---

## Verified Interface Screenshots

<div align="center">
  <table>
    <tr>
      <td width="50%" align="center">
        <img src="screenshots/1.jpg" alt="Deck Builder" width="100%"/>
        <br/><em>Multi-Slide Deck Workspace</em>
      </td>
      <td width="50%" align="center">
        <img src="screenshots/2.jpg" alt="Outline Ingestion" width="100%"/>
        <br/><em>Narrative Outline & Arc Configuration</em>
      </td>
    </tr>
    <tr>
      <td width="50%" align="center">
        <img src="screenshots/3.jpg" alt="Slide Layout Inspector" width="100%"/>
        <br/><em>Automated Slide Composition & Typography Layout</em>
      </td>
      <td width="50%" align="center">
        <img src="screenshots/4.jpg" alt="Agent Collaboration" width="100%"/>
        <br/><em>Agentic Critic Evaluation & Feedback Loop</em>
      </td>
    </tr>
    <tr>
      <td width="50%" align="center">
        <img src="screenshots/5.jpg" alt="Theme Customization" width="100%"/>
        <br/><em>Palette & Brand Guidelines Customization</em>
      </td>
      <td width="50%" align="center">
        <img src="screenshots/6.jpg" alt="Export Suite" width="100%"/>
        <br/><em>Multi-Format Export: PPTX, PDF, HTML5</em>
      </td>
    </tr>
  </table>
</div>

---

## Production Capabilities

- **Agentic Iteration Loop**: The Visual Critic agent evaluates each slide against design heuristics (contrast ratios, whitespace balance, cognitive load) before approval.
- **Export Compatibility**: Direct download as editable Microsoft PowerPoint (`.pptx`), vector `.pdf`, or standalone animated HTML presentations.
- **Brand Palette Adherence**: Ingests corporate brand tokens (HEX colors, typography, logos) and applies them deterministically across all generated assets.

---

## Local Setup & Reproduction

```bash
git clone https://github.com/sohailahmed-bsrh/slidewright.git
cd slidewright
cp .env.example .env
npm install
npm run dev
```
---

## Author & Engineering Profile

<div align="center">
  <img src="https://avatars.githubusercontent.com/u/359389843?v=4" width="115" height="115" style="border-radius: 50%; border: 3px solid #7C3AED;" alt="Sohail Ahmed"/>
  <br/>
  <h3>Sohail Ahmed</h3>
  <p><strong>AI Engineer | Machine Learning Specialist | Full-Stack AI Developer</strong></p>
  <p>Specialized in autonomous multi-agent systems, multimodal generative AI, enterprise CRM platforms, and full-stack model deployment.</p>

  <p>
    <a href="https://github.com/sohailahmed-bsrh" target="_blank">
      <img src="https://img.shields.io/badge/GitHub-sohailahmed--bsrh-181717?style=flat-square&logo=github" alt="GitHub"/>
    </a>
    <a href="https://sohailahmed-bsrh.github.io/myportfolio/" target="_blank">
      <img src="https://img.shields.io/badge/Portfolio-Live%20Website-0284C7?style=flat-square&logo=google-chrome&logoColor=white" alt="Portfolio"/>
    </a>
    <a href="https://wa.me/923295619719" target="_blank">
      <img src="https://img.shields.io/badge/WhatsApp-%2B92%20329%205619719-25D366?style=flat-square&logo=whatsapp" alt="WhatsApp"/>
    </a>
    <a href="mailto:bsrh.tech@gmail.com">
      <img src="https://img.shields.io/badge/Email-bsrh.tech%40gmail.com-EA4335?style=flat-square&logo=gmail" alt="Email"/>
    </a>
  </p>

  <p>
    <em>Open for collaborative engineering, advanced ML/DL initiatives, and technical leadership roles worldwide.</em>
  </p>
</div>

---

### License
This repository is licensed under the [MIT License](LICENSE) - free for academic, enterprise benchmarking, and commercial deployment.
