---
title: "README"
description: "Huoltokansio-projektin yleiskuvaus ja lukuohje."
document_id: "README"
version: "1.2"
status: "Approved"
author: "Jukka & Claude"
category: "Project Documentation"
last_updated: "2026-07-28"
---

# Huoltokansio – Delfin Atlantic SR-809C

> Tämä on Delfin Atlantic SR-809C -ulkoporealtaan sähköisen huoltokansion lähdeprojekti.
>
> Projektin sisältö ylläpidetään Markdown-muodossa ja julkaistaan staattisena dokumentaatiosivustona.

---

# 1 Mikä tämä projekti on

Tämä projekti sisältää porealtaan huoltokansion koko sisällön Markdown-muodossa.

Huoltokansio palvelee ensisijaisesti altaan omistajaa. Sen tulee olla käyttökelpoinen myös uudelle omistajalle tai huoltohenkilöstölle.

Huoltokansio ei korvaa valmistajan käyttöohjetta. Se täydentää sitä käytännön ylläpitodokumentaationa.

Projektin tavoitteet ja periaatteet on kuvattu dokumentissa [project_instructions.md](project_instructions.md).

---

# 2 Huoltokansion sisältö

Huoltokansio koostuu seuraavista dokumenteista.

| Dokumentti | Sisältö |
|------------|---------|
| 00-dokumentointiperiaatteet.md | Dokumentointistandardi |
| 01-perustiedot.md | Porealtaan pysyvät perustiedot |
| 02-kayttoonotto.md | Käyttöönotto ja käytön päättäminen |
| 03-viikoittainen-huolto.md | Säännölliset huoltotoimenpiteet |
| 04-vedenhoito.md | Veden kemiallinen hoito |
| 05-suodattimen-huolto.md | Suodattimien huolto |
| 06-vedenvaihto.md | Vedenvaihto |
| 07-talvikaytto.md | Talvikäyttö |
| 08-vianetsinta.md | Vianetsintä |
| 09-huoltoloki.md | Huoltoloki |
| 10-kemikaalit.md | Käytettävät kemikaalit |
| 11-tekniset-tiedot.md | Tekninen viiteaineisto |
| 12-yhteystiedot-ja-liitteet.md | Yhteystiedot ja liitteet |

Huoltokansion dokumentit sijaitsevat hakemistossa `docs/`.

---

# 3 Projektin dokumentit

Varsinaisen huoltokansion lisäksi projektissa ylläpidetään seuraavia dokumentteja.

| Dokumentti | Tarkoitus |
|------------|-----------|
| README.md | Projektin yleiskuvaus ja lukuohje |
| project.md | Projektin kuvaus |
| project_instructions.md | Tavoitteet, arkkitehtuuri ja työskentelyperiaatteet |
| instructions-field.md | Tiivistelmä työskentelyperiaatteista Instructions-kenttää varten |
| roadmap.md | Kehitysvaiheet ja tuleva työ |
| changelog.md | Projektitason muutoshistoria |

Näitä dokumentteja ei julkaista osana huoltokansiota.

---

# 4 Hakemistorakenne

```text
Huoltokansio/
│
├── docs/
│   ├── index.md
│   ├── 00-dokumentointiperiaatteet.md
│   ├── 01-perustiedot.md
│   ├── ...
│   ├── 12-yhteystiedot-ja-liitteet.md
│   ├── images/
│   └── stylesheets/
│       └── extra.css
│
├── attachments/
│
├── README.md
├── project.md
├── project_instructions.md
├── instructions-field.md
├── roadmap.md
├── changelog.md
├── requirements.txt
├── .gitignore
└── mkdocs.yml
```

Hakemistorakennetta muutetaan vain perustellusta syystä.

---

# 5 Teknologiat

| Teknologia | Tehtävä |
|------------|---------|
| Markdown | Sisällön ainoa lähdemuoto |
| MkDocs | Dokumentaation kokoaminen |
| Material for MkDocs | Ulkoasu ja navigaatio |
| GitHub | Versionhallinta |
| GitHub Pages | Julkaisualusta |

HTML-tiedostoja ei muokata käsin. Kaikki HTML generoidaan Markdown-tiedostoista.

---

# 6 Paikallinen käyttö

## 6.1 Ohjelmistoversiot

Sivusto on rakennettu ja testattu seuraavilla versioilla.

| Ohjelmisto | Versio |
|------------|--------|
| Python | 3.14.0 |
| pip | 26.1.2 |
| MkDocs | 1.6.1 |
| Material for MkDocs | 9.7.7 |

Kaikkien pakettien tarkat versiot on lukittu tiedostoon `requirements.txt`.

## 6.2 Ympäristön rakentaminen

Ohjelmistot asennetaan erilliseen virtuaaliympäristöön. Ympäristöä ei varmuuskopioida, koska se rakennetaan uudelleen tiedostosta `requirements.txt`.

