# Sheem Kuwo

A [Sheem](https://sheem.co) addon that finds songs on Kuwo Music and returns playable audio stream links.

## How it works

Sheem sends the addon a song (Deezer id, title, artist, album, duration). The addon fills in missing details from the Deezer API when a `deezer` id is given, searches the catalog, picks the same recording, and returns playable links, best quality first.

## Files

- `worker.js` — the whole addon, one self-contained module.
- `sheem.json` — the store manifest.

## Deploy

```sh
npm install
npx wrangler deploy
```
