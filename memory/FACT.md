# xVKDownloader — FACT SHEET (Stand: 2026-12-21; v1.0.21 veröffentlicht und vom Nutzer live bestätigt)

Dauerhaftes Projektwissen zum xVKDownloader-Userscript (VK Audio → echtes MP3, Tampermonkey).
Bei jeder Änderung die Stand-Zeile oben + JOURNAL.jsonl aktualisieren. Kurz-Regeln (bindend):
`AGENTS.md` im Repo-Root.

## Kerndaten
- **Projekt-Root:** `F:\001_Coding_Projekte\xVKDownloader\`
- **Architektur:** Quellen in `src/` (IIFE-Module, Namensraum `globalThis.__VKD`); Build
  `scripts/build.mjs` ist **kein Bundler** (Konkatenation in fester Reihenfolge
  `vk-decoder → m3u8 → ts-demux → assemble → aes → gm-net → settings → main` + Header) →
  `dist/xvkdownloader.user.js`.
- **Versionsnummer:** wird **ausschließlich** im Header von `scripts/build.mjs` gepflegt.
- **Versionsarchive:** `Ausgabe\xvkdownloader-<version>.user.js` — gitignored, NIE committen
  (Regel des Nutzers: nach jedem Build dorthin kopieren!).
- **Tests:** `node test/run-tests.mjs` (24 Unit-Tests) — nach jedem Build laufen lassen.
- **Git-Repo:** `immerzu/xVKDownloader` (Branch `main`); Greasy Fork: Skript **590156**
  (`590156-xvkdownloader`), Account `immerzu`.
- **GF-Sync (Webhook, verifiziert funktionierend):** Push auf `main` → GF zieht
  `raw.githubusercontent.com/immerzu/xVKDownloader/main/dist/xvkdownloader.user.js`
  automatisch (i. d. R. < 1 Min, KEIN manueller Upload nötig).
- **Install-Link:** `https://update.greasyfork.org/scripts/590156/xVKDownloader.user.js`
- **description.md:** GF „Zusätzliche Informationen", Format DE → RU → EN (unverändert gepflegt).

## Versionshistorie (relevant fürs Verständnis)
- **v1.0.8/1.0.9** – Userscript + Tooling/Tests; Rebranding VK Downloader → xVKDownloader.
- **v1.0.10** – Fix: AES-Key-Cache verwirft abgelehnte Promises (Retry lädt Key neu).
- **v1.0.11/1.0.12** – Metablock-Beschreibungs-Experimente (GF-i18n → zurück zu einzeilig).
- **v1.0.13** – Download-Pfeil grün (Standard `#2e7d32`, Hover `#1b5e20`); Fehler bleibt rot.
- **v1.0.14** – Download-Pfeil **leuchtendes Signalgrün `#00c853`** (Wunsch des Nutzers:
  „richtig leuchtend", gut sichtbar auf hellem UND dunklem VK-Theme; Hover: nur grüner Ring
  `rgba(0,200,83,.18)`, Icon-Farbe bleibt; `.vkd-err` bleibt rot).
  - Farbe technisch: Icon = SVG mit `stroke="currentColor"` → Farbe über CSS `.vkd-btn{color:…}`
    in `src/main.js` (`STYLES`-Konstante). Zentral an einer Stelle änderbar.
- **v1.0.15** – Kurzbeschreibung LOKALISIERT (siehe Erkenntnis 2) — Auffindbarkeit in allen
  Sprach-Suchen.
- **v1.0.16** (2026-10-21) – **VK-Formatwechsel**: `apiAudio.url` im React-Fiber liefert eine
  **direkte MP3-Datei** (`…/v1/acmp/<id>.mp3?siren=1`, `audio/mpeg`, ~7,2 MB, 320 kbps/44,1 kHz),
  keine HLS-Playlist mehr. v1.0.15 lud sie als Playlist-Text → jede Folge-URL kaputt
  (`HTTP 400 …/acmp/ID3%04…`, Tooltip rot). Fix: `fetchAndAssemble` lädt die erste Antwort als
  **Bytes**; nur bei Kopf `#EXTM3U` läuft die Segment-Pipeline, sonst `assemble.concatSegments([raw])`
  (Codec-/Extension-Erkennung) und direkt speichern. Zweiter Fix: **Einzel-Audio-Seiten**
  (`/audio<owner>_<id>_<access>`, `data-testid="MusicAudio_TrackBlock"`) bekamen nie einen Button —
  Row-Regex + `findMount` (`MusicAudio_ActionsGroup`) + Track-Extraktion (IDs aus `location.pathname`,
  Titel aus `AudioAudioPage_Title`, Interpret aus `MusicAudio_Author`) erweitert.
