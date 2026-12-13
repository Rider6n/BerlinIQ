<p align="center">
  <img src="screenshots/03_question.png" alt="BerlinIQ question screen" width="32%">
  <img src="screenshots/04_answer_revealed.png" alt="BerlinIQ answer revealed" width="32%">
  <img src="screenshots/06_duel.png" alt="BerlinIQ duel" width="32%">
</p>

# BerlinIQ: the Berlin knowledge quiz

**How well do you really know Berlin?**

BerlinIQ is an Android quiz game about Berlin: its districts, history, architecture, people, culture, nightlife, food and transport. You can practise in an endless solo mode or play a timed duel against a computer opponent.

> **Status:** in active development, not yet on Google Play.
> This repository is a **showcase only**: it contains screenshots and a description of the app, not the source code.
> Player names and scores in the screenshots are **sample data**.

---

## Why I'm building it

I live in Berlin and love learning about the city. Most quiz apps about cities have the same problems: the same topic comes up again and again, the answer is sometimes given away in the question itself, and questions are generated automatically, so some of them are wrong.

BerlinIQ takes a different approach:

- **Every question is curated.** There are 470 questions across 8 categories. Each one was checked by hand for facts, and an automatic check rejects any question that hints at its own answer.
- **There's real variety.** A scheduler keeps the same category from coming up twice in a row, keeps related questions (same person, place or answer) far apart, and avoids repeats until most of the bank has been played. This holds across sessions, too.
- **It's built for playing, not scrolling.** The question and all four answers always fit on screen, on any phone or tablet, in portrait or landscape.

---

## App tour

### Sign in
Pick a player alias and your country. The flag appears next to your name in duels.

![Sign in](screenshots/01_sign_in.png)

### Solo practice
An endless stream of questions from all categories. The score and a way out are always visible.

![Question](screenshots/03_question.png)

### Instant feedback
After you answer, the right answer turns green and a wrong pick turns red, then the next question follows automatically.

![Answer revealed](screenshots/04_answer_revealed.png)

### Duels
A 15-question duel against a computer opponent, with an 8-second timer per question and a live score. After each question you see what you and your opponent picked.

![Duel](screenshots/06_duel.png)

### Landscape and tablets
The layout adapts to the screen: in landscape the question sits next to the answers. Text sizes adjust automatically, so nothing is ever cut off.

![Landscape](screenshots/09_landscape.png)

### Light and dark themes, settings
Choose a light, dark or system theme and change your alias and country at any time. The app also tracks your accuracy, best score and duel history.

<p align="center">
  <img src="screenshots/10_light_theme.png" alt="Light theme" width="45%">
  <img src="screenshots/08_settings.png" alt="Settings" width="45%">
</p>

---

## Design choices

- **Calm, readable background.** The background colour changes slowly: it holds a colour for 35–70 seconds, then cross-fades over 8 seconds. It never flashes during a game, and question and answer cards stay fully opaque for contrast.
- **Player-friendly ads.** The app will be free. A short ad can appear at most once every 15 answered questions (counted across games) and never sooner than 3 minutes after the previous one. Ads only appear at natural pauses, never during a timed duel. EU/UK players get Google's consent form and a "Privacy options" entry in Settings.
- **Tested layout.** Automated tests render the longest question and the longest answers on six screen sizes, from a small phone to a tablet in landscape, and check that everything fits.

---

## Tech stack

| Area | Technology |
|---|---|
| App | Kotlin, Jetpack Compose, Material 3 |
| Architecture | MVVM (ViewModel + StateFlow), services and repository layer |
| Data | Room (SQLite), Moshi, curated question bank (JSON asset) |
| Ads and privacy | Google AdMob, Google User Messaging Platform (consent) |
| Quality | JUnit, Robolectric, Roborazzi screenshot tests, GitHub Actions CI |
| Question tooling | Node.js scripts that build and validate the question bank |

---

## Roadmap

- Online duels against other players (today the opponent is simulated)
- More categories and questions, plus German and Italian versions
- Release on Google Play

---

<p align="center"><sub>Built by <a href="https://github.com/Rider6n">Rider6n</a>, Berlin.</sub></p>
