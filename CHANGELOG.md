# Versiohistoria

Kaikki merkittävät muutokset kirjataan tähän tiedostoon. Versiot noudattavat semanttista versiointia (PÄÄ.SIVU.KORJAUS). Sama historia näkyy sovelluksessa asetussivun alalaidasta.

## 1.29.5 – 2026-12-30

- Tabletin vaakanäytöllä ohjausikkunan taulu pienenee niin, että kello, heittokello, Kumoa ja pelaajavirheet mahtuvat paremmin näkyviin; näyttöikkuna ja koko näyttö eivät muutu
- Puhelimessa yläpalkki on kahdella rivillä ja +1, +2 ja +3 samalla rivillä
- Pikanäppäimet eivät näy painikkeissa kosketuslaitteilla, ellei niitä valitse asetuksista
- Pisteitä, virheitä ja aikalisiä ei voi kirjata ennen ottelun alkua myöskään näppäimistöllä

## 1.29.4 – 2026-12-25

- Logokirjasto toimii osoitteessa tulostaulu.pilke.dev: luettelo on tiedostossa `logos/logos.json` (aiemmin se haettiin GitHubista vain vanhassa github.io-osoitteessa, joten kirjasto oli tyhjä)

## 1.29.3 – 2026-12-25

- Ohjausnäkymä mahtuu puhelimen pystynäyttöön (aiemmin kellopaneeli vaati 524 px)
- Asetuksissa linkki tietosuojasivulle ja palauteosoite
- Jaetuissa linkeissä kuva ja kuvaus; tuntematon osoite avaa oman 404-sivun (`404.html`, `wrangler.jsonc`)

## 1.29.2 – 2026-12-25

- Englanninkielinen sivu (`en.html`) toimii taas: heittomerkki versiohistorian tekstissä katkaisi sivun koodin versiossa 1.29.1.

## 1.29.1 – 2026-12-20
- Fontit ladataan tulostaulun omalta palvelimelta eikä Googlen palvelimilta, joten selain ei lähetä IP-osoitetta Googlelle (kansio `fonts/`, SIL Open Font License 1.1)

## 1.29.0 – 2026-12-15
- Aloitusviisikko Turnauskoriin: ottelun valmistelussa merkityt aloittajat lähtevät Turnauskorin pöytäkirjaan (tapahtuma `lineup`), kun ottelu alkaa, ja uudelleen, jos niitä muutetaan; ilman merkittyjä aloittajia mitään ei lähetetä. Ei vaikuta tulokseen, kelloon, tilastoihin eikä tulostaulun näkymään
- Jos Turnauskori ei vielä tunne `lineup`-tapahtumaa (HTTP 400), se jätetään lähettämättä (varoitus selaimen konsolissa) eikä se viivästytä muita tapahtumia
- Turnauskorin pöytäkirja näyttää aloitusviisikon vasta sen `lineup`-migraation jälkeen; julkaise Turnauskorin migraatio ensin

