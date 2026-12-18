# Eversolo HTTP-API – Erkundung

Gerät: Eversolo unter 192.168.178.57, Port 9529. Stand: 18.12.2026.
Alle Abfragen nur lesend (GET).

## Grundverhalten

- Unbekannte Methoden unter `/ZidooMusicControl/v2/` antworten mit HTTP 200 und
  `{"status":405,"msg":"Method Not Allowed: [name]"}`. Damit lassen sich vorhandene
  Methoden zuverlässig von nicht vorhandenen unterscheiden.
- Vorhandene Methoden mit fehlenden Parametern liefern `status 805`
  („The parameter is error or no parameter is submitted“).
- Laut GloubiMad/Eversolo (HA-Integration) antworten Bibliotheks-Endpunkte je nach
  Firmware unter `/ZidooMusicControl/v2` oder `/MusicControl/v2`.

## Vorhandene Endpunkte (bestätigt)

| Endpunkt | Ergebnis auf diesem Gerät |
|---|---|
| `getState` | Status, aktueller Titel, Cover, Lautstärke, Geräteinfo |
| `getPlayQueue` | Wiedergabeliste |
| `getRecentlyPlayedMusicList?start&count&sort` | 5 Einträge (Apple Music, `sourceType` 31, `trackId` = Apple-Music-ID) |
| `getStreamMediaAppList?start&count&showMusicApp=true&sort=4` | 14 Streaming-Apps, installiert nur Apple Music und Apple Music Classical |
| `/ZidooControlCenter/Apps/getApps` | installierte Android-Apps |
| `getAlbums`, `getArtists`, `getComposerList`, `getSingleMusics` | vorhanden, aber leer (keine lokale Bibliothek) |
| `getFavorites` | vorhanden, leer |
| `getSongLists` | 1 Eintrag |
| `getFolders` | leer |
| `searchMusic?key&start&count` | vorhanden (Suche in der lokalen Bibliothek), leer |
| `getSongs`, `getArtistAlbums` | vorhanden, brauchen Parameter |
| `searchAlbum`, `searchArtist` | vorhanden, „request error“ ohne passende Parameter |

## Dienst-spezifische Handler

| Methode | Antwort ohne Parameter | Deutung |
|---|---|---|
| `getAppleMusic`, `searchAppleMusic`, `playAppleMusic` | `status 804` | Handler vorhanden, Operation/Parameter unbekannt |
| `getQobuz`, `searchQobuz`, `playQobuz` | `status 404 „未知Qobuz操作“` (unbekannte Qobuz-Operation) | Handler vorhanden, erwartet Operations-Parameter |
| `getNavidrome`, `searchNavidrome` | `status 803` (leere Daten) | Handler vorhanden, nicht eingerichtet |
| `playNavidrome`, `playPrestoMusic` | `status 805` | Handler vorhanden, Parameter fehlen |

Nicht vorhanden (405): u. a. `getTidal`, `getSpotify`, `getTuneIn`, `getRadioList`,
`getFavoriteList`, `getCollectList`, `getPlayList`, `search`.

## Offene Punkte

1. Operations-Parameter für den Apple-Music-Handler finden (Browse, Suche, Abspielen).
2. Abspielen eines Eintrags aus `getRecentlyPlayedMusicList` per API.
3. Internetradio: keine Radio-Favoriten-Methode gefunden; Radio-Apps (TuneIn, Radio Paradise,
   RadioDroid, Open Radio, BBC Sounds) sind nicht installiert.

## Mitschnitt der Eversolo-Control-App (iPhone, 18.12.2026)

Ablauf in der App: Apple Music öffnen, Suche „Elbow“, Interpret/Album, Titel abspielen, SWR1.

Ergebnis: Die App steuert Apple Music **nicht** über die HTTP-API. An den Eversolo gingen nur:

| Aufruf | Zweck |
|---|---|
| `/ZidooControlCenter/getModel`, `/ZidooControlCenter/connect?name&uuid&tag&type` | Verbindung |
| `/ZidooMusicControl/v2/getDeviceSupportedFeatures?key=…`, `getSupportServer`, `getDisplayMusicServerTagList` | Fähigkeiten |
| `/ZidooControlCenter/Apps/getApps?data={…}`, `Apps/getAppIcon?packageName=…` | App-Liste |
| `/ZidooMusicControl/v2/getStreamMediaAppList?start=0&count=300&showMusicApp=1&sort=4` | Streaming-Apps |
| `/ZidooControlCenter/Apps/openApp?packageName=com.apple.android.music` | Apple Music starten |
| `/ZidooControlCenter/setcastmode?mode=1&phone=1` / `mode=0&port=7007` | Bildschirm-Fernbedienung ein/aus |
| `/ZidooMusicControl/v2/getState` | Status (im Sekundentakt) |

Suche und Auswahl in Apple Music laufen also über die Bildschirm-Fernbedienung (Cast-Modus,
Port 7007, kein HTTP) direkt in der Android-App von Apple Music auf dem Gerät.

Nachtrag: `status 804` bedeutet „Url error“ = Methode unbekannt. `getAppleMusic`/`searchAppleMusic`
existieren also **nicht**. Tatsächlich vorhanden (status 805, Parameter fehlen):

- `/ZidooControlCenter/Apps/openAppByUrl` – vermutlich App per URL/Deep-Link öffnen
- `/ZidooControlCenter/RemoteControl/sendkey` – Tastendruck (Zidoo-API)

## Lösungsansatz

1. Suche über die öffentliche iTunes Search API (`itunes.apple.com/search`, ohne Schlüssel):
   Interpreten, Alben, Titel samt Apple-Music-IDs und Cover.
2. Abspielen per Deep-Link (`https://music.apple.com/de/album/…?i=…`) über `Apps/openAppByUrl`
   auf dem Eversolo, ggf. plus `sendkey` für Play.
3. Radio (z. B. SWR1): ebenfalls über Apple-Music-Radiosender-Links oder Stream-URL – zu prüfen.
