# Purr & Co — Interactive Cat Adoption Prototype

![Purr & Co home screen](images/03-home.webp)

Purr & Co is an interactive website prototype for cat adoption, designed in Figma for an Introduction to Interaction Design course. Instead of showing visitors a long list of cats and leaving them to guess, it guides them through a short journey: answer three questions, get matched with a cat that fits their lifestyle, then go through a simple adoption flow.

**Try the prototype:** [Open Purr & Co in Figma](https://www.figma.com/design/QscsMBljldv7DrIVTuqUoc)

## The idea

Choosing a cat is not only about looks. A calm cat suits a quiet home, while a playful one needs time and energy. Many adoption pages skip this and present cats as a catalogue. Purr & Co starts from the person instead: a three-question match quiz about their day, their activity level, and the kind of companion they want. The result is a match with a percentage, so the recommendation feels personal rather than random.

The whole experience follows three steps:

**Match → Adopt → Care**

1. **Match** — a short quiz finds a cat that fits the visitor's lifestyle.
2. **Adopt** — a clear, friendly adoption form with a confirmation step.
3. **Care** — small care notes for each cat, so adoption does not end at the form.

## How the prototype works

Every screen below is connected in Figma's prototype mode, so the whole journey can be clicked through like a real website. The loading screens play on a timer and move to Home. From Home, the visitor starts the three-question quiz; each answer moves to the next question with the progress bar updating (33%, 66%, 100%). The last answer decides which of the three match results opens — Mochi, Biscuit, or Luna — each with a match percentage. From a result, the visitor opens that cat's full profile, then the adoption form, then a confirmation screen. Navigation buttons, the feedback screen, the Our Cats page, and small Timo and Lilo overlays are all wired into the same flow, with Back buttons returning to the previous step. In total the prototype has 19 screens and 176 working interactions, with no broken destinations.

## Features

- **19 connected screens** forming one complete, clickable user flow
- **3-question match quiz** with progress indication
- **Cat profiles with match percentages**, personality traits, and care notes
- **Cat detail pages** for a closer look before deciding
- **Adoption form demo** with tap-to-fill fields and a confirmation screen
- **Feedback screen** with star ratings for design, ease of use, matching, and overall experience
- **Two mascots, Timo and Lilo**, who guide the visitor through the site
- Consistent navigation, buttons, and visual style across every screen

## Screens

All 19 screens of the prototype, in flow order:

### 01 · Loading

The opening loading screen, with Timo and Lilo running while the match journey starts.

![01 · Loading](images/01-loading.webp)

### 02 · Loading — running

The loading animation in progress, with the progress bar moving toward the home screen.

![02 · Loading — running](images/02-loading-running.webp)

### 03 · Home

The home screen: the idea, the three steps (Match, Adopt, Care), and the start of the quiz.

![03 · Home](images/03-home.webp)

### 04 · Match quiz — Question 1

First quiz question about how the visitor's day usually looks, with progress shown.

![04 · Match quiz — Question 1](images/04-quiz-q1.webp)

### 05 · Match quiz — Question 2

Second question about the visitor's favourite thing to do with a cat.

![05 · Match quiz — Question 2](images/05-quiz-q2.webp)

### 06 · Match quiz — Question 3

Third question: if your cat were a word, which one? This answer decides the match.

![06 · Match quiz — Question 3](images/06-quiz-q3.webp)

### 07 · Match result — Mochi

Mochi's match result with her percentage and personality balance.

![07 · Match result — Mochi](images/07-result-mochi.webp)

### 08 · Match result — Biscuit

Biscuit's match result with his percentage and personality balance.

![08 · Match result — Biscuit](images/08-result-biscuit.webp)

### 09 · Match result — Luna

Luna's match result with her percentage and personality balance.

![09 · Match result — Luna](images/09-result-luna.webp)

### 10 · Cat details — Mochi

Mochi's full profile: age, traits, care notes, and the adopt action.

![10 · Cat details — Mochi](images/10-details-mochi.webp)

### 11 · Cat details — Biscuit

Biscuit's full profile: age, traits, care notes, and the adopt action.

![11 · Cat details — Biscuit](images/11-details-biscuit.webp)

### 12 · Cat details — Luna

Luna's full profile: age, traits, care notes, and the adopt action.

![12 · Cat details — Luna](images/12-details-luna.webp)

### 13 · Adoption form

The adoption request form demo, with tap-to-fill fields.

![13 · Adoption form](images/13-adopt.webp)

### 14 · Confirmation

Confirmation that the adoption request was sent.

![14 · Confirmation](images/14-confirmation.webp)

### 15 · Credits

The credits screen for the project.

![15 · Credits](images/15-credits.webp)

### 16 · Feedback

A feedback screen with star ratings for design, ease of use, matching, and overall experience.

![16 · Feedback](images/16-feedback.webp)

### 17 · Our Cats — Meet Timo and Lilo

Meet Timo and Lilo, the two real cats behind Purr & Co and the reason every match starts with a quiz.

![17 · Our Cats — Meet Timo and Lilo](images/17-our-cats.webp)

### 18 · Overlay — Timo

A small interactive overlay that appears for Timo.

![18 · Overlay — Timo](images/18-overlay-timo.webp)

### 19 · Overlay — Lilo

A small interactive overlay that appears for Lilo.

![19 · Overlay — Lilo](images/19-overlay-lilo.webp)

## Prototype flow overview

The full canvas inside Figma, with arrows showing how the screens connect through the prototype flow — from loading and Home, through the quiz, results, and cat details, to adoption, confirmation, feedback, and the Timo and Lilo overlays.

![Purr & Co prototype flow overview with connection arrows](images/20-prototype-flow.webp)

## Tools

- **Figma** — interface design, components, and interactive prototyping

## What I learned

- Designing a complete **user flow** before designing individual screens
- **Interaction design** basics: clear actions, visible progress, and feedback after every step
- Building a **clickable prototype** where every button leads somewhere real
- Keeping a consistent visual system — colors, typography, spacing, and components — across 19 screens
- Designing for a feeling, not only a function: the site had to feel warm and trustworthy, because adoption is an emotional decision

## Note

Purr & Co is a **Figma prototype**, not a coded application. It demonstrates the design and the interaction flow; the match percentages and form fields are simulated inside the prototype, as Figma cannot run real logic or accept typed input. Building a coded version with HTML, CSS, and JavaScript is a possible next step.
