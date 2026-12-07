# Travel feedback survey

A 20-step customer feedback form for a travel company. One static file (`index.html`), no build step.

Input types: text, email, tel, autocomplete, date, month, time, number, radio, checkbox, select, star rating, emoji cards, rating grid, slider, toggle switch, ranking, 0–10 score, textarea, file, URL, colour and signature pad.

## Setup

Edit the two constants at the top of the `<script>` in `index.html`:

- `COMPANY`: the name shown in the header.
- `ENDPOINT`: a URL that accepts a JSON `POST`. While it is empty, **no responses are collected**; the final screen only offers a JSON download.

Payload: `{ company, submitted_at, answers }`.
