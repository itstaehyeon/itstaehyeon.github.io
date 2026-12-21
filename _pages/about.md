---
layout: about
permalink: /
subtitle:

profile:
  align: right
  image: prof_pic.JPG # add your photo as assets/img/prof_pic.JPG
  image_circular: false

# Features kept OFF for now. Flip to true once you have content.
selected_papers: false # papers marked selected={true} in _bibliography/papers.bib
social: true # email / GitHub icons from _data/socials.yml

announcements:
  enabled: false # news items in _news/
  scrollable: true
  limit: 5

latest_posts:
  enabled: false # blog posts in _posts/
  scrollable: true
  limit: 3
---

<style>
/* Korean font for the Korean name only (subset to these 3 glyphs) */
@import url("https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@300&text=%EA%B9%80%ED%83%9C%ED%98%84&display=swap");
/* Two-column layout (desktop): name, photo, links on the left; text on the right */
@media (min-width: 768px) {
  .post { display: grid; grid-template-columns: 260px 1fr; grid-template-rows: auto auto 1fr auto; column-gap: 3rem; }
  .post > header.post-header { grid-column: 1; grid-row: 1; margin-bottom: 1rem; }
  .post > header .post-title { font-size: 1.6rem; line-height: 1.15; }
  .post > header .desc { font-size: 0.9rem; }
  .post > article { display: contents; }
  .post .profile { grid-column: 1; grid-row: 2 / span 2; align-self: start; float: none !important; width: 100% !important; margin: 0 !important; }
  .post .profile figure { margin-bottom: 0; }
  .post article > .clearfix { display: contents; }
  .post .intro { grid-column: 2; grid-row: 2; margin-top: 1.5rem; } /* starts one line (24px) below the photo top */
  .post .intro > :first-child { margin-top: 0; }
  .post .intro > :last-child { margin-bottom: 0; }
  .post .cv { grid-column: 1 / -1; grid-row: 4; margin-top: 4rem; }
  .post article > .social { grid-column: 2; grid-row: 3; align-self: end; margin: 1rem 0 1.5rem 0; text-align: left; } /* icons under the text; margin-top keeps a paragraph-sized gap when the text is taller than the photo (narrow windows); 24px gap above and below the block = vertically centered on the photo */
  .post article > .social .contact-icons { font-size: 1.6rem; line-height: 1; }
}
/* Name in one weight (no bold first name) */
.post-title .font-weight-bold { font-weight: inherit !important; }
/* Korean name after the English name: "Taehyeon Kim, 김태현" (comma in Roboto, Hangul in Noto Sans KR) */
.post-title::after { content: ", 김태현"; font-family: Roboto, "Noto Sans KR", sans-serif; font-size: inherit; font-weight: inherit; color: inherit; margin-left: -0.25em; /* cancels the space the theme leaves after "Kim" */ }
/* Brand colors for affiliation links (from each site's own logo/theme) */
article a[href^="https://coco-kaist.github.io"], article a[href^="https://hyunw.kim"] { color: #125FB8; }
article a[href^="https://gsai.kaist.ac.kr"] { color: #004C98; }
article a[href^="https://d2sf.naver.com"] { color: #03C75A; } /* NAVER green */
article a[href^="https://www.oaqcorp.com"] { color: #444444; } /* OAQ: dark gray */
/* Lighter tints in dark mode so the links stay readable */
html[data-theme="dark"] article a[href^="https://coco-kaist.github.io"], html[data-theme="dark"] article a[href^="https://hyunw.kim"] { color: #7DA7D8; }
html[data-theme="dark"] article a[href^="https://gsai.kaist.ac.kr"] { color: #80A6CC; }
html[data-theme="dark"] article a[href^="https://www.oaqcorp.com"] { color: #BBBBBB; }
/* Section spacing + thin line under each CV heading */
.post .cv h3 { font-size: 1.5rem; margin-top: 3.7rem; margin-bottom: 0.9rem; padding-bottom: 0.35rem; border-bottom: 1px solid rgba(127, 127, 127, 0.3); }
.post .cv h3:first-child { margin-top: 0; }
/* CV entries: title on the left, dates right-aligned */
.cv-entry { margin-bottom: 0.9rem; }
.cv-head { display: flex; justify-content: space-between; align-items: baseline; gap: 1rem; flex-wrap: wrap; }
.cv-date { white-space: nowrap; }
/* Navbar: hide "about" link and search, keep only the theme toggle */
.navbar .nav-item { display: none !important; }
/* Theme toggle as emoji: current mode */
#light-toggle i { display: none !important; }
#light-toggle::before { content: "☀️"; font-size: 1.25rem; }
html[data-theme="dark"] #light-toggle::before { content: "🌙"; }
/* ---------- Footer: small centered text under a thin line (not a fixed black bar) ---------- */
footer { position: static !important; background: transparent !important; color: inherit !important; border-top: none !important; margin-top: 0 !important; padding-top: 0 !important; } /* drop the theme's own full-width line */
footer .container { width: calc(100% - 32px); max-width: 900px; margin-left: auto !important; margin-right: auto !important; border-top: 1px solid rgba(127, 127, 127, 0.3); margin-top: 2.5rem !important; padding: 1rem 0 2rem !important; text-align: center; font-size: 0.75rem; opacity: 0.7; }
footer a { color: inherit !important; text-decoration: underline; }
/* ---------- Phones / narrow screens ---------- */
@media (max-width: 767.98px) {
  .post > header .post-title { font-size: 1.6rem; word-break: keep-all; } /* keep "김태현" on one line */
  .post > article { display: flex; flex-direction: column; } /* order: photo, links, text */
  .post .profile { order: 1; width: 200px !important; max-width: 60%; float: none !important; margin: 0 0 1rem 0 !important; }
  .post article > .social { order: 2; text-align: left; margin-bottom: 1.5rem; }
  .post article > .social .contact-icons { font-size: 1.6rem !important; }
  .post article > .clearfix { order: 3; }
  .cv-head { flex-direction: column; gap: 0; } /* date goes under the title */
  .cv-date { font-size: 0.85em; opacity: 0.75; }
  .post .intro > :last-child { margin-bottom: 0; }
  .post .cv { margin-top: 3.7rem; } /* same gap as between the other sections */
  footer .container { max-width: none; width: auto; margin-left: 16px !important; margin-right: 16px !important; }
}
@media (max-width: 575.98px) {
  /* No hamburger menu: keep the theme toggle visible at top-right */
  #navbar .navbar-toggler { display: none !important; }
  #navbar > .container { position: relative; min-height: 48px; }
  #navbar .navbar-collapse { display: flex !important; }
  #navbar .toggle-container { position: absolute; right: 1rem; top: 50%; transform: translateY(-50%); }
}
</style>

<script>
  // Two-state theme toggle (light <-> dark) instead of light -> dark -> system
  toggleThemeSetting = () => {
    const now = document.documentElement.getAttribute("data-theme");
    setThemeSetting(now === "dark" ? "light" : "dark");
  };
  // On phones the theme's menu is collapsed behind a hamburger; un-collapse it (only the toggle is inside)
  var navMenu = document.getElementById("navbarNav");
  if (navMenu) navMenu.classList.remove("collapse");
</script>

<div class="intro" markdown="1">

**Hello, it's Taehyeon.**

I'm a Computer Science student at KAIST and currently an undergraduate intern at [COCO Lab](https://coco-kaist.github.io/), [KAIST AI](https://gsai.kaist.ac.kr/), advised by [Hyunwoo Kim](https://hyunw.kim/).

I believe data serves as the textbook that helps AI understand humankind, and beyond that, society and the world. From this perspective, I'm interested in how to evaluate what makes data good for a specific model, and how both the data and the evaluation criteria should change as the model grows through training. Ultimately, I hope models can truly learn the social intelligence that lets people understand and relate to one another, so that AI can coexist with humans in a way that benefits both.

</div>

<div class="cv">

<h3>Education</h3>

<div class="cv-entry">
  <div class="cv-head"><span><strong>Korea Advanced Institute of Science and Technology (KAIST)</strong></span><span class="cv-date">Feb 2022 – Present</span></div>
  <div>B.S. in Computer Science, Minor in Business and Technology Management</div>
</div>

<div class="cv-entry">
  <div class="cv-head"><span><strong>Technische Universität Berlin</strong></span><span class="cv-date">Oct 2025 – Feb 2026</span></div>
  <div>Exchange Student, Industrial Engineering and Management</div>
</div>

<h3>Experience</h3>

<div class="cv-entry">
  <div class="cv-head"><span><strong>Undergraduate Researcher</strong> — <a href="https://coco-kaist.github.io/">COCO Lab</a>, KAIST AI</span><span class="cv-date">Aug 2026 – Present</span></div>
  <div aria-hidden="true">&nbsp;</div> <!-- placeholder line: replace with a one-line description later -->
</div>

<div class="cv-entry">
  <div class="cv-head"><span><strong>Military Service</strong> — Republic of Korea Army</span><span class="cv-date">Apr 2024 – Sep 2025</span></div>
  <div>Honorably discharged as a Sergeant.</div>
</div>

<div class="cv-entry">
  <div class="cv-head"><span><strong>Campus Partner</strong> — <a href="https://d2sf.naver.com/en">NAVER D2SF</a></span><span class="cv-date">Sep 2023 – Mar 2024</span></div>
  <div>Researched tech trends and sourced promising early-stage startups.</div>
</div>

<div class="cv-entry">
  <div class="cv-head"><span><strong>Product Engineer</strong> — <a href="https://www.oaqcorp.com/">OAQ</a></span><span class="cv-date">Mar 2023 – Mar 2024</span></div>
  <div>Early-stage member at a deep-tech startup, working on product commercialization.</div>
</div>

<h3>Scholarships</h3>

<div class="cv-entry">
  <div class="cv-head"><span><strong>Achievement Scholarship</strong> — Daejeon Youth Tomorrow Foundation</span><span class="cv-date">2026</span></div>
</div>

</div>
