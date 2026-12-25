# Koripallon tulostaulu

Selaimessa toimiva koripallon tulostaulu ja pöytäkirja. Ohjaus yhdellä ikkunalla, tulostaulu erillisessä näyttöikkunassa (esim. televisio tai projektori). Toimii myös ilman verkkoyhteyttä.

- Suomenkielinen versio: `index.html`
- Englanninkielinen versio: `en.html`
- Osoite: https://tulostaulu.pilke.dev/ (vanha https://oscarnissin.github.io/scoreboard/ ohjaa uuteen; `?vanha` jättää ohjauksen väliin)
- Nykyinen versio: **1.29.4** (katso [CHANGELOG.md](CHANGELOG.md))

## Tiedostot

| Tiedosto | Tarkoitus |
|---|---|
| `index.html` | Sovellus suomeksi (kaikki koodi yhdessä tiedostossa) |
| `en.html` | Sovellus englanniksi |
| `sw.js` | Offline-tuki (service worker) |
| `qrcode.js` | QR-koodien piirto kellolaitteen ja tilastoijan linkeille (qrcode-generator 1.4.4, MIT, vendoroitu muuttamattomana) |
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

## Kellolaite (toimitsijaroolit)

Turnauskorin live-ottelussa peli- ja heittokellon voi antaa erilliselle laitteelle, esimerkiksi ajanottajan puhelimelle: **Kellolaite (QR)** ottelun valmistelussa tai kohdassa Kellon ja jakson korjaus, ja QR-koodi tai linkki avataan toisella laitteella. Kellolaitteessa on vain kello (Käynnistä/Pysäytä, heittokello 24 / 14 / seis, korjaus ja summeri). Kirjanpitäjän laite näyttää kellolaitteen ajan myös näyttöikkunassa, kirjaa tapahtumien peliajan siitä ja vaihtaa jaksot. **Ota kello tähän laitteeseen** palauttaa kellon kirjanpitäjälle, jos kellolaite tai verkko katkeaa. Tekninen kuvaus kohdassa Turnauskori-yhteys.

Kellolaite (QR) kysyy, siirretäänkö **pelikello ja heittokello** (kellolaite) vai **vain heittokello**: silloin pelikello jää kirjanpitäjälle ja heittokellolaitteessa on suuri heittokello, 24 / 14, Käynnistä/Pysäytä, ±1 s ja summeri. Heittokello pysähtyy, kun kirjanpitäjän pelikello pysähtyy, ja käynnistetään käsin. Kirjanpitäjän laite näyttää heittokellolaitteen ajan myös näyttöikkunassa; **Ota heittokello tähän laitteeseen** palauttaa sen. Vain toinen (kellolaite tai heittokellolaite) on käytössä kerrallaan.

## Vapaaheitot ja rangaistus

Virheen jälkeen vastapuolen paneeliin aukeaa **Vapaaheitot**-ruutu. Rangaistus valitaan napilla *Ei vapaaheittoja / 1 VH / 2 VH / 3 VH*; oletus on henkilökohtaisessa virheessä 2, kun virheen tehneen joukkueen joukkuevirheet ovat täynnä (vähintään `bonus` tämän virheen jälkeen), muuten 0, teknisissä (T1, T2) sekä päävalmentajan (C) ja joukkuepenkin (B) virheissä 1 ja muissa erikoisvirheissä 2. Pöytäkirjassa rangaistus näkyy FIBA-merkintänä (P2) tai muodossa "1 VH". Kun vapaaheittoja on, valitaan heittäjä (pysyy valittuna ruudun ajan) ja kirjataan jokainen heitto *Sisään* (tavallinen +1) tai *Ohi*. *Valmis* sulkee ruudun, ja *Kumoa* peruu heiton kerrallaan. Tilastojen VH-sarake: onnistuneet/yritykset.

## Tilastoija (toimitsijaroolit)

