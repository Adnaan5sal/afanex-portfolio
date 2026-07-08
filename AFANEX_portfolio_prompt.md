# AFANEX — Full Portfolio Website Prompt

Use this prompt to generate (or regenerate) the AFANEX portfolio site. Copy it into any capable AI builder. It is self-contained and opinionated so the output stays consistent.

---

## ROLE / GOAL

Build a single-file, production-quality personal AI-studio portfolio website (one self-contained `index.html` with inline CSS + vanilla JS, no build step). It must feel like a premium, award-winning creative-studio site in the spirit of trionn.com — restrained, editorial, motion-led — while carrying the AFANEX brand.

## BRAND

- **Studio name:** AFANEX
- **Person behind it:** Adnaan Faisal Ahmed (use the name only — do NOT use the title "founder" or any title; just the name).
- **Logo:** An upward "A" mark built from two strokes meeting at a rounded apex — left stroke white, right stroke a white→blue gradient — plus a short white crossbar lower-left. Wordmark "AFANEX" in a wide-letter-spaced grotesque. Recreate as crisp inline SVG; use it in the loader, nav, hero, and favicon area.
- **Positioning:** An all-in-one AI studio. One person, every AI capability, end to end.
- **Open three ways (this is core):** (1) Hire me — full-time / contract roles; (2) Commission me — freelance projects; (3) Build with me — startup / product partnerships. Present these as three equal cards.

## DESIGN LANGUAGE (match trionn.com)

- **Palette (monochrome + one brand accent):**
  - Background `#040508`
  - Body text `#D8D8D8`, emphasis `#FFFFFF`, secondary `#8A8A8A`, faint `#434343`
  - Hairline borders `rgba(216,216,216,0.10)`
  - Brand accent (AFANEX blue) `#3B74FF` / bright `#5E90FF` — used sparingly: logo, primary CTA, index numbers, ✦ sparkles, underlines, hover states. Everything else stays monochrome.
- **Type:**
  - Display / headings: **Familjen Grotesk** (Google Fonts), medium weight, very tight tracking, oversized.
  - Body: **Inter** (closest free match to Neue Haas Grotesk).
  - Labels / numbers / mono: **Martian Mono** (Google Fonts).
- **Feel:** generous whitespace, hairline-bordered grids, lowercase nav, ✦ sparkle motifs, "Inspire · Innovate · Impact" rotating tagline, Key Facts with leading-zero big numbers (e.g. `08+`, `98%`).
- **Abstract elements (subtle, monochrome + faint blue glow):** morphing blurred blob behind the hero logo, slow concentric dashed rotating rings, low-opacity connected particle field, a few drifting ✦/✶/＋ sparkles, fine grain + ambient radial glows.

## MOTION

- Intro loader: counter 00→100 with a word cycle (Inspire → Innovate → Impact → Welcome), then a line-mask reveal into the hero.
- GSAP + ScrollTrigger: hero parallax, letter-spacing tighten on big headings as they enter.
- IntersectionObserver reveal-on-scroll (staggered).
- Custom blended cursor that scales over interactive elements.
- Rotating hero tagline, animated counters, marquee band, hover spotlight on service cells, accordion project list.
- Smooth 60fps; respect reduced-motion where reasonable; pause canvas when tab hidden.

## STRUCTURE (in order)

