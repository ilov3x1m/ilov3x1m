## Hi, I'm Isaiah

I'm a student developer who likes building practical tools in Python and TypeScript. My main project turns slides into notes in your own handwriting. I'm also building a web app for documenting urban exploration locations.

## Projects

### Handwriting Notes App
[Download it or open it in your browser](https://github.com/ilov3x1m/handwriting-notes-app)

An app that turns PowerPoint slides, PDFs and typed text into notes in your own handwriting, using samples you write once on any tablet with a pen, such as an iPad. My idea and design, built with Claude Code and set up for 8 classmates.

**Technologies:** Python, Swift, CSS, JavaScript, Streamlit, PyMuPDF, Pillow, NumPy, ReportLab, python-pptx

- Generates a printable template, then extracts and cleans each handwritten character from the exported PDF.
- Measures letter and word spacing and renders text with natural variation, handwritten punctuation and bullets.
- Free apps for Windows, Mac and Linux, and a browser version for iPads, tablets and Chromebooks. Your notes and handwriting stay on your own device.
- 615 automated tests; nearly all use synthetic data, so no personal handwriting is needed to run them.

### UrbanExplorer (private project, in development)

A location database for urban explorers in the United States. Each location page shows its safety profile and legal status before the description, and the project is built around community contributions that are reviewed by moderators. The code is in a private repository, so there is no public link.

**Technologies:** Next.js, React, TypeScript, Supabase (PostgreSQL with row-level security), Tailwind CSS, Mapbox, Sentry

- Search, filtering and a map view for finding locations.
- Community features: saved locations, comments, flags, and notifications.
- Admin moderation queues with an audit log, contributor trust levels, and location verification.
- Server-side rate limiting, and precise coordinates are never sent to the browser.
- Status: feature-complete for a closed beta and being prepared for launch; not publicly released yet.

## Languages and tools

Python (Streamlit, PyMuPDF, Pillow, NumPy, ReportLab, python-pptx), Swift, TypeScript, Next.js and Supabase (UrbanExplorer, private), Git and GitHub.