```bash
python3 -m venv ~/.venvs/mkdocs
source ~/.venvs/mkdocs/bin/activate
pip install -r requirements.txt
```

## 6.3 Esikatselu

Ota ympäristö käyttöön ja käynnistä esikatselupalvelin.

```bash
source ~/.venvs/mkdocs/bin/activate
cd ~/Projects/poreallas
mkdocs serve
```

Sivusto on tämän jälkeen luettavissa osoitteessa `http://127.0.0.1:8000`.

Palvelin päivittää selaimen automaattisesti, kun tallennat Markdown-tiedoston.

Lopeta palvelin näppäinyhdistelmällä `Ctrl + C`.

## 6.4 Sivuston rakentaminen

Komento rakentaa sivuston kansioon `site` julkaisematta sitä.

```bash
mkdocs build
```

Kansiota `site` ei ylläpidetä eikä versionhallita.

---

# 7 Julkaisu

Huoltokansio julkaistaan GitHub Pagesissa.

Julkaisuketju on:

```text
Markdown → MkDocs → Material for MkDocs → GitHub Pages
```

Sivusto on julkaistu osoitteessa:

```text
https://jukkarouhe.github.io/poreallas/
```

## 7.1 Julkaisukomento

Julkaisu tehdään manuaalisesti. Ota ympäristö käyttöön, siirry projektikansioon ja aja komento.

```bash
mkdocs gh-deploy
```

Komento rakentaa sivuston, lähettää sen haaraan `gh-pages` ja julkaisee sen GitHub Pagesissa.

## 7.2 Julkaisujärjestys

Lähetä ensin lähdetiedostot ja julkaise vasta sen jälkeen.

```bash
git add .
git commit -m "Kuvaus muutoksesta"
git push
mkdocs gh-deploy
```

Muista julkaista erikseen. Pelkkä `git push` ei päivitä sivustoa.

## 7.3 Haarat

| Haara | Sisältö |
|-------|---------|
| `main` | Markdown-lähdetiedostot |
| `gh-pages` | Rakennettu HTML-sivusto |

Haaraa `gh-pages` ei muokata käsin. Komento `mkdocs gh-deploy` ylläpitää sitä automaattisesti.

---

# 8 Ylläpito

Ylläpidossa noudatetaan seuraavia periaatteita.

- Muokkaa vain Markdown-tiedostoja.
- Kirjoita sama tieto vain yhteen dokumenttiin.
- Kirjaa muutokset dokumentin omaan muutoshistoriaan.
- Kirjaa projektitason muutokset dokumenttiin `changelog.md`.
- Tallenna uudet kuvat hakemistoon `docs/images/`.

Tarkemmat säännöt on kuvattu dokumentissa [00-dokumentointiperiaatteet.md](docs/00-dokumentointiperiaatteet.md).

---

# 9 Varmuuskopiointi

Projektin ensisijainen varmuuskopio on GitHub-repositorio.

GitHub säilyttää lähdetiedostojen lisäksi koko muutoshistorian, joten aiempaan versioon voidaan aina palata.

| Kohde | Varmuuskopioidaan |
|-------|-------------------|
| Markdown-tiedostot | GitHub |
| Kuvat ja liitteet | GitHub |
| Virtuaaliympäristö | Ei, rakennetaan `requirements.txt`-tiedostosta |
| Kansio `site` | Ei, rakennetaan lähdetiedostoista |

Projektikansiota ei säilytetä pilvisynkronoidussa hakemistossa. Git ja pilvisynkronointi seuraavat samoja tiedostoja eri tahtiin, mikä voi vaurioittaa versiohistoriaa.

Halutessasi voit ottaa lisäkopion muualle. Kopioi tällöin vain lähdetiedostot ilman kansiota `.git`.

---

# 10 Käyttöoikeus

Repositorio on julkinen, koska GitHub Pages edellyttää sitä ilmaisella tilillä.

Huoltokansio on laadittu omaan käyttöön. Sitä ei ole tarkoitettu yleiseen jakeluun, eikä sen sisältöä ylläpidetä muiden käyttöä varten.

Koska sisältö on julkisesti luettavissa, huoltokansioon ei kirjata:

- henkilökohtaisia yhteystietoja
- osoitetietoja
- kiinteistön tunnistetietoja
- valokuvia, joista kiinteistö on tunnistettavissa

---

# Muutoshistoria

| Versio | Päivämäärä | Muutos | Tekijä |
|--------|------------|--------|--------|
| 1.0 | 2026-07-28 | Ensimmäinen hyväksytty versio | Jukka & Claude |
| 1.1 | 2026-07-28 | Lisätty dokumentti `instructions-field.md` lukuun 3 ja hakemistorakenteeseen. | Jukka & Claude |
| 1.2 | 2026-07-28 | Täydennetty luvut 6 ja 7 julkaisun jälkeen. Varmuuskopiointi (9) muutettu GitHubiin. Käyttöoikeus (10) päivitetty julkiseksi. | Jukka & Claude |