1. **Loader** — AFANEX + "Adnaan Faisal Ahmed", progress bar, word cycle.
2. **Nav** — AFANEX logo + wordmark; lowercase links (ways / services / work / path); "Let's Talk" pill; mobile fullscreen menu.
3. **Hero** — AFANEX logo mark; pills "For hire / For projects / For partnerships"; oversized headline "Built to mean intelligence."; one-line studio description; primary CTA; corner metadata (Bengaluru, India · Open 2026 · Hire · Freelance · Build).
4. **Marquee** — scrolling capability list (Chatbots · RAG · AI Image · AI Video · AI Marketing · Automation · Computer Vision · ML Deployment) with ✦ separators.
5. **About** — "AFANEX is the all-in-one AI studio of Adnaan Faisal Ahmed…" statement + two supporting paragraphs.
6. **Key Facts** — four leading-zero stats (AI capabilities 08+, deepfake accuracy 98%, certifications 04, single point of contact 01).
7. **Three Ways to Work** — Hire me / Commission me / Build with me cards, each with bullets + a CTA.
8. **Services (selling section)** — 8-cell hairline grid: AI Chatbots & Assistants, RAG & Knowledge Systems, AI Image Generation, AI Video Generation, AI Marketing & Content, Workflow Automation, Computer Vision, ML Deployment & MLOps. Each with icon + benefit copy. Closing CTA band: "Not sure which AI you need? That's the point — tell me the problem, I'll architect the whole solution."
9. **Selected Work (accordion)** — Lex AI (FLAGSHIP — legal AI assistant, high-level only), Deepfake Detection, RAG Chatbot, PDF→Excel AI, Linux Audit Tool; click to expand description + tech stack.
10. **The Path** — timeline: Consultant (Karnataka State Minority Commission, Aug 2025–present), AI Intern (C-DAC Bangalore, Sep 2024–Jul 2025), B.E AI & ML (Ballari Institute of Technology & Management, 2024 + IJARSCT 2024 publication). Plus 4 certifications (Google AI Essentials, NVIDIA Deep Learning Fundamentals, NVIDIA Accelerated Computing, C-DAC AI Internship).
11. **Manifesto** — centered statement: "Inspire. Innovate. Impact. One studio that can build all of it outweighs five that build pieces."
12. **Contact** — oversized "Let's make something real." mailto; email adnaanafa@gmail.com; phone +91 78991 51526; Bengaluru, India; "Open to: Hire · Freelance · Partnership"; LinkedIn + GitHub.
13. **Footer** — © AFANEX · Adnaan Faisal Ahmed · "Inspire · Innovate · Impact" · back-to-top.

## SOURCE FACTS (truth — use exactly)

- Name: Adnaan Faisal Ahmed · Studio: AFANEX · Location: Bengaluru, India
- Email: adnaanafa@gmail.com · Phone: +91 78991 51526
- LinkedIn: linkedin.com/in/adnaan-faisal-ahmed-3b51b5217 · GitHub: github.com/Adnaan5sal
- Skills: Python, SQL, Java, C; ML, DL, NLP, Generative AI, LLMs, Computer Vision, OCR, Prompt Engineering, RAG, MLOps; TensorFlow, Scikit-learn, Transformers, SpaCy, OpenCV, Pandas, NumPy, Ollama; FastAPI, Flask, Django; Docker, Git, Linux, REST APIs.
- Services offered: chatbots, RAG, AI image generation, AI video generation, AI marketing/content, automation, computer vision, ML deployment.
- Projects: Lex AI (legal AI assistant — keep high-level), Deepfake Detection (CNN: MobileNet/VGG16/XceptionNet; published IJARSCT 2024), LLM RAG Chatbot, AI PDF→Excel OCR system, Linux Security Audit Tool.
- Experience: Karnataka State Minority Commission (Consultant — Technical Support, Aug 2025–present); C-DAC Bangalore (AI Intern, Sep 2024–Jul 2025).
- Education: B.E Artificial Intelligence & ML, Ballari Institute of Technology & Management, 2024.
- Certifications: Google AI Essentials; NVIDIA Deep Learning Fundamentals; NVIDIA Accelerated Computing Fundamentals; C-DAC AI Internship.
- Publication: "Deepfake Detection Using Deep Learning", IJARSCT, 2024.

## TECH / OUTPUT RULES

- One `index.html`, inline `<style>` and `<script>`, no frameworks/build. Google Fonts + GSAP via CDN allowed.
- Fully responsive (desktop / tablet / mobile), accessible landmarks, SEO meta + Open Graph.
- No browser storage APIs. Contact actions use `mailto:`.
- Clean, commented, reusable CSS variables. Production-quality.
- Do NOT use the word "founder" anywhere. Refer to the person as Adnaan Faisal Ahmed and the studio as AFANEX.