- **v1.0.17** (2026-10-21) – **Button-Position** (Wunsch des Nutzers nach Screenshot): lag mitten in
  der Hover-Iconreihe (vor `MusicAudio_OpenSnippet`). Neu: `findMount` hängt ihn in die
  **Grid-Zellenzeile** (`vkit-6jgEbc`, enthält `MusicTrackRow_Info` und die Dauer) und das CSS setzt
  `justify-self:end` → er steht **rechts in der Zeile, direkt links neben der Dauer**, immer
  sichtbar; beim Hover erscheinen die Icons rechts davon (kein Auseinanderreißen, kein Springen).
  Belegt im Testprofil: ohne Hover Button 790–818 px, Dauer 830–857 px; mit Hover Button 641–669 px,
  Actions 669–861 px. Gäste-Fall: Grid hat feste Spalten (`52px 101px 199px 43px`) — ohne
  `justify-self:end` landet der Button in der breiten Titel-Spalte (verworfen).
- **v1.0.21** (2026-12-21) – **Live-DOM-Befund (Yandex des Nutzers, eingeloggt):** Die Seite
  `/audios292900105?q=deutsche%2520vita` hat **0 Elemente mit `data-testid`** (auch keine
  `music-cell`); das Userscript lief nachweislich (`style` mit `.vkd-btn` im DOM), injizierte
  aber 0 Buttons. Die 21 Trackzeilen sind `AudioRow`-Elemente (DIV `vkit-Z8uV8k`), erkennbar
  über `data-audio-id="<owner>_<audio>"` (z. B. `474499166_456963147`) und
  `data-testentitytag="audio"`. React-Fiber: `track.data.apiAudio` = `{id, owner_id, title,
  artist, duration, access_key, url: https://psv4.vkuseraudio.ru/s/v1/amp2/…}`.
  Fix: `isAudioRow`/`isRow`; Scan über `[data-testid], [data-audio-id]` inkl. Root;
  `walkFiber` gibt `p.track.data.apiAudio` zurück (vorher wurde das ViewModel zurückgegeben →
  `extractInfo` scheiterte); `ids` vorrangig aus `data-audio-id`; Button am Ende der AudioRow
  (`findMount`-Fallback row). Synthetischer Test 1.0.21: 2 AudioRows + alte MusicTrackRow +
  music-cell → je 1 Button; Klick auf AudioRow lädt direkte Stream-URL `apiAudio.url`;
  24/24 Unit-Tests grün. Build 60,7 KB / `Ausgabe/xvkdownloader-1.0.21.user.js`.
  **Veröffentlicht 21.12.2026:** Commit `accb582`, Push auf `main`; GF/RAW liefern **1.0.21**
  (GF `code_updated_at` 2026-12-21T17:21:16Z, Webhook-Sync verifiziert; RAW enthält `isAudioRow`).
  **Live-Test 21.12.2026 vom Nutzer bestätigt („Funktioniert.“):** Button auf
  `/audios292900105…` sichtbar, Download funktioniert.
