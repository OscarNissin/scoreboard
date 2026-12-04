# Koripallon tulostaulu

Selaimessa toimiva koripallon tulostaulu ja pöytäkirja. Ohjaus yhdellä ikkunalla, tulostaulu erillisessä näyttöikkunassa (esim. televisio tai projektori). Toimii myös ilman verkkoyhteyttä.

- Suomenkielinen versio: `index.html`
- Englanninkielinen versio: `en.html`
- Nykyinen versio: **1.22.1** (katso [CHANGELOG.md](CHANGELOG.md))

## Tiedostot

| Tiedosto | Tarkoitus |
|---|---|
| `index.html` | Sovellus suomeksi (kaikki koodi yhdessä tiedostossa) |
| `en.html` | Sovellus englanniksi |
| `sw.js` | Offline-tuki (service worker) |
| `manifest.webmanifest`, `manifest-en.webmanifest` | Asennettavuus omaksi sovellukseksi |
| `icon-192.png`, `icon-512.png` | Sovelluksen kuvakkeet |
| `logos/` | Logokirjasto (valinnainen) |
| `CHANGELOG.md` | Versiohistoria |
| `README.md` | Tämä dokumentti |

## Käyttöönotto GitHub Pagesissa

1. Lataa kaikki yllä luetellut tiedostot repositorion juureen.
2. Valitse **Settings → Pages → Deploy from a branch**, haara `main` ja kansio `/ (root)`.
3. Sovellus löytyy osoitteesta `https://käyttäjänimi.github.io/repositorio/` ja englanniksi `.../en.html`.
4. Avaa sivu kerran netin ollessa päällä niillä laitteilla, joilla sitä käytetään. Sen jälkeen se toimii myös ilman verkkoa.

## Käyttö ilman pelikelloa (tilastointi)

Tulostaulua voi käyttää pelkkään pelin tilastointiin ilman Turnauskori-yhteyttä ja ilman omaa pelikelloa, kun hallissa on oma kello. Valitse asetuksista (tai ottelun valmistelun säännöistä) **Pelikello → Hallin kello** ja halutessasi **Pisteentekijät** ja **Tilastot** päälle. Silloin:

- tulostaulu ja näyttöikkuna eivät näytä peli- eikä heittokelloa, eikä Käynnistä kello -painiketta ole; välilyönti pysäyttää ja jatkaa vain tauko- ja aikalisäkelloa
- pisteet, pisteentekijät, joukkue- ja pelaajavirheet, erikoisvirheet ja aikalisät kirjataan tavalliseen tapaan
- jakso vaihdetaan, jatkoaikaan siirrytään ja peli päätetään Seuraava jakso -painikkeella; tauko- ja aikalisäkellot toimivat kuten ennen
- viimeisessä jaksossa ja jatkoajalla viimeisten 2 minuutin aikalisäsääntö kytketään painikkeella *Viimeiset 2 min*
- pöytäkirjaan, tilastoihin ja lokiin tulee jakso ja tilanne mutta ei peliaikaa

## Versionhallinta

### Versionumerot

Versiot numeroidaan muodossa `PÄÄ.SIVU.KORJAUS` (semanttinen versiointi):

- **PÄÄ** (esim. 1.0.0 → 2.0.0): iso muutos, joka muuttaa käyttötapaa tai tallennettujen tietojen muotoa.
- **SIVU** (esim. 1.11.0 → 1.12.0): uusi toiminto.
- **KORJAUS** (esim. 1.12.0 → 1.12.1): virheen korjaus tai pieni ulkoasumuutos.

Versionumero näkyy sovelluksessa asetussivun alalaidassa. Sieltä aukeaa myös versiohistoria ja **Tarkista päivitykset** -toiminto, joka kertoo, onko GitHubissa uudempi versio kuin selaimessa käytössä oleva.

### Uuden version julkaisu

Tee nämä aina, kun julkaiset muutoksen:

1. **Päivitä versionumero** molempiin tiedostoihin (`index.html` ja `en.html`). Rivi on muotoa:
   ```js
   const APP_VERSION='1.12.0';
   ```
2. **Lisää uusi rivi sovelluksen versiohistoriaan** samassa kohdassa olevaan `CHANGELOG`-listaan (uusin ylimmäksi), molempiin tiedostoihin omalla kielellään:
   ```js
   {v:'1.13.0',d:'2026-11-20',i:['Kuvaus muutoksesta','Toinen muutos']},
   ```
3. **Päivitä `CHANGELOG.md`** samalla tiedolla.
4. **Päivitä välimuistin nimi** tiedostossa `sw.js`, jotta laitteet hakevat uudet tiedostot offline-käyttöön:
   ```js
   const CACHE='tulostaulu-1.13.0';
   ```
