# Antonio Marchese — UX Portfolio (UX204)

A basic, static UX portfolio: plain HTML and one CSS file, no build step.

## Structure

```
index.html              Homepage: elevator pitch, navigation, 4 featured projects, call to action
about.html              Bio, how I work, experience & education, links, contact
resume.html             Web resume + link to a downloadable PDF
work/
  ms5-website.html      Case study: MS-5 Prototyping Station Website (IA)
  course-registration.html  Case study: Laurier course registration redesign
  retail-benchmark.html Case study: Best Buy vs Staples usability benchmark
  cpr-psa-poster.html   Case study: "Be the Beat" CPR poster (contract)
css/style.css           Shared styles for every page
images/                 Project thumbnails (placeholder SVGs)
files/                  Put your resume PDF here
```

Every case study follows the same three sections:
**01 Context & role → 02 Process & artifacts → 03 Outcome & learnings.**

## Before you share it — fill in the placeholders

- [ ] Replace `your.email@example.com` everywhere (find & replace across all files)
- [ ] Replace `https://www.linkedin.com/in/your-profile` with your LinkedIn URL
- [ ] Add `files/Antonio-Marchese-Resume.pdf`
- [ ] Add a headshot and swap the portrait placeholder in `about.html`
- [ ] Replace each striped `.placeholder` box with a real image:
      `<img src="../images/your-image.png" alt="What the image shows">`
- [ ] Fill every yellow highlighted note (`<span class="todo">…</span>`), then remove the span
- [ ] Swap the SVG thumbnails in `images/` for real project screenshots (keep a 16:10 ratio)

## Publish with GitHub Pages

Settings → Pages → Source: **Deploy from a branch** → Branch: `main`, folder `/ (root)` → Save.
The site will be live at `https://toniooooo10.github.io/UX204/`.

## Design notes

- Navigation is limited to four items (Work, About, Resume, Contact) to keep choices fast (Hick's Law).
- Navy carries the structure; signal orange is used only for calls to action so they stand out.
- The pitch, featured work and contact appear in that order on the homepage, so a hiring manager sees who, what and how to reach you without digging.
- Semantic HTML, a skip link, visible focus styles and reduced-motion support for accessibility.
