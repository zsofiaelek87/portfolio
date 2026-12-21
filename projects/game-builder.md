# Game Builder

**Stack:** TypeScript

<!-- Entries below are drafted from private repositories by the portfolio agent
     and published only after review. Source code is not public. -->

<!-- portfolio:overview -->

> Mobile PWA that turns a child's description into a playable game, no coding required

## What it is

Children often want to make games but hit an immediate wall the moment any code is involved. Game Builder lets a child type a plain-English idea, refines it through an AI Prompt Coach, and renders a playable game on the spot. It is aimed at kids using phones or browsers, with no install and no prior technical knowledge needed.

## How it works

1. A child types a free-form description of the game they want to make.
2. The AI Prompt Coach rewrites and sharpens the idea into a structured game concept.
3. The app translates the refined concept into Phaser 3 game configuration.
4. Phaser 3 renders the game directly in the browser with no page reload.
5. The finished game is immediately playable on the same screen.

## What makes it interesting

- The AI Prompt Coach layer sits between raw child input and the game engine, acting as a structured translator rather than a direct pass-through.
- The app runs fully without a Gemini API key by falling back to local AI logic, so the core experience is never gated on an external service.
- Phaser 3 handles game rendering inside a React 18 app, requiring careful boundary management between React's virtual DOM and Phaser's canvas lifecycle.
- Every push to main runs TypeScript checks, linting, and a production build before deploying to Firebase Hosting via GitHub Actions, keeping the public URL always in a known-good state.

## Stack

React 18 · TypeScript · Vite · Tailwind CSS · Phaser 3 · Firebase Hosting · Google Gemini API · GitHub Actions

<!-- /portfolio:overview -->

## Recently shipped

<!-- portfolio-entry:game-builder/general/f5e5417 -->
### Turning a child's sentence into a playable game

The hard part is not generating a game — it is generating the *right* game reliably. A child's description is vague, misspelled, and emotionally charged, so a naive prompt-to-code approach produces inconsistent output that breaks silently. The design fix was a deterministic mapping layer that classifies intent first and routes it to a small set of proven game templates (side-scroller, snake, survival swarm), then fills template parameters from the prompt rather than generating freeform logic. This keeps the output space bounded and testable while still feeling generative to the child.

Shareable links were added without a backend by writing game state to Firestore through the public Web API and encoding a short slug into the URL, so a child can hand a link to a parent with no account required.

- Deterministic intent classification keeps generation failure rate near zero
- Stateless sharing via public Firestore — no auth, no server round-trip
- Three distinct game genres covered by composable template architecture

<sub>TypeScript · Firestore · Generative AI · Game Templates</sub>
<!-- /portfolio-entry:game-builder/general/f5e5417 -->