Turnauskorin live-ottelussa tilastoinnin voi antaa erilliselle laitteelle: **Tilastoija (QR)** kohdassa Kellon ja jakson korjaus tai ottelun valmistelussa, ja QR-koodi tai linkki avataan tilastoijan laitteella. Molempien joukkueiden pelaajat näkyvät yhtä aikaa (koti | vieras, kummallakin myös Joukkue-painike). Tilastoija napauttaa pelaajan ja sitten tapahtuman (tai ensin tapahtuman ja sitten pelaajan): ohi 2p ja ohi 3p (paikan voi merkitä kenttäkuvaan tai ohittaa), hyökkäys- ja puolustuslevypallo, riisto, blokki ja menetys (levypallon voi kirjata myös joukkueelle). Kun kirjanpitäjä kirjaa 2 tai 3 pisteen korin, se näkyy ylimpänä **Uusi kori** -korttina: napautus kenttäkuvaan merkitsee heiton paikan (tai *Ei paikkaa*), sen jälkeen valitaan syöttäjä joukkueen numeroista tai *Ei syöttäjää*, ja kortti siirtyy seuraavaan käsittelemättömään koriin; *Ohita* jättää korin ilman lisätietoja, ja kortissa näkyy käsittelemättömien määrä. Kortti ei estä muuta kirjausta. Kohdassa Korit näkyvät kirjanpitäjän viimeisimmät 2 ja 3 pisteen korit; niistä lisätietoja voi muokata myöhemmin. Pisteet ja pöytäkirja ovat kirjanpitäjän: tilastoija ei voi muuttaa niitä. **Kumoa viimeisin** poistaa tilastoijan oman viimeisimmän kirjauksen. **Poista tilastoija** (Tilastoija ✓ (QR) -ikkunassa) lopettaa tilastoijan laitteen kirjaukset; jo kirjatut tilastot säilyvät. Tekninen kuvaus kohdassa Turnauskori-yhteys.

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

Lisää repositorioon kansio `logos` ja sinne logot (PNG, JPG, WebP tai SVG). Nimeä tiedostot joukkueen mukaan, esim. `espoon-basket.png`, niin sovellus ehdottaa logoa automaattisesti, kun joukkueen nimi täsmää. Kirjaston sisältö luetaan tiedostosta `logos/logos.json`. Päivitä se aina, kun lisäät tai poistat logon:

```
python3 -c "import json,os;print(json.dumps(sorted(f for f in os.listdir('logos') if not f.endswith('.json') and f[0]!='.'),indent=2))" > /tmp/logos.json && mv /tmp/logos.json logos/logos.json
```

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
- **Ottelun palautus**: kun live-ottelun linkki avataan laitteella, jolla ottelua ei ole tallennettuna keskeneräisenä (tai tallennettu peli halutaan aloittaa alusta), Tulostaulu kutsuu funktiota `game_restore(p_game, p_token)` (vain pöytäkirja-avain). Jos Turnauskorissa on tapahtumia tai ottelu on käynnissä, se tarjoaa **Palauta ottelu** / **Aloita alusta**. Palautus rakentaa pelitilan tapahtumista (pisteet, joukkue-, pelaaja-, erikois- ja päävalmentajan virheet, aikalisät, jakso, päättyminen, pöytäkirja) samoilla tunnisteilla ja merkitsee ne lähetetyiksi, joten mitään ei lähetetä uudelleen; tunnisteettomat tapahtumat lasketaan mutta eivät lähde. Pelikello otetaan `live`-tilasta (`left_ms`, käynnissä olevasta vähennetään `now_ms − at`) ja jätetään pysäytetyksi. Loki, kumoamishistoria, kirjausajat, hallintanuoli ja heittokello eivät palaudu. *Aloita alusta* poistaa kirjatut tapahtumat (`del`, lähetysjonon kautta 300 kerrallaan). Sama palautus käsin: *Palauta ottelu Turnauskorista* kohdassa Kellon ja jakson korjaus. Uusi peli kesken live-ottelun kertoo, että ottelu jää Turnauskoriin kesken ja sen voi palauttaa. Vaatii Turnauskorin migraation `20261226000000_game_restore.sql`.
- **Hallin kello** (`gameClock: false`, myös asetuksissa ja ottelun valmistelussa: *Pelikello: Tulostaulu / Hallin kello*): tulostaulu ei näytä eikä käytä pelikelloa eikä omaa heittokelloaan (heittokelloasetus säilyy). Jakso vaihdetaan ja peli päätetään Seuraava jakso -painikkeella (tauot ja jatkoaika kuten ennen), ja jakson päättyminen kirjataan samalla. Viimeisten 2 minuutin aikalisäsääntöä ei sovelleta automaattisesti: viimeisessä jaksossa ja jatkoajalla painike *Viimeiset 2 min* kytkee sen (oletuksena pois). Tapahtumilla on jakso mutta ei peliaikaa (`clock: null`), ja tilaksi lähetetään `live: {period}` ilman kelloa; striimiin ei lähetetä kelloa.
- **Kellolaite (toimitsijaroolit)**: live-ottelussa (ei hallin kellolla) kirjanpitäjä voi antaa peli- ja heittokellon erilliselle laitteelle painikkeella *Kellolaite (QR)* (ottelun valmistelu tai Kellon ja jakson korjaus; kellon pitää olla pysähdyksissä). Tulostaulu pyytää kellolaitteen avaimen funktiolla `role_token(p_game, p_token, 'clock')` ja näyttää linkin `…#role=clock&c=<base64url(JSON)>` QR-koodina; JSON: `{url, key, game, token, periods, periodMin, otMin, shotClock, per, left, shot, title}` (`token` = kellolaitteen avain, `left`/`shot` = kellot antohetkellä ms). Kellonäkymä lähettää koko kellon tilan `record_game_events`-funktiolle muodossa `{op: 'clock', left_ms, running, shot_ms, shot_running}` jokaisesta muutoksesta ja käynnissä 5 s välein (vain uusin tila jonossa, uudelleenyritys 3 s välein) ja kysyy `game_live`-funktiolta 2 s välein jakson: kirjanpitäjän jakson vaihto asettaa kellon uuden jakson alkuun pysäytettynä. Kirjanpitäjän laite ei silloin aja kelloa eikä lähetä kellokenttiä (`live: {period}`), vaan kysyy `game_live`-funktiolta noin sekunnin välein `live.clock`-tilan ja laskee kellon palvelimen aikaleimasta (`at`) palvelimen ja laitteen kellon erolla (`now_ms` pyynnön puolivälissä); tapahtumien peliaika tulee tästä kellosta, ja summeri soi kellolaitteessa. *Ota kello tähän laitteeseen* kutsuu `revoke_role_token`-funktiota (uudelleen, kunnes onnistuu) ja jatkaa kelloa viimeisellä tunnetulla ajalla; kellolaite saa `err_permission`-vastauksen ja lopettaa lähetyksen. Tila säilyy uudelleenlatauksessa (kirjanpitäjä `…-live`, kellolaite `bb-clock-<avaimen alku>`). Realtimea ei käytetä. Vaatii Turnauskorin migraation `20261223000000_table_roles.sql`.
- **Heittokellolaite (vain heittokello)**: *Kellolaite (QR)* tarjoaa valinnan *Siirrä vain heittokello* (live-ottelu, heittokello käytössä). Tulostaulu pyytää avaimen `role_token(p_game, p_token, 'shot')` ja näyttää linkin `…#role=shot&c=<base64url(JSON)>`; JSON: `{url, key, game, token, shot, title}` (`shot` = heittokello antohetkellä ms). Heittokellolaite lähettää `record_game_events`-funktiolle `{op: 'shot', shot_ms, running}` jokaisesta muutoksesta ja käynnissä 5 s välein (vain uusin tila, uudelleenyritys 3 s välein); palvelin tallentaa `live.shot = {shot_ms, running, at}`. Laite kysyy `game_live`-funktiolta 2 s välein kirjanpitäjän pelikellon (`live.left_ms`, `running`, `at`) ja näyttää sen; kun pelikello pysähtyy, käynnissä oleva heittokello pysäytetään pysähtymishetken arvoon. Kirjanpitäjän laite pitää pelikellon ja lähettää tilan kuten ennen; se kysyy `game_live`-funktiolta noin sekunnin välein `live.shot`-tilan ja näyttää heittokellon (riippumatta omasta pelikellosta) mutta ei aja eikä soita sitä. *Ota heittokello tähän laitteeseen* kutsuu `revoke_role_token(p_game, p_token, 'shot')` (palvelin poistaa myös `live.shot`), ja heittokello jatkuu tässä laitteessa viimeisellä tunnetulla ajalla. Kellolaitteen luonti ottaa heittokellon takaisin ja päinvastoin. Tila säilyy uudelleenlatauksessa (`bb-shot-<avaimen alku>`). Vaatii Turnauskorin migraation `20261228000000_shot_role.sql`.
- **Virheen rangaistus ja vapaaheitot**: virhetapahtuman `detail = {kind, fts}`, jossa `kind` on `P` tai erikoisvirhe (`T1`, `T2`, `PV`, `RV`, `D`, `C`, `B`) ja `fts` = vapaaheittojen määrä 1–3 (FIBA P1–P3; puuttuu = ei vapaaheittoja). Rangaistuksen muutos lähtee korvauksena (`del` + `add` samalla tunnisteella). Onnistunut vapaaheitto on tavallinen `points`-tapahtuma (+1, `jersey` = heittäjä). Ohi mennyt vapaaheitto lähetetään kirjanpitäjän avaimella `{op: 'add', id: 'ft-…', type: 'stat', side, period, clock, jersey?, detail: {kind: 'ft_miss'}}`. Ottelun palautuksessa `fts` palautuu, ja tilastotapahtumista palautuvat vain `ft_miss`-tapahtumat, joiden tunniste alkaa `ft-` (kirjanpitäjän omat); tilastoijan tapahtumat (tunniste `st-…`) jäävät palauttamatta. Tilastoija puolestaan ottaa omikseen vain `st-`-tunnisteiset tilastotapahtumat.
- **Tilastoija (toimitsijaroolit, vaihe 3)**: live-ottelussa kirjanpitäjä luo painikkeella *Tilastoija (QR)* tilastoijan avaimen funktiolla `role_token(p_game, p_token, 'stats')` ja näyttää linkin `…#role=stats&c=<base64url(JSON)>` QR-koodina (virheenkorjaus M, pitkällä linkillä L); JSON: `{url, key, game, token, periods, h, a}`, jossa `token` = tilastoijan avain ja `h`/`a` = `{n: nimi, c: väri, p: [[numero, nimi?], …]}` (kokoonpanot kirjanpitäjän laitteelta, enintään 20 pelaajaa joukkueessa; 2 × 15 pelaajaa nimineen ≈ 1 600 merkkiä). *Poista tilastoija* kutsuu `revoke_role_token(p_game, p_token, 'stats')` (uudelleen 3 s välein, kunnes onnistuu); tilastoija saa `err_permission`-vastauksen ja lopettaa. Tilastoija kirjaa `record_game_events`-funktiolla vain omia tapahtumiaan `{op: 'add', id, type: 'stat', side, period, clock, jersey?, detail}` ja poistaa niitä `{op: 'del', id}`; kirjanpitäjän tapahtumiin se ei koske (jokaisella tiedolla yksi kirjoittaja). `detail = {kind, ref?, x?, y?}`:
  - Tilastoijan *Ohi*-painike avaa kenttäkuvan; laji ratkeaa paikasta FIBA-mitoilla (cm: `x`·1500, `y`·1400): kolme pistettä, jos (`y` ≤ 299 ja (`x` < 90 tai `x` > 1410)) tai etäisyys korista (750, 157,5) > 675, muuten kaksi. Ilman paikkaa valitaan *2p ohi* tai *3p ohi*.
  - `kind`: `miss2` ohi 2p, `miss3` ohi 3p, `ft_miss` vapaaheitto ohi (vain kirjanpitäjän vapaaheittoruudusta; tilastoijalla ei ole enää omaa painiketta, mutta aiemmin kirjatut näytetään), `oreb` hyökkäyslevypallo, `dreb` puolustuslevypallo, `stl` riisto, `blk` blokki, `tov` menetys, `ast` syöttö (`jersey` = syöttäjä, `side` = syöttäjän joukkue), `shot` korin heittopaikka (`jersey` = korin tekijä). `ast` ja `shot` viittaavat kirjanpitäjän koriin: `ref` = korin `points`-tapahtuman tunniste, ja niiden `period` ja `clock` ovat korin. Muiden `period` ja `clock` (jakson jäljellä oleva aika sekunteina kuten kirjanpitäjän tapahtumissa, hallin kellolla `null`) lasketaan viimeisimmästä tilasta: kirjanpitäjän `live.left_ms` tai kellolaitteen `live.clock`, käynnissä olevasta vähennetään kulunut aika palvelimen ajassa. `points` puuttuu aina; `jersey` puuttuu joukkueelle kirjatusta (esim. joukkueen levypallo).
  - `x`, `y` (valinnaiset, luvut 0–1, kolme desimaalia): heiton paikka puolikkaan kentän kuvassa, jossa hyökkäyssuunnan kori on ylhäällä. `x` = 0 vasen sivuraja … 1 oikea sivuraja keskiviivalta koria kohti katsottuna; `y` = 0 hyökkäyssuunnan päätyraja … 1 keskiviiva (kuva 15 m × 14 m, mittakaava sama molemmilla akseleilla). Takakentältä heitetty kirjataan keskiviivalle (`y` = 1).
  - Tilastoijan laite kysyy `game_restore`-funktiolta 3 s välein (kun sivu näkyy) tilan (jakso ja kello), kirjanpitäjän 2 ja 3 pisteen korit (Uusi kori -kortti näyttää vanhimman käsittelemättömän; käsitellyt ja ohitetut tallessa laitteella, ja kun tilastoija avataan ensimmäisen kerran, jo kirjatut korit merkitään käsitellyiksi; Korit-listassa 8 viimeisintä) ja omat tilastotapahtumat. Kirjaukset tallentuvat laitteelle (`bb-stats-<avaimen alku>`) ja lähtevät järjestyksessä enintään 100 kerrallaan, katkon jälkeen uudelleen 3 s välein; tunniste tekee lisäyksistä toistettavia. Uudelleenlatauksessa tai uudella laitteella palvelimen tilastotapahtumat otetaan mukaan, joten mitään ei tuplata. Kun jono on tyhjä, laitteen lista täsmätään palvelimeen, ja jos kirjanpitäjä kumoaa korin, siihen viitanneet syöttö ja heittopaikka poistetaan. Tilastot eivät vaikuta tulokseen. Vaatii Turnauskorin migraation `20261227000000_stats_role.sql`.