## 1.28.2 – 2026-12-09
- Uusi osoite tulostaulu.pilke.dev: vanha osoite oscarnissin.github.io/scoreboard ohjaa sinne (polku, parametrit ja #-osa säilyvät). Selaimeen tallennetut ottelut ja asetukset eivät siirry; vanhan osoitteen saa auki lisäämällä perään `?vanha`

## 1.28.1 – 2026-12-06
- Tilastoija: Vapaaheitto ohi -tapahtuma poistui; ohi menneet vapaaheitot kirjaa kirjanpitäjä vapaaheittoruudusta, joten samaa heittoa ei lasketa kahdesti (aiemmin kirjatut tilastoijan `ft_miss`-tapahtumat näkyvät ja palautuvat ennallaan)

## 1.28.0 – 2026-12-06
- Virheen rangaistus: virheen jälkeen valitaan vapaaheittojen määrä (Ei vapaaheittoja, 1, 2 tai 3 VH); oletus 2, kun joukkuevirheet ovat täynnä, teknisissä sekä päävalmentajan ja joukkuepenkin virheissä 1 ja muissa erikoisvirheissä 2; pöytäkirjassa FIBA-merkintä (esim. P2), ja tieto lähtee Turnauskoriin (`detail.fts`)
- Vapaaheitot: virheen jälkeen vastapuolen paneelissa valitaan heittäjä ja kirjataan heitot Sisään tai Ohi; ohi menneet näkyvät tilastoissa (VH onnistuneet/yritykset) ja Turnauskorissa (`ft_miss`), ja palautuvat ottelun palautuksessa
- Tilastoija: yksi Ohi-painike; heiton paikka ratkaisee, onko se 2p vai 3p (kaaren takaa 3p), ja ilman paikkaa valitaan 2p tai 3p
- Vain heittokello toiselle laitteelle: Kellolaite (QR) kysyy, siirretäänkö pelikello ja heittokello vai vain heittokello; heittokellolaitteessa (`#role=shot`) suuri heittokello, 24 / 14, Käynnistä/Pysäytä, korjaus ja summeri, ja heittokello pysähtyy pelikellon pysähtyessä; kirjanpitäjän laite pitää pelikellon ja näyttää heittokellon; Ota heittokello tähän laitteeseen palauttaa sen
- Vaatii Turnauskorin migraation `20261228000000_shot_role.sql`

## 1.27.0 – 2026-12-06
- Tilastoija nopeammaksi: molempien joukkueiden pelaajat näkyvät yhtä aikaa (koti | vieras), ja kirjaus on pelaaja → tapahtuma tai tapahtuma → pelaaja; joukkueen valinta poistui
- Uusi kori: kirjanpitäjän uusi 2 tai 3 pisteen kori näkyy tilastoijalle ylimpänä korttina; napautus kenttäkuvaan merkitsee heiton paikan, sen jälkeen valitaan syöttäjä (tai Ei syöttäjää), ja kortti siirtyy seuraavaan koriin; Ohita ja käsittelemättömien määrä
- Kortti ei estä muuta kirjausta; käsitellyt ja ohitetut korit ovat muokattavissa Korit-listassa
- Palvelinrajapinta ennallaan (ei uusia migraatioita)

## 1.26.0 – 2026-12-05
- Tilastoija (toimitsijaroolit, vaihe 3): Turnauskorin ottelussa tilastoinnin voi antaa erilliselle laitteelle QR-koodilla tai linkillä; painike Tilastoija (QR) kohdassa Kellon ja jakson korjaus ja ottelun valmistelussa, Poista tilastoija lopettaa sen
- Tilastoijan näkymä (`#role=stats`): joukkue, pelaaja ja tapahtuma (ohi 2p ja 3p valinnaisesti paikan kanssa, vapaaheitto ohi, hyökkäys- ja puolustuslevypallo, riisto, blokki, menetys); kumoa viimeisin; yhteyden tila ja jono, kirjaukset lähtevät uudelleen katkon jälkeen ja palautuvat uudelleenlatauksessa
- Korien lisätiedot: tilastoija lisää kirjanpitäjän koreihin syöttäjän ja heiton paikan; pisteet tulevat vain kirjanpitäjältä
- Vaatii Turnauskorin migraation `20261227000000_stats_role.sql`

## 1.25.1 – 2026-12-05
- Turnauskorin ottelun jatkaminen tallennetusta: linkin uusi pöytäkirja-avain otetaan käyttöön. Aiemmin tallennettu avain jäi käyttöön, ylälaidassa luki "avain ei kelpaa" eikä ottelu päivittynyt Turnauskoriin.

## 1.25.0 – 2026-12-05
- Ottelun palautus Turnauskorista: kun Turnauskorin ottelu avataan laitteella, jolla sitä ei ole tallennettuna (esim. laite vaihtui, akku loppui tai Uusi peli painettiin), tulostaulu tarjoaa ottelun palauttamista Turnauskoriin kirjatuista tapahtumista (`game_restore`): pisteet, virheet, aikalisät, jakso, pöytäkirja ja pelikello (pysäytettynä); kirjattuja tapahtumia ei lähetetä uudelleen. Loki, kumoamishistoria, kirjausajat, hallintanuoli ja heittokello eivät palaudu
- Aloita alusta poistaa Turnauskoriin jo kirjatut tapahtumat, joten pisteet eivät tuplaannu
- Palauta ottelu Turnauskorista -painike kohdassa Kellon ja jakson korjaus
- Uusi peli kertoo, että Turnauskorin ottelu jää kesken ja sen voi palauttaa
- Vaatii Turnauskorin migraation `20261226000000_game_restore.sql`

## 1.24.0 – 2026-12-05
- Pelaajien nimet tiedostosta: Tuo nimet tiedostosta -painike lukee teksti- tai CSV-tiedoston (esim. Excelistä tallennettu); pelinumero on ensimmäinen 0–99-sarake, nimi muut sarakkeet (pelkät luvut ja päivämäärät ohitetaan), otsikkorivit ohitetaan; UTF-8 tai Windows-1252

## 1.23.0 – 2026-12-04
- Kellolaite (toimitsijaroolit): Turnauskorin ottelussa pelikellon ja heittokellon voi antaa erilliselle laitteelle (puhelin tai tabletti) QR-koodilla tai linkillä; painike Kellolaite (QR) ottelun valmistelussa ja kohdassa Kellon ja jakson korjaus
- Kellonäkymä (`#role=clock`): suuri Käynnistä/Pysäytä (myös välilyönti), heittokello 24 / 14 / seis, pelikellon korjaus ja jakson alkuun; summeri ajan loppuessa; yhteyden tila näkyy, ja muutokset lähetetään uudelleen katkon jälkeen
- Kirjanpitäjän laite näyttää kellolaitteen ajan (myös näyttöikkunassa), ja tapahtumien peliaika tulee siitä; jakson vaihto asettaa kellolaitteen uuden jakson alkuun
- Ota kello tähän laitteeseen palauttaa kellon kirjanpitäjälle viimeisellä tunnetulla ajalla; kellolaite kertoo, että kello on otettu takaisin
- QR-koodit: qrcode-generator 1.4.4 (MIT) vendoroituna tiedostoon `qrcode.js`, mukana offline-välimuistissa
- Vaatii Turnauskorin migraation `20261223000000_table_roles.sql`

## 1.22.1 – 2026-12-04
- Hallin kello: taukokellon pysäytys välilyönnillä ei enää neuvo käynnistämään pelikelloa, jakson käsin vaihto ei puhu kellosta, lokin yhteenvedossa ei ole peliaikaa ja korjauskohdan otsikko on Jakson korjaus
- Turnauskorin ottelun avauksen vahvistus mainitsee myös pelikellon (Tulostaulu tai hallin kello)
- Ohjeeseen kohta Hallin kello (tilastointi ilman pelikelloa)

## 1.22.0 – 2026-12-04
- Hallin kello -tila: asetus ja ottelun valmistelu "Pelikello: Tulostaulu / Hallin kello"; hallin kellolla tulostaulu ei näytä eikä käytä peli- ja heittokelloa, ja jakso vaihdetaan Seuraava jakso -painikkeella
- Hallin kellolla viimeisten 2 minuutin aikalisäsääntö kytketään käsin (Viimeiset 2 min) viimeisessä jaksossa ja jatkoajalla
- Turnauskori: pelikello linkin säännöistä (rules.gameClock); hallin kellolla tapahtumilla ja live-tilassa on jakso ilman peliaikaa

## 1.21.0 – 2026-12-02
- Useita otteluita samassa selaimessa: Turnauskorin ottelulla oma tallennuspaikka, joten eri välilehdillä voi olla eri ottelut auki (ja omat näyttöikkunat)
- Saman ottelun linkki uudelleen avattuna: tallennetun keskeneräisen pelin voi jatkaa nollaamatta
- Muistissa enintään 8 Turnauskorin ottelua; vanhimmat poistuvat

## 1.20.0 – 2026-12-02
- Reaaliaikainen pöytäkirja: Turnauskorin ottelussa tapahtumat (pisteet, virheet, aikalisät, jaksot, kumoamiset) tallentuvat Turnauskoriin heti, ja ottelua voi seurata livenä
- Katkokset: tapahtumat jonotetaan laitteelle ja lähetetään, kun yhteys palaa; otsikkopalkin merkki kertoo tilan
- Ottelun päättyessä tulos on voimassa heti; tuomaroinnit merkitään Turnauskoriin ilman paluulinkkiä

## 1.19.0 – 2026-12-02
- Ottelun valmistelu ottelua edeltävän kellon aikana: valmistelu-painike ennen ottelua, Turnauskorin ottelussa valmistelu aukeaa heti ja ottelua edeltävän kellon voi käynnistää siitä
- Kokoonpanojen muokkaus valmistelussa: pelinumerot, nimet, kapteeni ja varakapteeni sekä valinnaiset aloittajat
- Säännöt muokattavissa valmistelussa; keskeneräisen valmistelun voi tallentaa, ja 3 minuutin varoitus kertoo, jos se on kesken
- Turnauskori: kapteeni ja varakapteeni ottelun tiedoista

## 1.18.0 – 2026-12-02
- Ottelun valmistelu: kokoonpanot, tuomarit, toimitsijat ja säännöt tarkistetaan ennen ottelun aloitusta
- Tuomarien ja toimitsijoiden nimet pöytäkirjaan; Turnauskorin ottelussa nimet tulevat linkistä
- Turnauskori: tuloksen mukana tieto, tuomitsiko tuomari koko ottelun

## 1.17.0 – 2026-11-30
- Turnauskori: myös puoliajan tauko, heittokello, aikalisät ja niiden pituus sekä virherajat ottelun säännöistä

## 1.16.0 – 2026-11-30
- Turnauskori: ottelun joukkueet, pelaajat ja peliajat Turnauskorin linkistä
- Turnauskori: tuloksen lähetys takaisin Turnauskoriin pelin päätyttyä

## 1.15.0 – 2026-11-27
- Pelaajien nimet: näkyvät pisteentekijän valinnassa, tilastoissa, pöytäkirjassa ja striimissä

## 1.14.0 – 2026-11-27
- Striimi: joukkueiden logot striimin tulospalkkiin

## 1.13.0 – 2026-11-27
- Striimi: tilanne, pelikello ja tapahtumat striimin tulospalkkiin Firebasen kautta

## 1.12.1 – 2026-11-04
- Ohjeeseen selitys offline-käytöstä

## 1.12.0 – 2026-11-04
- Versiohistoria ja versionumero asetusten alalaitaan
- Päivitysten tarkistus: kertoo, jos GitHubissa on uudempi versio

## 1.11.0 – 2026-11-04
- Offline-tuki: sovellus aukeaa ja latautuu uudelleen ilman verkkoa
- Sovelluksen voi asentaa koneelle tai tabletille
- Ilmoitus, kun verkkoyhteys puuttuu

## 1.10.0 – 2026-11-04
- Varmistus, jos ottelu aloitetaan ottelua edeltävän ajan ollessa kesken
- Varmistus, jos pelikello käynnistetään aikalisän tai tauon aikana
- Kello ja summeri toimivat myös, kun ohjausikkuna on taustalla
- Näyttöikkuna päivittää itseään itsenäisesti
- Summerin testaus asetuksissa, voimakkaampi summeri

## 1.9.0 – 2026-11-04
- Ottelua edeltävä kello: erilliset kentät "Alkaa minuutin päästä" ja "Alkaa klo"
- Ottelua edeltävän kellon ruutu auki heti uudessa ottelussa
- Seuraava jakso -napissa näkyy, mihin jaksoon siirrytään

## 1.8.0 – 2026-11-04
- Ottelua edeltävä vaihe ja Aloita ottelu -painike
- Pelikello, nuoli ja muut ohjaimet näkyvät vasta ottelun alettua

## 1.7.0 – 2026-11-04
- FIBA 2026 virhetyypit: tekninen luokka 1 ja 2, pysäyttävä, räikeä, pelistä erottava, päävalmentaja ja joukkuepenkki
- Automaattinen pelistä erottaminen uusien sääntöjen mukaan
- Pikanäppäinmerkit painikkeissa (asetuksista pois päältä)

## 1.6.0 – 2026-11-04
- Erikoisvirheet ja automaattinen ulosajo
- Nuolinäppäimet asettavat hallintanuolen

## 1.5.1 – 2026-11-04
- Asetussivun asettelu siistitty tasaisiin riveihin

## 1.5.0 – 2026-11-04
- Logokirjasto GitHubin logos-kansiosta ja logoehdotukset nimen perusteella
- Kolmiosainen nuolinappi: ← / Käännä nuoli / →

## 1.4.0 – 2026-11-04
- Hallintanuoli vilkkuu, jos sitä ei ole asetettu pelikellon käynnistyessä
- Ottelua edeltävän kellon voi asettaa tiettyyn aikaan
- Välilyönti pysäyttää taukokellon eikä käynnistä pelikelloa tauon aikana
- Taukokellon pysäytys ja jatko

## 1.3.0 – 2026-11-04
- Ottelua edeltävä kello summereineen
- Taukokello jaksojen väliin ja puoliajalle
- Aikalisäkello ja aikalisän minuutti pöytäkirjaan

## 1.2.0 – 2026-11-04
- Puoliajalla huomautus hyökkäyssuunnan vaihdosta ja nuolen kääntö
- Pelin päättymisikkuna: tilastojen ja lokin lataus, uusi peli

## 1.1.0 – 2026-11-04
- "Päätä peli?" -kysymys viimeisen jakson jälkeen
- Varmistus seuraavaan jaksoon siirryttäessä
- Uusi kellopaneeli: kello, nuoli ja seuraava jakso isoina nappeina

## 1.0.0 – 2026-11-04
- Uusi ulkoasu ja terävämmät fontit
- Ohjeet ?-napin taakse
- Pisteentekijät, tilastot ja pöytäkirja
- Pelaajavirheiden enimmäismäärä

## 0.9.0 – 2026-11-04
- Englanninkielinen versio

## 0.8.0 – 2026-11-04
- Joukkueiden logot
- Pelinumerot järjestyvät automaattisesti
- Aikalisän poisto

## 0.7.0 – 2026-11-04
- Pelkät joukkuevirheet -tila
- Jakson valinta käsin ja vapaampi peliajan muokkaus
- Pohjat ja asetuskoodit
- Loki

## 0.6.0 – 2026-11-04
- Suomenkielinen käyttöliittymä

## 0.5.0 – 2026-11-04
- Virheen poisto
- Iso kääntyvä hallintanuoli ja sen pikanäppäin
- Viimeisten 2 minuutin korostus

## 0.4.0 – 2026-11-04
- Joukkueiden nimet muokattavissa
- Virheet ja aikalisät palloina
- Punainen valo, kun kello on pysähtynyt

## 0.3.0 – 2026-11-04
- Pelaajanumeroiden valinta

## 0.2.0 – 2026-11-04
- Pelaajavirheet tulostaululla
- Erillinen näyttöikkuna

## 0.1.0 – 2026-11-04
- Ensimmäinen versio: pisteet, virheet, aikalisät, jaksot, pelikello, heittokello, kumoa ja näyttötila
