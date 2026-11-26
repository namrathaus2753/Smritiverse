# SmritiVerse 🌸

**Every memory matters. Every moment connects.**

SmritiVerse is an accessible, browser-based student prototype for personalized cognitive engagement, everyday memory assistance and family-centered support for older adults living with dementia. Inspired by the SIH26003 project challenge and aligned with SDGs 3, 9 and 10.

## Explore the website

Once GitHub Pages is enabled, visit the website from this repository's Pages deployment link. To run locally, open `index.html` in a modern browser. No package installation or build step is required.

## Features

- Illustrated, interactive Memory Village with an alternative list view.
- Six games: Memory Bloom, Village Market, My Daily Kitchen, Pattern Weaver, Where Does It Belong?, and My Memory Match.
- Gentle hints, selectable difficulty and non-competitive garden rewards.
- Memory DNA records and photo-based personalized matching games.
- Memory Rescue: local, rule-based retrieval of saved memories; unknown information is not invented.
- Daily routines, family messages, optional voice recordings and a memory time capsule.
- Caregiver dashboard with locally recorded activity history and sample data.
- Text size, high contrast, reduced motion and browser-supported speech.

## Technology

Self-contained HTML, CSS, JavaScript and SVG illustrations adapted from the recovered Lovable prototype. Uses browser local storage, speech synthesis and optional microphone recording where supported. No paid API or backend is required for the demo.

## Publish with GitHub Pages

1. Open **Settings → Pages**.
2. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
3. Use the website link displayed by GitHub after deployment succeeds.

## Testing and limitations

The standalone prototype was previously tested in an isolated Chromium environment for navigation, six game completion flows, memory lookup, routines, family text messages, caregiver activity, high contrast and a mobile layout. Browser storage was tested with a test double; actual microphone, audio playback and device-specific persistence remain to be verified.

This is a student demonstration, not a clinical device or a production healthcare service. It does not diagnose or treat dementia, and activity metrics are not clinical assessments. There is no authenticated backend, remote family messaging, multilingual interface or live generative AI. Use fictional data only. Locally saved information does not sync between devices. No medication recommendations or automated medical reminders are provided.

## Sustainable Development Goals

- [SDG 3 — Good Health and Well-being](https://sdgs.un.org/goals/goal3): meaningful engagement and daily support.
- [SDG 9 — Industry, Innovation and Infrastructure](https://sdgs.un.org/goals/goal9): inclusive digital innovation.
- [SDG 10 — Reduced Inequalities](https://sdgs.un.org/goals/goal10): accessible technology for older adults.

## Project status

Standalone student prototype adapted from the original Lovable project. Future work includes secure authentication, consent-based cloud storage, validated multilingual support and usability research. The original Lovable repository is separate.
