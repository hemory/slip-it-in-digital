# Product Requirements Document (PRD)
## Slip It In Digital — The Secret Phrase Party Game

---

## 1. Overview

**Slip It In** is a social party game where players are secretly assigned phrases they must naturally "slip" into real conversation without getting caught by other players. The physical card game (published by Asmodee, 2024) is played over the course of a social gathering — not as a sit-down board game, but as an ambient layer on top of real-life interaction.

This document defines the requirements for a **digital adaptation** that preserves the core social deduction mechanic while enabling new modes of play — both in-person (phone-as-controller) and remote (text/voice chat).

---

## 2. Problem Statement

The physical game is limited by:
- **Fixed phrase cards** — once you've seen them all, replayability drops
- **No scoring enforcement** — honor system for tracking who slipped what
- **In-person only** — no way to play remotely with friends
- **No record of hilarious moments** — great slips are lost to memory
- **Setup friction** — distributing cards without others seeing

A digital version solves all of these while preserving the social magic.

---

## 3. Target Audience

- Adults 17+ (matches the physical game's rating)
- Friend groups, families, party hosts
- Remote friend groups who want asynchronous or real-time social games
- Streamers and content creators looking for interactive audience games

---

## 4. Game Rules (Core Mechanics)

### 4.1 Physical Game Summary
1. Each player secretly receives a set of phrase cards (typically 3–5 per round)
2. Players go about their normal social interactions (dinner, party, hangout)
3. Each player must naturally work their assigned phrases into conversation
4. Other players can "call out" (bust) someone if they suspect a phrase was slipped in
5. **Successful slip** = points for the slipper
6. **Successful bust** = points for the buster; slipper loses that phrase's points
7. **False accusation** = penalty for the accuser
8. Game ends after a set time period or when all phrases are used
9. Player with the most points wins

### 4.2 Phrase Examples
Phrases range from mildly odd to hilariously specific:
- "Walk the plank"
- "Keep your shirt on"
- "Pocket jerky"
- "Pineapple on pizza is fine, but grapes?"
- "I used to think mangoes were man-made fruits"
- "Slippery when wet"
- "McDonald's pizza"
- "What Disney princess are you?!"

Phrases are balanced to be *possible* to slip in naturally, but unusual enough to be detectable.

---

## 5. Digital Adaptation — Game Modes

### 5.1 🎉 Party Mode (In-Person + Phone)
The primary mode — closest to the original game.

- **Setup**: Host creates a game room; players join via code on their phones
- **Distribution**: Each player's phone shows their secret phrases (private screen)
- **Timer**: Configurable game duration (30 min, 1 hour, 2 hours, "all night")
- **Claiming**: When a player slips a phrase, they tap it on their phone to mark it as "slipped" (timestamped)
- **Busting**: Any player can open the app and hit "BUST" to accuse a specific player, selecting from recent moments
- **Resolution**: The accused reveals whether the bust was correct
- **Scoreboard**: Live leaderboard visible on all devices or a shared screen

### 5.2 💬 Text Chat Mode (Remote)
For remote play via the app's built-in text chat.

- Players converse in a group text chat within the app
- Each player has secret phrases displayed in a private panel
- Players try to work phrases into the text conversation naturally
- "Bust" button appears next to each message — tap to challenge
- AI-assisted detection can optionally highlight suspicious messages
- Good for asynchronous play over hours or days

### 5.3 🎙️ Voice Chat Mode (Remote Real-Time)
For remote play with real-time voice.

- Built-in voice chat room (or integration with Discord/etc.)
- Phrases shown privately on screen
- Players tap "Slipped It" when they use a phrase
- Others tap "BUST" in real time during the call
- Optional: Speech-to-text transcription for post-game highlights

### 5.4 🎯 Challenge Mode (Single-Player / Practice)
- AI-powered conversation partner (chatbot)
- Player must slip phrases into a conversation with the AI
- AI rates how natural each slip was (1–5 stars)
- Good for practice and solo entertainment

### 5.5 📺 Streamer Mode
- Audience can see phrases (or some subset) via overlay
- Audience votes on whether a slip was detected
- Integration with Twitch/YouTube chat for audience participation

---

## 6. Feature Requirements

### 6.1 Core Features (MVP — v1.0)

| Feature | Description | Priority |
|---|---|---|
| Game Room Creation | Host creates room with shareable join code | P0 |
| Player Join Flow | Players join via code, set display name / avatar | P0 |
| Phrase Assignment | Random phrase distribution from curated database | P0 |
| Private Phrase View | Each player sees only their own phrases on their device | P0 |
| Slip Claim | Player marks a phrase as "slipped" on their device | P0 |
| Bust Mechanic | Player accuses another of slipping a phrase | P0 |
| Scoring System | Points for slips, busts, and penalties for false accusations | P0 |
| Live Scoreboard | Real-time leaderboard visible to all players | P0 |
| Game Timer | Configurable game duration with notifications | P0 |
| Phrase Database | Curated library of 500+ phrases across categories | P0 |
| Game End Summary | Final scores, best slips, funniest moments recap | P1 |
| Sound Effects | Celebration sounds for slips, alert sounds for busts | P1 |

### 6.2 Enhanced Features (v1.5)

| Feature | Description | Priority |
|---|---|---|
| Text Chat Mode | Built-in group chat for remote play | P1 |
| Custom Phrases | Players can add their own phrases to the pool | P1 |
| Phrase Categories | Filter by theme (pop culture, food, workplace, holiday, etc.) | P1 |
| Difficulty Levels | Easy / Medium / Hard phrases with different point values | P1 |
| Game History | View past games, scores, and memorable moments | P2 |
| Achievements | Unlock badges for milestones (first bust, 10 slips, etc.) | P2 |
| Friends List | Add friends for easy game invitations | P2 |

### 6.3 Advanced Features (v2.0+)

| Feature | Description | Priority |
|---|---|---|
| Voice Chat Mode | Built-in voice rooms for remote play | P2 |
| AI Challenge Mode | Single-player practice with AI conversation partner | P2 |
| Streamer Integration | Twitch/YouTube overlay and audience voting | P2 |
| AI Phrase Generator | Generate new phrases based on themes/difficulty | P2 |
| Phrase Voting | Community voting on user-submitted phrases | P3 |
| Tournament Mode | Multi-round competitive play with brackets | P3 |
| Spectator Mode | Watch live games without participating | P3 |

---

## 7. Phrase System Design

### 7.1 Phrase Attributes
Each phrase in the database has:
- **Text**: The exact phrase to be slipped in
- **Difficulty**: Easy (1 pt) / Medium (2 pts) / Hard (3 pts)
- **Category**: Pop Culture, Food & Drink, Animals, Workplace, Absurd, Holiday, Relationships, etc.
- **Tags**: Additional metadata for filtering

### 7.2 Difficulty Calibration
- **Easy**: Common sayings that could appear naturally ("Keep your shirt on", "Bite the bullet")
- **Medium**: Unusual but plausible ("McDonald's pizza", "Walk the plank")
- **Hard**: Absurd or very specific ("I used to think mangoes were man-made fruits", "Pocket jerky")

### 7.3 Phrase Distribution Rules
- No duplicate phrases within a single game
- Balanced difficulty distribution per player (e.g., 1 hard, 2 medium, 2 easy)
- Avoid giving thematically similar phrases to the same player

---

## 8. Scoring System

| Event | Points |
|---|---|
| Successful Slip (Easy) | +1 |
| Successful Slip (Medium) | +2 |
| Successful Slip (Hard) | +3 |
| Successful Bust | +2 |
| Failed Bust (false accusation) | -1 |
| Getting Busted | -1 (lose the phrase's points) |
| Slip All Phrases Bonus | +3 |

---

## 9. Technical Architecture

### 9.1 Platform
- **Web app** (mobile-first responsive design) — works on any device with a browser
- **PWA** (Progressive Web App) for app-like experience on mobile
- Future: Native iOS/Android apps

### 9.2 Tech Stack (Recommended)

| Layer | Technology |
|---|---|
| Frontend | Next.js (React) with TypeScript |
| Styling | Tailwind CSS |
| Real-time | WebSockets (Socket.IO or Ably) |
| Backend | Node.js with Express or Next.js API routes |
| Database | PostgreSQL (game data, phrases) + Redis (real-time state) |
| Auth | NextAuth.js (optional for MVP — can start with anonymous join) |
| Hosting | Vercel (frontend) + Railway or Fly.io (backend/DB) |
| Voice (v2) | WebRTC or LiveKit |

### 9.3 Real-Time Requirements
- Game state sync < 200ms latency
- Bust notifications must be near-instant
- Scoreboard updates in real-time
- Support 2–20 concurrent players per room

---

## 10. User Flows

### 10.1 Host Flow
1. Open app → Tap "Create Game"
2. Configure settings (# of phrases per player, timer, categories, difficulty)
3. Share room code with players
4. See lobby as players join
5. Tap "Start Game" when ready
6. View scoreboard and game controls throughout

### 10.2 Player Flow
1. Open app → Tap "Join Game"
2. Enter room code + display name
3. Wait in lobby
4. Game starts → View secret phrases on private screen
5. Play the game (in person or in chat)
6. Tap phrase to claim "Slipped It"
7. Tap "BUST" to accuse others
8. View scores and game end summary

### 10.3 Bust Resolution Flow
1. Player A taps "BUST" and selects Player B
2. Player B receives notification: "You've been busted!"
3. Player B confirms or denies
4. If confirmed: Buster gets +2, Busted loses phrase points
5. If denied: Buster gets -1

---

## 11. UI/UX Guidelines

### 11.1 Design Principles
- **Party vibes**: Bold colors, playful typography, celebratory animations
- **Mobile-first**: Designed for one-handed phone use during social events
- **Glanceable**: Key info (your phrases, score) visible at a glance
- **Low friction**: Join a game in under 10 seconds
- **Accessible**: High contrast, large tap targets, screen reader support

### 11.2 Key Screens
1. **Home**: Create Game / Join Game / How to Play
2. **Lobby**: Player list, game settings, room code display
3. **Game (Main)**: Your secret phrases (tap to claim), BUST button, mini scoreboard
4. **Scoreboard**: Full leaderboard with live updates
5. **Bust Modal**: Select player to accuse, confirm action
6. **Game Over**: Final rankings, stats, highlights, play again option

### 11.3 Color Palette (Suggested)
- Primary: Electric purple (#7C3AED)
- Secondary: Hot pink (#EC4899)
- Accent: Lime green (#84CC16) for success states
- Warning: Amber (#F59E0B) for bust alerts
- Background: Dark (#0F172A) for party atmosphere

---

## 12. Content Requirements

### 12.1 MVP Phrase Database
- **500+ curated phrases** across 8+ categories
- Phrases reviewed for inclusivity and appropriateness (17+ audience)
- Balanced difficulty distribution: 40% Easy, 35% Medium, 25% Hard

### 12.2 Categories (Initial)
1. Pop Culture & Movies
2. Food & Drink
3. Animals & Nature
4. Workplace & School
5. Absurd & Random
6. Holiday & Seasonal
7. Relationships & Dating
8. Sports & Fitness
9. Technology & Internet
10. Classic Sayings (Twisted)

---

## 13. Metrics & Analytics

### Key metrics to track:
- Daily/Monthly active users
- Games created per day
- Average game duration
- Average players per game
- Most/least slipped phrases (to balance difficulty)
- Bust accuracy rate
- User retention (D1, D7, D30)
- Phrase completion rate

---

## 14. Milestones

### Phase 1 — MVP (Party Mode)
- [ ] Project scaffolding and CI/CD setup
- [ ] Phrase database design and seed data
- [ ] Game room creation and join flow
- [ ] Phrase assignment engine
- [ ] Real-time game state with WebSockets
- [ ] Slip claim and bust mechanics
- [ ] Scoring system
- [ ] Game timer
- [ ] Scoreboard and game end summary
- [ ] Mobile-responsive UI
- [ ] Deploy to production

### Phase 2 — Enhanced
- [ ] Text chat mode for remote play
- [ ] Custom phrase support
- [ ] Phrase categories and filtering
- [ ] Difficulty levels with point scaling
- [ ] Game history
- [ ] User accounts and friends list

### Phase 3 — Advanced
- [ ] Voice chat mode
- [ ] AI challenge mode
- [ ] Streamer mode and integrations
- [ ] AI phrase generator
- [ ] Community phrase voting
- [ ] Tournament mode

---

## 15. Open Questions

1. **Verification trust model**: In party mode, how do we verify slips actually happened? Honor system vs. optional group confirmation?
2. **Phrase licensing**: All phrases will be original; no phrases from the physical game will be used to avoid IP issues.
3. **Monetization**: Free with ads? Freemium with premium phrase packs? One-time purchase?
4. **Offline support**: Should the host's device be able to run a local game without internet?
5. **Age gating**: Should we support a "clean" mode for younger audiences?

---

## 16. Non-Goals (Out of Scope for Now)

- Native mobile apps (web PWA first)
- Video chat integration
- AR/VR experiences
- Physical card printing/ordering
- Integration with other party games

---

*Document Version: 1.0*
*Last Updated: March 1, 2026*
