# Streamflix Evolution

Monorepo per l'evoluzione di Streamflix:
- tools/extract-providers: estrazione non distruttiva dal catalogo Android -> providers.desktop.json + report drift
- packages/core: manifest adattivo, alias categorie, ricerca condizionale (provider / lang / all), cache TTL, retry
- packages/subtitles: catena sottotitoli con fallback esterno, hardsub vs softsub, offset
- apps/desktop-electron: IPC, log in userData, Download Manager (cartella scelta, .part, MP4 + sidecar), player nativo
- apps/mobile-notes: riferimenti Android/iOS (SAF, bookmarks, Media3/AVPlayer)