- **v1.0.20** (2026-12-21) – **DOM-Fix nach VK-Umstellung (durch 1.0.21 abgelöst):** Die neue Musik-Oberfläche
  (`/audios<ownerId>…`, Musik-Katalog) rendert Trackzeilen als `data-testid="music-cell"`
  (`MusicCell`, Container `music-catalog-track-<id>`); die alte Regex erkannte sie nicht →
  kein Button. Neu: Regex akzeptiert `music-cell` und `MusicTrackRow_isActive`; das neue
  Track-Modell (`ownerId`/`audioId`/`accessKey`, `durationSec`) wird aus dem React-Fiber
  gelesen (`walkFiber`/`extractInfo`), DOM-Fallback über `music-catalog-track-<id>`.
  `resolveUrl` bleibt bei `al_audio.php?act=reload_audios` (IDs `owner_id_audio_id[_access]`).
  Gebaut: 61.919 B, `Ausgabe/xvkdownloader-1.0.20.user.js`, 24/24 Unit-Tests grün.
  Synthetischer DOM-/Fiber-Test (Chrome headless, echtes dist-Skript): Button in
  `music-cell` (Fiber und DOM-Fallback), `MusicTrackRow`, `MusicTrackRow_isActive`;
  Klick-Body `al=1&audio_ids=292900105_456239123_` belegt. **Live-Test auf vk.ru offen**
  (VK-Bot-Challenge im Testbrowser; kein eingeloggter DOM-Zugriff).
  **Veröffentlicht 21.12.2026:** Commit `c0c9968`, Push auf `main`; GF/RAW liefern **1.0.20**
  (GF `code_updated_at` 2026-12-21T17:02:39Z, Webhook-Sync verifiziert; RAW enthält `music-cell`).
  `actions/permissions` meldet `enabled: true`, aber `actions/workflows` = 0 → kein Actions-Lauf.
- **v1.0.19** (2026-11-08) – **Dateinamen-Fix (Erkenntnis 6):** Blob-Downloads laufen nicht mehr
  über `GM_download`, sondern immer über `anchorFallback` (`a.download`) → Datei heißt wieder
  `Interpret - Titel.mp3` statt `<uuid>.mp3`. `@grant GM_download` + `NS.gm.download` entfernt
  (Blob-URL ist same-origin). Build 60.149 B, 24/24 Tests grün, `Ausgabe/xvkdownloader-1.0.19.user.js`.
  **Nicht einzeln veröffentlicht (geprüft 2026-12-21):** Commit `ae6e516` blieb zunächst lokal,
  `origin/main` und GF/RAW standen auf **1.0.18**; mit v1.0.20 am 21.12.2026 gepusht (GF/RAW
  springen damit von 1.0.18 auf 1.0.20).
- **v1.0.18** (2026-10-21) – **Korrektur von 1.0.17**: Beim Nutzer lag der Button beim Hover **auf dem
  „Snippet öffnen"-Icon** — VK legt die Grid-Zellen der Zeile dynamisch an, `justify-self:end` traf die
  falsche Spalte. Neu: `findMount` = **Actions-Zelle, ans Ende** (`vkd-btn` nach dem Icon-Wrapper,
  also hinter •••) wenn vorhanden, sonst **Dauer-Zelle** (unter der Zeitangabe). Damit ist die
  Position unabhängig von der Grid-Berechnung. Dazu `pointerenter`/`pointerleave`-Hook mit Rescans
  bei 60/250/600 ms — ohne ihn blieb der Button beim Hover bis zu 1,5 s unsichtbar (Dauer-Wrapper
  wird ausgeblendet). Belegt: ohne Hover Button 647–675 / Dauer 645–675, mit Hover Button 651–679 =
  rechtes Ende `audiorow-actions`; Klick lädt weiter (7 038 475 B MP3). Achtung: eine
  **Neuinstallation** in Tampermonkey setzt die gemerkten `@connect`-Erlaubnisse zurück → einmalige
  „fremde Ressource"-Abfrage für `cs1-*.vkuseraudio.ru` (normales Update behält sie).
  **Veröffentlicht am 2026-10-21:** GF `590156` zeigt `version 1.0.18`, `code_updated_at`
  2026-10-21T11:01:39Z, Locale `de` (Webhook-Sync nach dem Push auf `main`).

## WICHTIGE Erkenntnisse (Session 2026-09-06)