5. **Lataa muuttuneet tiedostot GitHubiin** (Add file → Upload files) ja kirjoita commit-viestiksi esim. `Versio 1.13.0: kuvaus`.
6. **Tarkista**: avaa sivu, lataa se uudelleen ja katso asetusten alalaidasta, että versionumero on vaihtunut.

Vapaaehtoisesti voit merkitä version GitHubissa: **Releases → Draft a new release**, tagiksi `v1.13.0` ja kuvaukseksi CHANGELOGin rivit. Silloin jokaisen version tiedostot löytyvät helposti myöhemmin.

### Paluu vanhaan versioon

Jos uusi versio ei toimi:

1. Avaa repositoriossa tiedosto (esim. `index.html`) ja valitse **History**.
2. Valitse toimiva aiempi versio ja lataa sen tiedosto (**…→ Download** tai **Raw**).
3. Lataa se takaisin repositorioon ja päivitä `sw.js`:n välimuistin nimi, jotta laitteet hakevat palautetun version.

Jos käytössä on Releases-merkinnät, aiemman version kaikki tiedostot saa ladattua suoraan julkaisusta.

### Tallennettu data päivityksissä

Pelin tila, asetukset, pohjat ja loki tallentuvat selaimen paikalliseen muistiin. Ne säilyvät päivitysten yli. Suomen- ja englanninkielisellä versiolla on omat tallennuksensa:

| Tieto | Suomi | Englanti |
|---|---|---|
| Peli ja asetukset | `bb-scoreboard-v1` | `bb-scoreboard-en-v1` |
| Loki | `bb-scoreboard-log-v1` | `bb-scoreboard-en-log-v1` |
| Pohjat | `bb-scoreboard-templates-v1` | `bb-scoreboard-en-templates-v1` |

Jos tallennusmuoto joskus muuttuu niin, ettei vanha data enää kelpaa, nosta pääversiota ja vaihda avaimen loppu (esim. `-v2`).

## Logokirjasto

Lisää repositorioon kansio `logos` ja sinne logot (PNG, JPG, WebP tai SVG). Nimeä tiedostot joukkueen mukaan, esim. `espoon-basket.png`, niin sovellus ehdottaa logoa automaattisesti, kun joukkueen nimi täsmää. Kirjasto toimii vain GitHub-sivulla.

## Sääntöpohja

Erikoisvirheet noudattavat FIBA:n vuoden 2026 sääntömuutoksia, jotka ovat voimassa Koripalloliiton sarjoissa 1.9.2026 alkaen. Lyhenteet (T1, T2, PV, RV, D, C, B) ovat sovelluksen omia, eivät virallisia pöytäkirjamerkintöjä. Tarkista sarjakohtaiset poikkeukset sarjamääräyksistä.

## Turnauskori-yhteys

