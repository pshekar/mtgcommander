# MTG Commander — Python + React

A fully-playable 4-player Commander game with a FastAPI backend and React (Vite) frontend.

---

## Project layout

```
mtg/
├── backend/
│   ├── main.py                  FastAPI app + lifespan (Scryfall prefetch)
│   ├── requirements.txt
│   ├── scryfall.py              Async Scryfall API client + cache
│   ├── decks/
│   │   └── lists.py             Deck metadata + 4×99-card lists
│   ├── game/
│   │   ├── state.py             Pydantic models (GameState, Player, Card, …)
│   │   ├── engine.py            Async turn/phase engine + human action handlers
│   │   ├── combat.py            Declare attackers/blockers + damage resolution
│   │   ├── effects.py           ETB triggers + spell resolution
│   │   ├── sba.py               State-based actions (SBAs)
│   │   ├── mana.py              Mana production, cost parsing, payment
│   │   ├── deck_builder.py      Card/token construction from Scryfall cache
│   │   └── ai/
│   │       └── base.py          AI attack declaration heuristics
│   └── api/
│       ├── rooms.py             In-memory room + WebSocket registry
│       ├── routes.py            REST endpoints (/api/decks, /api/rooms, …)
│       └── websocket.py         WebSocket handler + action dispatch
└── frontend/
    ├── index.html
    ├── package.json
    ├── vite.config.js
    └── src/
        ├── main.jsx
        ├── App.jsx
        ├── store/
        │   └── gameStore.js     Zustand state store
        ├── hooks/
        │   └── useGameSocket.js WebSocket connection hook
        ├── styles/
        │   └── globals.css
        └── components/
            ├── Game.jsx         Main game layout
            ├── Lobby.jsx        Seat + deck picker
            ├── PlayerZone.jsx   Per-player panel (battlefield, hand, commander)
            ├── Battlefield.jsx  Land + nonland rows, click-to-attack/block/tap
            ├── Hand.jsx         Human hand (face-up) + AI hand (face-down backs)
            ├── CommanderZone.jsx Commander card + tax display
            ├── Card.jsx         Card frame (image or fallback text)
            ├── HoverPreview.jsx 200px hover image overlay
            ├── Sidebar.jsx      Phase bar, action buttons, stack, log
            ├── PhaseBar.jsx     12-pip phase indicator
            ├── GameLog.jsx      Auto-scrolling event log
            ├── ManaPool.jsx     Coloured mana pip display
            ├── WinnerScreen.jsx End-of-game overlay
            └── modals/
                ├── DiscardModal.jsx  Cleanup discard-to-7 prompt
                ├── TutorModal.jsx    Tutor search (Rune-Scarred Demon, etc.)
                └── TargetModal.jsx  Targeted removal selection
```

---

## Running locally

### Backend

```bash
cd backend
pip install -r requirements.txt
python main.py
# → http://localhost:8000
```

### Frontend

```bash
cd frontend
npm install
npm run dev
# → http://localhost:5173
```

The Vite dev server proxies `/api` and `/ws` to `localhost:8000` automatically.

---

## Decks

| Key       | Commander              | Identity | Theme              |
|-----------|------------------------|----------|--------------------|
| atraxa    | Atraxa, Praetors' Voice | WUBG    | Proliferate        |
| urdragon  | The Ur-Dragon           | WUBRG   | Dragon Tribal      |
| prossh    | Prossh, Skyraider       | BRG     | Token Sacrifice    |
| meren     | Meren of Clan Nel Toth  | BG      | Graveyard Recursion|

---

## WebSocket protocol

All messages are JSON. Client → server:

```json
{ "action": "start_game",      "seats": [...] }
{ "action": "next_phase",      "player_id": 0 }
{ "action": "tap_land",        "player_id": 0, "card_uid": 42 }
{ "action": "play_land",       "player_id": 0, "card_uid": 42 }
{ "action": "cast_card",       "player_id": 0, "card_uid": 42 }
{ "action": "cast_commander",  "player_id": 0 }
{ "action": "toggle_attacker", "player_id": 0, "card_uid": 42, "target_player_id": 1 }
{ "action": "finish_attackers","player_id": 0 }
{ "action": "toggle_blocker",  "player_id": 0, "blocker_uid": 10, "attacker_uid": 42 }
{ "action": "finish_blockers", "player_id": 0 }
{ "action": "discard",         "player_id": 0, "card_uid": 42 }
{ "action": "resolve_prompt",  "player_id": 0, "card_uid": 42 }
{ "action": "concede",         "player_id": 0 }
```

Server → client:
```json
{ "type": "state", "state": { /* full GameState dict */ } }
```
