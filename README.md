# Team Christmas Game

A browser game night for a team Christmas party on a video call. One gamemaster shares their screen; everyone plays along on their own phone or laptop.

**Four games, each with its own winner**
- **Jeopardy Pinoy Edition**: a board of Pinoy Christmas clues with a reindeer race for the picking order, hidden doubles and a Final question.
- **Splurt!**: a category plus a rule on every card. Be the first to write an answer that fits both.
- **Guhit Mo, Hula Ko**: teams of two. One draws a secret phrase, the other guesses against the clock.
- **Spot the Match!**: everyone races to match their own cards to one shared main card.

**Pages**
- `index.html`: the player page.
- `host/index.html`: the gamemaster page (has all the answers, so keep its link private).

Plain HTML, CSS and JavaScript with no build step. Live answers and the copy of the host screen sync through a Firebase Realtime Database.

**Try it locally**

```bash
python3 -m http.server 8765
```

Then open `http://localhost:8765/host/?local` and `http://localhost:8765/?local` in two tabs. `?local` keeps everything in your browser, so no database is needed.

**Run it live**

Create a Firebase Realtime Database, put its address in `FB_CONFIG` and your site address in `PLAYER_URL` (both pages, near the top of the script), then host the folder on any static host. Lock the database rules when the party is over.