[Turnauskori](https://github.com/OscarNissin/basketball-tournament-app) (turnausten hallinta) avaa ottelun tulostaulussa linkillä:

```
https://oscarnissin.github.io/scoreboard/#tk=<base64url(JSON)>
```

JSON (versio 1):

```json
{
  "v": 1,
  "game": { "id": "…", "label": "Kevätturnaus · Tytöt U13 · Lohko A", "court": "Kenttä A", "start": "2027-04-10T09:00:00Z" },
  "home": { "name": "Kouvot", "color": "#F5C518", "players": [{ "no": "4", "name": "Aino Virtanen" }] },
  "away": { "name": "Tapiolan Honka", "color": null, "players": [] },
  "rules": { "periods": 4, "periodMin": 8, "otMin": 3, "breakMin": 1, "halfMin": 5, "shotClock": true, "gameClock": true,
             "toMode": "fiba", "toPerGame": null, "toSec": 60, "bonus": 5, "foulOut": 5 },
  "officials": { "referees": [{ "id": "…", "name": "Tuomas Tuomari" }],
                 "table": [{ "id": "…", "name": "Kaisa Kirjuri", "role": "scorer" }] },
  "back": "https://…/#/admin/t/<turnaus>?tab=results&game=<ottelu>"
}
```

- Tulostaulu kysyy ennen kuin aloittaa uuden pelin (käynnissä oleva peli nollataan) ja poistaa tiedot osoitteesta.
- Asetetaan joukkueiden nimet, värit (jos annettu), pelaajanumerot ja nimet sekä säännöt: jaksot, jakson pituus, jatkoaika, tauot (jaksojen välinen ja puoliaika), heittokello päällä/pois, pelikello (`gameClock`: `false` = hallin kello; puuttuva = tulostaulun kello), aikalisät (`fiba` = 2 + 3 tai `game` = `toPerGame` per peli) ja niiden pituus, joukkuevirheraja (`bonus`) ja henkilökohtainen virheraja (`foulOut`). Puuttuva arvo jättää asetuksen ennalleen. Muut asetukset (äänet, tilastot, striimi) säilyvät.
- **Useita otteluita samassa selaimessa:** Turnauskorin ottelulla on oma tallennuspaikka (`bb-scoreboard-v1-<ottelu>`), ja välilehti muistaa ottelunsa (`sessionStorage`), joten eri välilehdillä voi pitää eri otteluita auki omine näyttöikkunoineen. Saman ottelun linkki uudelleen avattuna tarjoaa keskeneräisen pelin jatkamista. Muistissa enintään 8 ottelua. Ilman Turnauskoria käytetään yhteistä paikkaa kuten ennen.
- `live` (valinnainen): `{url, key, game, token}` reaaliaikaiseen pöytäkirjaan (Turnauskorin ADR-0008). Tulostaulu lähettää tapahtumat Supabasen funktiolle `record_game_events` julkisella avaimella ja ottelukohtaisella pöytäkirja-avaimella. Jokaisella tapahtumalla on tunniste; Tulostaulu vertaa omaa tapahtumalistaansa kuitattuun ja lähettää lisäykset, poistot (kumoaminen) ja korvaukset sekä ottelun tilan (jakso, kello, päättyminen). Lähettämättömät jäävät laitteelle ja lähtevät 5 s välein, kun yhteys toimii. Otsikkopalkin merkki: Turnauskori ✓ (tallennettu), n … (jonossa), n ! (ei yhteyttä), avain ei kelpaa (avaa ottelu uudelleen Turnauskorista). Live-ottelussa tulos on voimassa heti, ja Peli päättyi -ikkunan Merkitse tuomaroinnit tallentaa tuomarien koko ottelu -tiedon Turnauskoriin.
- **Hallin kello** (`gameClock: false`, myös asetuksissa ja ottelun valmistelussa: *Pelikello: Tulostaulu / Hallin kello*): tulostaulu ei näytä eikä käytä pelikelloa eikä omaa heittokelloaan (heittokelloasetus säilyy). Jakso vaihdetaan ja peli päätetään Seuraava jakso -painikkeella (tauot ja jatkoaika kuten ennen), ja jakson päättyminen kirjataan samalla. Viimeisten 2 minuutin aikalisäsääntöä ei sovelleta automaattisesti: viimeisessä jaksossa ja jatkoajalla painike *Viimeiset 2 min* kytkee sen (oletuksena pois). Tapahtumilla on jakso mutta ei peliaikaa (`clock: null`), ja tilaksi lähetetään `live: {period}` ilman kelloa; striimiin ei lähetetä kelloa.
- `players[].cap` (valinnainen): `C` kapteeni tai `VC` varakapteeni.
- `officials` (valinnainen): ottelun tuomarit ja toimitsijat (`role`: `scorer` pöytäkirja, `timer` ajanotto, `shot_clock` heittokello, `stats` tilastointi). Nimet esitäytetään ottelun valmisteluun.
- **Ottelun valmistelu** (kaikissa peleissä) tehdään ottelua edeltävän kellon aikana, mieluiten viimeistään 3 minuuttia ennen alkua. Turnauskorin ottelussa valmistelu aukeaa heti, ja ottelua edeltävän kellon voi käynnistää siitä; muuten se avataan Ottelun valmistelu -painikkeesta. Valmistelussa muokataan kokoonpanot (pelinumero, nimi, kapteeni C ja varakapteeni VC sekä valinnaisesti viisi aloittajaa), tuomarien ja toimitsijoiden nimet ja säännöt. Keskeneräisen valmistelun voi tallentaa; 3 minuutin varoitus kertoo, jos se on kesken. Ottelu alkaa, kun kaikki kolme kohtaa on kuitattu. Nimet ja aloittajat kirjataan lokiin, kapteenimerkintä (C/VC) näkyy pöytäkirjassa ja tilastoissa.
- Pelin päätyttyä **Peli päättyi** -ikkunassa on **Lähetä tulos Turnauskoriin**, joka avaa `back`-osoitteen lisäten `&home=<pisteet>&away=<pisteet>`. Jos Turnauskorista tuli tuomareita, ensin kysytään, tuomitsiko kukin koko ottelun, ja linkkiin lisätään `&refs=<id>:<1|0>,…` (palkkioita varten). Tuomarin id säilyy vain, jos nimeä ei muutettu valmistelussa. Turnauskorissa järjestäjä tarkistaa ja vahvistaa tuloksen.
- Käsin aloitettu uusi peli irrottaa tulostaulun Turnauskorin ottelusta.
