# swag.food

A web app that uses Claude to identify food from a photo and turn it into a collectible 3D card with nutrition information. The Anthropic API key lives on the backend, and each device has a card quota.

## Core idea: a food model built from its nutrients

Every card shows a 3D model of the food. Two things make each model unique:

- **Shape by food type.** The base model changes with the kind of food. Sweet foods are faceted, vegetables are long and bent, foods made of many pieces become a multi-ball cluster, and everything else becomes a lumpy blob.
- **One small model per nutrient.** Each nutrient in the analysis (protein, fat, vitamins and so on) generates its own small element, with its own color, geometry and size. These elements are scattered over the surface of the food model in patches, so the more of a nutrient the food has, the more of that colored element you see on it. The nutrient names are shown beside the card so you can match each color to its nutrient.

## Features

- Food recognition and nutrition analysis through the Claude API
- 3D food model whose shape depends on food type, covered with per-nutrient decorations (see above)
- Spoken commentary for each card
- Phone-to-desktop photo relay (scan a QR code, shoot on the phone, view the card on the display)
- Phone card view and a public card gallery
- Server-side API key and per-device card quota

## Quick start

### Local development

```bash
npm install
cp .env.example .env.local   # then add your ANTHROPIC_API_KEY
npm run dev
```

Open `http://localhost:3000`.

### Deploy to Vercel

1. Push the repository to GitHub.
2. Import it at [vercel.com](https://vercel.com).
3. Set the environment variables listed below.
4. Deploy.

See [DEPLOYMENT.md](DEPLOYMENT.md) for details.

## Environment variables

| Name | Required | Description |
|------|----------|-------------|
| `ANTHROPIC_API_KEY` | Yes | API key from https://console.anthropic.com/ |
| `CARD_LIMIT` | No | Cards each device may create (default 10) |
| `UNLIMITED_IDS` | No | Comma-separated device IDs exempt from the quota |
| `ADMIN_TOKEN` | No | Token required to delete cards from the gallery |
| `KV_REST_API_URL`, `KV_REST_API_TOKEN` | On Vercel | Upstash / Vercel KV storage (`UPSTASH_REDIS_REST_*` also works). Without it, data is kept in memory, which is fine for local use only |

## Project structure

```
swag.food/
├── index.html          Main page (desktop / display)
├── mobile.html         Phone page
├── gallery.html        Public card gallery
├── api/
│   ├── analyze.js      Food analysis (calls Claude, enforces the quota)
│   ├── session.js      Phone-to-desktop photo and card relay
│   └── cards.js        Public card gallery storage
├── lib/quota.js        Per-device quota logic
├── fonts/              Font files
├── vendor/             Third-party browser libraries (QR code)
├── library/            Folder for exported card files
├── test/               Sample image and sample analysis result
├── local-server.js     Local development server
├── vercel.json         Vercel configuration
└── package.json
```

## How it works

```
User uploads or shoots a photo
    |
Browser sends the image and its device ID to POST /api/analyze
    |
Backend checks the device's remaining quota
    |
Backend calls the Claude API and returns the analysis
    |
Frontend builds the 3D card, nutrient decorations and speech
```

## Card quota

- Each device may create `CARD_LIMIT` cards (default 10).
- A card counts only when an analysis succeeds.
- The device ID is generated in the browser and stored in `localStorage`.
- The count is kept on the server, so it holds across the phone and the display.

## API

### POST /api/analyze

Request:

```json
{
  "userId": "device_id",
  "b64": "base64-encoded image data",
  "mimeType": "image/jpeg"
}
```

Success response:

```json
{
  "success": true,
  "data": {
    "name": "Apple",
    "nutrients": { },
    "speeches": [ ],
    "foodPolygon": [ ]
  }
}
```

When the quota is used up, the endpoint returns an error with a message explaining the limit.

### /api/session

Relays a photo from the phone to the desktop, and the finished card back to the phone. Sessions expire after 10 minutes.

- `POST { id, image }`: phone uploads a photo
- `GET ?id=...`: desktop collects the photo (one-shot)
- `POST { id, result }`: desktop sends the finished card back
- `GET ?id=...&kind=result`: phone collects the card

### /api/cards

Public card gallery.

- `POST { image, foodName, calories }`: store a finished card
- `GET ?limit=&before=`: list cards, newest first
- `GET ?id=...&img=1`: fetch a card image
- `DELETE ?id=...`: delete a card (admin only, `Authorization: Bearer <ADMIN_TOKEN>`)

## Troubleshooting

**"Cannot find module" locally**: run `npm install`.

**Vercel deployment fails**: check that `ANTHROPIC_API_KEY` is set and valid, and that Vercel has access to the repository.

**Quota or session data disappears on Vercel**: serverless instances do not share memory. Configure KV storage (see environment variables).

**Quota message appears right away**: the quota is tied to the device ID in `localStorage`. Clearing site data creates a new ID, and `UNLIMITED_IDS` can exempt a test device.

When debugging, use the browser Network tab for API requests and the Console tab for errors.

## License

MIT
