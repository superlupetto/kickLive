# Node RTMP + HLS + Sito (Express + Socket.io)

Questo progetto fa:
- **RTMP ingest** con NodeMediaServer (OBS -> server)
- **Conversione HLS** con FFmpeg (per vedere dal browser)
- **Sito** (pagina player) + **API** + **WebSocket** (stream started/ended + viewer count)

## Requisiti
- Node.js 18+ (o 16+ ok)
- FFmpeg installato e nel PATH (`ffmpeg -version`)
  - Ubuntu: `sudo apt update && sudo apt install -y ffmpeg`

## Installazione
```bash
npm install
cp .env.example .env
npm start
```

## OBS
- Server: `rtmp://HOST:1935/live`
- Stream Key: `test123` (o quello che vuoi)

URL completo:
`rtmp://HOST:1935/live/test123`

## Playback (browser)
Apri:
- `http://HOST:3000/` (pagina player)
Oppure direttamente:
- `http://HOST:3000/live/test123/index.m3u8`

## Note
- HLS ha latenza (qualche secondo) ed è normale.
- Se non vedi nulla, controlla che:
  - porta 1935 aperta (firewall)
  - ffmpeg installato
  - la cartella `media/` sia scrivibile
