Implementation Plan - Personal Portfolio Website
Goal
Create a visually stunning, responsive, single-page personal portfolio for a Python Developer & AI Enthusiast from Kerala. The partial will be a single HTML file containing CSS and JS.

Proposed Changes
[Root Directory]
[NEW] 
index.html
Structure: Semantic HTML5 sections (Header, Hero, About, Skills, Projects, Experience, Contact, Footer).
Styles: Embedded CSS in <head>.
CSS Variables for theming (Colors, Fonts).
Flexbox/Grid for layout.
Media queries for mobile responsiveness.
Keyframes for animations (fade-in, slide-up).
Scripts: Embedded JS at end of <body>.
IntersectionObserver for scroll animations.
Event listeners for theme toggle and mobile menu.
Dynamic quote rotator.
Design Details
Theme: Dark mode default (tech/hacker vibe) with Light mode toggle.
Colors:
Primary: Deep Indigo/Purple (modern tech feel).
Accent: Teal/Cyan (for highlights).
Background: Dark Grey/Black (dark mode), Off-white (light mode).
Typography: 'Poppins' from Google Fonts.
Verification Plan
Automated Tests
None (Visual project).
Manual Verification
Render index.html in browser.
Check responsive breakpoints (Mobile, Tablet, Desktop).
Test Theme Toggle functionality.
Verify Navigation scrolling and precise section linking