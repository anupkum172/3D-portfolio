# Project Requirements Document

## Product Vision

Build a futuristic 3D-style sci-fi portfolio website for Anup Kumar Yadav. The experience should feel cinematic and interactive while using simple web technologies: HTML, CSS, JavaScript, and scroll-controlled background video.

The core illusion is that the user is moving through a 3D world. When the user scrolls down, the video advances. When the user scrolls up, the video moves backward.

## Goals

- Create an immersive futuristic portfolio.
- Synchronize video playback with scroll progress.
- Present clear Hero, About, Projects, Skills, and Contact sections.
- Keep the UI responsive for desktop, tablet, and mobile.
- Keep performance acceptable for a static website.
- Deliver a GitHub-ready repository with clear documentation.

## Target User Experience

Users should feel like they are navigating a cinematic sci-fi interface rather than a normal flat portfolio. The design should be modern, memorable, smooth, and interactive without making the content hard to read.

## Website Structure

### Hero Section

- Full-screen futuristic video background.
- Name and positioning statement.
- Primary action to view projects.
- Secondary action to contact.
- Short stats or highlights.

### About Section

- Scroll-synchronized video background.
- Short introduction for Anup Kumar Yadav.
- Profile card with key technologies and role details.

### Projects Section

- Featured project cards.
- Short descriptions and technology tags.
- Placeholder links that can be replaced with real case studies or GitHub URLs.

### Skills Section

- Scroll-synchronized video background.
- Animated skill bars for HTML, CSS, JavaScript, React, GitHub, and UI animation.

### Contact Section

- Contact message and social links.
- Demo contact form with client-side validation.

## Visual Requirements

- Futuristic sci-fi theme.
- Neon cyan, violet, and pink accents on a dark background.
- Glass-style panels and subtle glow effects.
- Smooth reveal animations.
- 3D hover tilt effects on cards.
- Background particle or star field for depth.
- Clear text contrast and readable spacing.

## Technical Requirements

- Use HTML, CSS, and JavaScript.
- Store generated videos in the `Videos/` folder.
- Name videos simply as `1.mp4`, `2.mp4`, `3.mp4`, and optionally `4.mp4`.
- Use scroll progress to control each video section's `currentTime`.
- Keep scripts lightweight and framework-free.
- Support mobile navigation.
- Include reduced-motion handling for accessibility.

## Performance Requirements

- Use `preload="metadata"` for videos.
- Avoid unnecessary dependencies.
- Use `requestAnimationFrame` for scroll updates.
- Keep animations GPU-friendly where practical.
- Provide responsive fallbacks for smaller screens.

## Acceptance Checklist

- Video scroll synchronization is smooth.
- UI is responsive.
- Animations feel natural.
- Performance is acceptable for local preview and GitHub Pages.
- Website matches the futuristic portfolio vision.
- Repository contains README, PRD, source files, and video assets.