1. **Release-Workflow (Regel des Nutzers, „Merken!"):** Jede Änderung am Userscript → neue
   Version (Patch-Bump, z. B. 1.0.14 → 1.0.15) in `scripts/build.mjs` → `node scripts/build.mjs`
   → Kopie nach `Ausgabe\xvkdownloader-<version>.user.js` → `node test/run-tests.mjs` → README
   (Historie + Versionsstand) → Commit + Push. Nie dieselbe Version zweimal.

2. **GF-Sprachfilter / lokalisierte Beschreibung (Kern-Erkenntnis, Quellcode-belegt):**
   - Greasy Fork filtert die **Suche** standardmäßig nach Sprache („Es werden nur Ergebnisse in
     Deutsch/… angezeigt", `filter_locale`). Jedes Skript hat genau EINE feste Skript-Locale
     (`script.locale`, beim Erst-Upload per detectlanguage.com gesetzt, danach **fix**).
   - Eine kombinierte „DE / EN / RU"-Zeile in EINEM `@description` erzeugt **keine**
     en-/ru-Lokalisierung → Skript nur in EINER Sprach-Suche auffindbar (xVKDownloader war nur
     auf `/de/` sichtbar, nicht auf `/en/` oder `/ru/`).
   - **Lösung (ab v1.0.15):** `@description` = **deutsche** Kurzbeschreibung (Default; entspricht
     GF-Skript-Locale `de` von xVKDownloader) + `@description:en` + `@description:ru` (je eine
     Zeile) → GF speichert drei Lokalisierungen → Skript erscheint in der Suche unter
     DE/EN/RU (live verifiziert 2026-09-06).
   - Regeln: KEIN `@description:de` (wird bei Skript-Locale `de` von GF ignoriert), KEINE
     Mischtext-Zeilen, KEINE `@name:xx`-Zeilen ohne passendes `@description:xx`
     (GF-Validierung „can't be blank"), jede Zeile ≤ 500 Zeichen. Anzeige: Nutzer sehen die
     Beschreibung in ihrer Sprache (kein Mischtext mehr).
   - Belege: greasyfork-org/greasyfork `script.rb:175-186` (`set_locale` nur bei `locale.nil?`),
     `script.rb:800-844` (`update_localized_attribute`, Suffix-Skip bei == Skript-Locale),
     `script_indexing.rb:131` (Suchfeld `locale`), `script_listings.rb:312-336` (`filter_locale`).
   - **Gilt für ALLE immerzu-GF-Skripte:** xVK/xLoader Locale `de` (DE-Default), xYT Locale `en`
     (EN-Default); zentrale Referenz = globaler Skill `userscript-beschreibungen-immerzu`.

3. **Verifikation nach Push (Standard):** GF-Versionsseite
   (`https://greasyfork.org/de/scripts/590156-xvkdownloader/versions`) + **Suchbarkeit** über
   `https://greasyfork.org/<de|en|ru>/scripts?q=xvkdownloader` (Skript muss jeweils erscheinen,
   Beschreibung in der Suchsprache) + Anzeige auf der Skriptseite.

4. **Globale Skills (2026-09-06 angelegt/aktualisiert):** Neuer Skill
   `userscript-beschreibungen-immerzu` (Konvention + Wortlaute aller drei Skripte);
   `greasy-fork-publish` und `github-immerzu` auf die lokalisierte Konvention korrigiert.

5. **VK liefert MP3 statt HLS (live belegt 2026-10-21, anonym bei vk.ru):**
   - Fiber-URL im Track (`apiAudio.url`, bei anonymen Aufrufen auch `audio.getById` über
     `web.api.vk.ru`): `https://cs1-77v4.vkuseraudio.ru/s/v1/acmp/<hash>.mp3?siren=1` →
     `206 audio/mpeg`, `Content-Range: bytes 0-2047/7127084`, ID3-Kopf, `analyzeMp3`:
     320 kbps/44,1 kHz, 180 s, `frameCoverage 1` → **kein 30-s-Preview**.
   - `al_audio.php?act=reload_audios` **existiert weiter** und liefert für `audio_ids=<owner>_<id>_`
     ein Feld-Array (32 Felder, URL bei Index 2), obfuskiert als
     `https://vk.ru/mp3/audio_api_unavailable.mp3?extra=…#…`; der eigene Decoder löst sie zu einer
     **m3u8** (`…/s/v1/acs/<hash>/index.m3u8?siren=1`) auf, Playlist unverändert AES-128 +
     `seg-XX-a2.ts` (anonym nur ~31 s Inhalte). Der HLS-Weg bleibt also gültig — beide Wege müssen
     im Skript funktionieren.
   - Fehlerbild vor dem Fix: Tooltip `HTTP 400 für https://cs1-…/acmp/ID3%04…` (Binärdaten wurden
     als Playlist-Text geparst und als Basis-URL verwendet).

6. **Tampermonkey 5.5.1 benennt Blob-Downloads falsch (belegt 2026-10-21):**
   `GM_download({url: <blob:>, name: 'GM Testname 42.mp3'})` → Datei heißt
   `<uuid>.mp3` (UUID der Object-URL), der `name` wird ignoriert. Gleicher Blob per
   `a.download = 'xVKD Testname 1.mp3'` → korrekter Name. Betrifft `saveResult` in `src/main.js`
   (v1.0.16 noch unverändert, d. h. UUID-Dateinamen sind derzeit zu erwarten) — Workaround wäre
   `anchorFallback` zuerst. **Behoben in v1.0.19 (2026-11-08):** `saveResult` nutzt nur noch
   `anchorFallback` (`a.download`); `GM_download` und `@grant GM_download` sind entfernt.

## Aktuelle GF-Kurzbeschreibung (Wortlaut v1.0.15)
- DE (Default): `Download-Button pro Track auf VK Audio-Seiten (vk.com/vk.ru); lädt den HLS-Stream und speichert MP3 lokal. Tampermonkey-kompatibel.`
- EN: `Download button for each track on VK Audio pages (vk.com/vk.ru); loads the HLS stream and saves MP3 locally. Tampermonkey-compatible.`
- RU: `Кнопка загрузки для каждого трека на страницах VK Audio (vk.com/vk.ru); загружает HLS-поток и сохраняет MP3 локально. Совместимо с Tampermonkey.`

## Technischer Hintergrund (Netzwerkanalyse, August 2026 — Details im README)
VK-Audio-Fluss: `al_audio.php?act=reload_audios` (Session) bzw. React-Fiber `apiAudio` →
obfuskierte URL (`audio_api_unavailable`) → v/r/s/i/x-Decoder → m3u8 auf `*.vkuseraudio.net`
→ Segmente `seg-XX-a2.ts?siren=1`, AES-128 (16-Byte-Rohkey, IV = Media-Sequence Big-Endian,
WebCrypto AES-CBC) → MPEG-TS-Demux (stream_type 0x03, MP3) → echtes MP3.
Segment-Parallelität fest 3 (`settings.js`, nicht im Dialog änderbar).

## Bekannte Grenzen
- VK kann Schutz jederzeit ändern (Stand Aug 2026 verifiziert); AAC-Streams → `.m4a/.aac`
  (echtes MP3 nur mit experimenteller ffmpeg.wasm-Transkodierung); nur Inhalte mit
  Download-Berechtigung (rechtlicher Hinweis).

## Befund 2026-12-21: Button auf vk.ru nicht mehr sichtbar (nur Analyse, offen)
- **Ursache (Code-Beleg):** `rowTestIdRe()` in `src/main.js:98` erkennt die aktuellen Musikzeilen
  nicht mehr. Ohne erkannte Row läuft `injectButton()` nie → kein Button; kein Fehler in der
  Download-Pipeline nötig.
- **Beleg aus der Live-Auslieferung (anonymer Abruf `vk.ru/audio…`, 21.12.2026):** Im
  Chunk-Mapping des ausgelieferten Web-Clients stehen 1278 `web/`-Chunks; in keiner Datei gibt
  es ein `data-testid`, das die Regex trifft. Kein `MusicTrackRow`, `MusicTrackCell`,
  `MusicTrackItem`, `MusicAudio_TrackBlock`, `MusicAudio_ActionsGroup` als `data-testid`.
- **Aktuelle Testids:** neuer Musik-Katalog (`/music/...`, Chunk `web/chunks/5570b430.async.e6e7814e.js`,
  Komponente `MusicCatalog`, 24 `MusicCatalog`-Treffer) nutzt `music-cell` (+ `music-cell-title/-artists/-duration/-thumb`,
  Container `music-catalog-track-<id>`); `MusicCell` in 11 web-Chunks (Katalog, neue Such-/Audio-Listen).
  Playlists: `MusicPlaylistTracks_MusicTrackRow` (`web/chunks/audio_modals_MusicTrackList.03225675.js`),
  `MusicAlbumPlaylistTrackRow`. Der aktive Track der verbliebenen `MusicTrackCell` heißt
  `MusicTrackRow_isActive` (matcht ebenfalls nicht).
- **Regex-Gegenprobe:** `music-cell` false · `MusicPlaylistTracks_MusicTrackRow` false ·
  `MusicAlbumPlaylistTrackRow` false · `MusicTrackRow_isActive` false · nur altes `MusicTrackRow` true.
- **Version nicht ursächlich:** GF 1.0.18 und lokale dist 1.0.19 (Commit `ae6e516`) haben dieselbe Regex.
- **Grenze der Prüfung:** Kein Live-DOM der eingeloggten Seite erhalten: Testbrowser mit Tampermonkey
  und frisches Edge-Profil landen auf `vk.ru/challenge.html` (Bot-Schutz). Belege = ausgelieferter
  Produktionscode. Vor einem Fix live prüfen, wie die neue `MusicCell`/Katalog-Komponente ihre
  Track-Daten (IDs/apiAudio/URL) über Props/Fiber liefert – das Datenmodell ist nicht das der alten Row.
- **Konkrete URL des Nutzers:** `/audios292900105?q=deutsche%2520vita` → Route `audiosOwner`
  (`audio_catalog_page`) → `AudioCatalogPage` aus `core_spa/chunks/audio_pages.6edd9151.js`
  (Loader `vk-web/audio_pages`) → neue Katalog-Blöcke, Trackzeilen `music-catalog-track-<id>`
  mit `music-cell` (`web/chunks/5570b430.async.e6e7814e.js`; `MusicCatalog`/`MusicCatalogTrack`).
  Screenshot im Yandex-Browser des Nutzers bestätigt die neue Oberfläche (Tabs „Meine Musik“,
  „Übersicht“, „Radio“; runde Cover, Player „Deutsche Vita — WAND“) ohne Download-Button;
  Tampermonkey 5.5.1 zeigte xVKDownloader **1.0.19 aktiv**.
- **Neues Track-Modell (Code-Beleg):** Mapper `yC` im MusicCatalog-Chunk liefert
  `{ id (getIdentityAccessRawId), ownerId, audioId, accessKey?, title, artist, durationSec,
  coverUrl?, explicit, isFavorite?, favoriteAllowed? }` — also klassische Owner-/Audio-IDs,
  daher weiter `al_audio.php?act=reload_audios` nutzbar (live noch nicht bestätigt).
- **Status 1.0.20:** Fix umgesetzt, aber **live nicht wirksam** – die Seite hat keine
  `data-testid`-Werte (s. v1.0.21); der MusicCell-/MusicCatalog-Pfad bleibt als Ergänzung.
- **Status 1.0.21:** Fix auf das echte Live-DOM umgestellt (`[data-audio-id]`, `apiAudio`).
  Synthetischer DOM-/Fiber-Test grün; **Live-Test im Yandex des Nutzers am 21.12.2026 bestätigt**
  („Funktioniert.“ – Button sichtbar am Ende der AudioRow, Download läuft).

## Projektpflege 2026-10-30 (Bereinigung)
- Leeres Testverzeichnis `out/` entfernt (war gitignored; `.gitignore`-Eintrag bleibt als Schutz).
- README: Tampermonkey-Angabe 5.5.0 → **5.5.1** (6 Stellen: 3× Text, 3× Download-Link; Extension im
  Testprofil ist 5.5.1, Link liefert HTTP 200), Verifikationsstand „August 2026" → **Oktober 2026**
  (MP3-Umstellung), Strukturliste um `memory/` und `AGENTS.md` ergänzt.
- `description.md` und `@description`/GitHub-Repo-Beschreibung **bewusst unverändert**: „lädt den
  HLS-Stream" bleibt zutreffend (der `reload_audios`-Pfad liefert weiter HLS); eine Änderung der
  Metablock-Beschreibung wäre eine Produktänderung mit Versionspflicht.
- Prüfungen: `node scripts/build.mjs` reproduziert `dist/xvkdownloader.user.js` byte-identisch
  (SHA256 vor/nach gleich), `node test/run-tests.mjs` → 24/24 grün.
- UUID-Dateinamen bei Blob-Downloads (Tampermonkey 5.5.1): **behoben in v1.0.19** (siehe Erkenntnis 6).
