<p align="center">
  <img src="assets/mark.svg" alt="Aura logo" width="88">
</p>

<h1 align="center">Aura Farm Companion</h1>

<p align="center">
  A phone app that helps rice farmers plan their fields, check on sick plants and book drone sprays, even with no internet.
</p>

<p align="center">
  <a href="https://aurafarming-eight.vercel.app"><strong>Try the live demo</strong></a>
  ·
  <a href="docs/technical-notes.md">Technical notes</a>
</p>

---

## The idea in one minute

Picture a small notebook that a farmer keeps in their pocket. It lists their fields, the jobs for each day, and the people who can help.

Aura is that notebook, on a phone. It also does three things paper can't:

- **It works without signal.** Farms often have weak internet, so the app saves itself on the phone. It's like keeping a photocopy of a book so you can still read it in a tunnel.
- **It can look at a plant.** Take a photo of a leaf, and the app describes what it sees and points to guides that might help.
- **It speaks your language.** Everything works in English, Bahasa Melayu and Simplified Chinese.

Aura was built in September 2026 for Singapore Polytechnic's Overseas Sustainable Innovation Project. Feedback from an agricultural drone company shaped features like the pilot booking window and rain warnings on spray dates.

## What you can do with it

| Task | What it means in plain words |
| --- | --- |
| Map your land | Draw your fields and say what crop grows in each one. |
| Plan your work | Add dated jobs like "fertilise field 2", tick them off, and see reminders. |
| Check the weather | See the live 7-day forecast for your farm, with rain and wind warnings on spray dates. |
| Book a drone pilot | Compare pilots, pick a date, and chat about the booking. |
| Check a sick plant | Take a photo or type what you see, then read matching guides. |
| Learn | Read farming guides and real research papers, and save them for offline reading. |
| Do the maths | Work out field area, spray mix, costs and profit. |

> Pilots, the shop and payments use sample data. They show how the app would work, but nothing is really booked or paid.

## How it fits together

The app has two halves. The **phone side** does almost everything. The **server side** only steps in when the app needs AI, so the secret AI key never sits on anyone's phone.

```mermaid
flowchart LR
    Farmer(["Farmer"]) --> App["Aura app<br/>in the phone's browser"]
    App <--> Saved[("Saved on the phone<br/>fields, tasks, settings")]
    App <--> Helper["Offline helper<br/>service worker"]
    Helper <--> Copies[("Saved copies of<br/>pages, guides, photos")]
    App -- "only for AI features" --> Server["Aura server"]
    Server -- "keeps the AI key secret" --> AI["OpenAI"]
```

**Words you might not know:**

- **PWA (Progressive Web App):** a website you can install on your phone like an app.
- **Service worker:** a small helper that runs in the background and keeps copies of pages, so the app still opens with no internet.
- **Server:** a computer on the internet that the app talks to. Here, it's the only place that holds the AI key.

## How the plant photo check works

```mermaid
sequenceDiagram
    actor Farmer
    participant App as Aura app
    participant Server as Aura server
    participant AI as OpenAI

    Farmer->>App: Take or choose a photo
    App->>App: Shrink the photo to save data
    Farmer->>App: Tap "Analyze photo"
    App->>Server: Send the photo and chosen language
    Server->>AI: Ask what is visible, in a fixed answer format
    AI-->>Server: What it sees, next steps, matching guides
    Server->>Server: Check the answer is complete and in the right shape
    Server-->>App: Send back the checked answer
    App-->>Farmer: Show results in their language
```

A few things keep this careful and honest:

- **Nothing leaves the phone until you tap "Analyze photo".** Picking a photo alone sends nothing.
- **It describes, it doesn't diagnose.** The AI is told to list what it can see, like "yellow leaf edges", and never to claim a confirmed disease from one photo.
- **The answer has a fixed shape.** The server asks for a set list of fields (title, summary, what it sees, next steps, guides) and rejects answers that don't fit. In technical terms, this uses the OpenAI Responses API with structured output.
- **Not a plant? No made-up answer.** If the photo isn't a plant or is unclear, the app says so.

## Making it fast on cheap phones

The first version made phones download almost everything at once. Now the app only saves what it needs to start, and fetches photos the first time you look at them.

| What the phone downloads | Before | After |
| --- | ---: | ---: |
| Installing for offline use | 16.65 MB | **2.09 MB** (87% less) |
| Code needed to open the app | 1.58 MB | **0.90 MB** |
| Home screen photos and pilot pictures | 8.84 MB | **0.56 MB** |

These are file sizes, not timed speed tests.

## Run it on your computer

You need [Node.js](https://nodejs.org) 22 or newer.

```sh
npm install
npm run build
npm run dev
```

Then open http://127.0.0.1:4173.

The photo check and AI search need an OpenAI key. Copy `.env.example` to `.env` and add your key. Everything else works without one.

## Tests

```sh
npm test             # everything
npm run test:core    # data, forms, pages and offline behaviour
npm run test:plant   # plant photo check and search
```

The tests use Node's built-in test runner. AI answers are faked in the tests, so they never spend money or need a key.

## What's inside

```mermaid
flowchart TD
    Root["osip"] --> Src["src<br/>the app itself"]
    Root --> Locales["src/locales<br/>English, Malay and Chinese text"]
    Root --> Srv["server<br/>AI features that need the secret key"]
    Root --> SW["sw.js<br/>the offline helper"]
    Root --> Content["content/articles<br/>farming guides"]
    Root --> Data["data<br/>sample and empty starting data"]
    Root --> Tests["tests<br/>automatic checks"]
```

**Built with:** plain JavaScript, Tailwind CSS, GSAP for animation, Leaflet for maps, Open-Meteo for weather, a small Node.js server, and Vercel for hosting.

## Honest limits

- Pilots, courses, the shop and payments use sample data. Bookings and chats stay on the phone.
- Your records live in this browser on this phone. There are no accounts or cloud sync yet.
- It hasn't been tested on physical iPhones and Android phones yet.
- The farming guides and translations still need review by local experts before real use.

## More detail

The [technical notes](docs/technical-notes.md) cover setup options, every feature in depth, app routes, safety limits on the AI endpoints, and credits for all photos and icons.