- **Aloitusviisikko**: kun ottelu on alkanut (ottelun valmistelu kuitattu) ja valmistelussa on merkitty joukkueen viisi aloittajaa, Tulostaulu lähettää joukkueelle tapahtuman `{op: 'add', id: 'lu-<home|away>', type: 'lineup', side, period: 1, clock: <jakson pituus s, hallin kellolla null>, detail: {starters: ['4', '5', …]}}` (pelinumerot merkkijonoina kuten `jersey`; ei `points`- eikä `jersey`-kenttää) edeltävällä `{op: 'del', id}`:llä, joten aloittajien muutos korvaa aiemman (Turnauskorissa voimassa joukkueen viimeisin `lineup`). Jos aloittajat poistetaan, lähetetään pelkkä `del`. Lähetys tapahtuu omana pyyntönään vasta, kun muu jono on tyhjä; jos Turnauskori hylkää sen (HTTP 400, esim. vanha tietokanta ilman `lineup`-tyyppiä), se pudotetaan jonosta (varoitus konsoliin) eikä sitä yritetä uudelleen ennen seuraavaa muutosta; muut virheet kuten muillakin tapahtumilla. Kuitattu tila `LIVE.lu`. Ottelun palautus ohittaa `lineup`-tapahtumat. Turnauskori tallentaa tyypin vasta omasta `lineup`-migraatiostaan alkaen.
- `players[].cap` (valinnainen): `C` kapteeni tai `VC` varakapteeni.
- `officials` (valinnainen): ottelun tuomarit ja toimitsijat (`role`: `scorer` pöytäkirja, `timer` ajanotto, `shot_clock` heittokello, `stats` tilastointi). Nimet esitäytetään ottelun valmisteluun.
- **Ottelun valmistelu** (kaikissa peleissä) tehdään ottelua edeltävän kellon aikana, mieluiten viimeistään 3 minuuttia ennen alkua. Turnauskorin ottelussa valmistelu aukeaa heti, ja ottelua edeltävän kellon voi käynnistää siitä; muuten se avataan Ottelun valmistelu -painikkeesta. Valmistelussa muokataan kokoonpanot (pelinumero, nimi, kapteeni C ja varakapteeni VC sekä valinnaisesti viisi aloittajaa), tuomarien ja toimitsijoiden nimet ja säännöt. Keskeneräisen valmistelun voi tallentaa; 3 minuutin varoitus kertoo, jos se on kesken. Ottelu alkaa, kun kaikki kolme kohtaa on kuitattu. Nimet ja aloittajat kirjataan lokiin, kapteenimerkintä (C/VC) näkyy pöytäkirjassa ja tilastoissa.
- Pelin päätyttyä **Peli päättyi** -ikkunassa on **Lähetä tulos Turnauskoriin**, joka avaa `back`-osoitteen lisäten `&home=<pisteet>&away=<pisteet>`. Jos Turnauskorista tuli tuomareita, ensin kysytään, tuomitsiko kukin koko ottelun, ja linkkiin lisätään `&refs=<id>:<1|0>,…` (palkkioita varten). Tuomarin id säilyy vain, jos nimeä ei muutettu valmistelussa. Turnauskorissa järjestäjä tarkistaa ja vahvistaa tuloksen.
- Käsin aloitettu uusi peli irrottaa tulostaulun Turnauskorin ottelusta.
