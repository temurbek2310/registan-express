<p align="center">
  <img src="docs/banner.jpg" alt="Registan Express: a night train passing a city in Uzbekistan at sunset" width="100%">
</p>

<p align="center">
  <a href="https://temurbek2310.github.io/registan-express/"><b>▶ Open the live demo</b></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML-CSS-143A40?style=flat-square" alt="HTML and CSS">
  <img src="https://img.shields.io/badge/JavaScript-no%20framework-D8B47E?style=flat-square" alt="JavaScript, no framework">
  <img src="https://img.shields.io/badge/build%20step-none-7C2F31?style=flat-square" alt="No build step">
  <img src="https://img.shields.io/badge/hosted%20on-GitHub%20Pages-1F2A2B?style=flat-square" alt="Hosted on GitHub Pages">
</p>

Registan Express is a concept booking site for a night train from Tashkent to Bukhara. Scrolling flies a camera from the city to an overhead view of the train, the coach roofs open, and you choose a coach and a seat and receive a ticket.

> **Demo only.** The train, prices and times are samples. Nothing is booked, and the site asks for no personal details.

## Preview

<p align="center">
  <img src="docs/fly-in.gif" alt="Animation: the camera dives into a seat, the coach interior opens, then flies back out" width="80%">
</p>

| Scroll-driven flight | Choose your coach |
|:--:|:--:|
| <img src="docs/flight.jpg" alt="Opening view of the train and city"> | <img src="docs/coaches.jpg" alt="Coach selection over the open train"> |
| **Pick a seat** | **Your ticket** |
| <img src="docs/seats.jpg" alt="Seat map on the coach seen from above"> | <img src="docs/ticket-seat.jpg" alt="Ticket for seat 05B inside the coach"> |

<p align="center">
  <img src="docs/confirmed.jpg" alt="Confirmation screen with a side view of the coach" width="80%">
</p>

### On a phone

<p align="center">
  <img src="docs/phone.jpg" alt="Five phone screens: opening, coaches, seats, ticket, confirmation" width="100%">
</p>

## The coaches

| Coach | Sample price | What you choose | Inside |
|---|--:|---|---|
| **Seat** | 150 000 so'm | One of 22 places, 01A to 11B | Cream reclining seats |
| **Lounge** | 320 000 so'm | Open seating | Armchairs, tea tables, suzani |
| **Royal Suite** | 900 000 so'm | One of 3 private rooms | Double bed, carved wood |

<p align="center">
  <img src="docs/ticket-lounge.jpg" alt="Lounge ticket" width="49%">
  <img src="docs/ticket-suite.jpg" alt="Royal Suite ticket" width="49%">
</p>

## Features

- **Scroll-controlled camera flight** drawn on a canvas from 240 frames.
- **One-click selection** of coach, seat or room.
- **Fly-in and fly-out transitions** between the seat map and the coach interior.
- **Natural way back:** scroll up, swipe down, press Esc or use the browser's Back button.
- **Layouts for laptop and phone.**
- **Respects reduced motion** settings for the transitions.

## How it flows

```mermaid
flowchart LR
  A[Scroll: flight] --> B[Choose coach]
  B -->|Seat or Royal Suite| C[Pick seat or room]
  B -->|Lounge| D[Ticket]
  C --> D
  D --> E[Held for you]
```

## Design

<p align="center">
  <img src="docs/palette.svg" alt="Colour palette: teal, suzani red, cream, gold and ink" width="100%">
</p>

- **Type:** [Inter](https://fonts.google.com/specimen/Inter), with tight, heavy headings.
- **Mood:** Silk Road evening light, turquoise domes and suzani textiles.
- **Layout:** full-screen imagery with a small number of solid cards on top.

## Run it locally

There is nothing to install or build.

```bash
git clone https://github.com/temurbek2310/registan-express.git
cd registan-express
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Opening `index.html` directly in a browser also works.

## Project structure

```text
registan-express/
├── index.html         all markup, styles and script
├── frames/            240 images for the scroll flight
├── hero.jpg           banner city view
├── roofed.jpg         overhead view, roofs closed
├── open.jpg           overhead view, roofs open
├── inside-*.jpg       coach interiors
├── side.jpg           side view for the confirmation screen
└── docs/              images used in this README
```

## Deployment

The site is published with GitHub Pages from the `main` branch. Every push to `main` updates the live demo within a few minutes.

## Credits

- Images and video made with Google Flow.
- Code written with Claude.

## About

<!-- Fill in the lines below, then delete this comment. -->

**Name:** _your name_

**Role:** _what you do, for example web designer_

**Location:** _city, country_

**About me:** _two or three sentences about you and why you built this_

**Contact:** _email, Telegram or LinkedIn_

**Available for:** _the kind of work you want to be asked for_
