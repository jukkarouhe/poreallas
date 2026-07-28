---
title: "README"
description: "Huoltokansio-projektin yleiskuvaus ja lukuohje."
document_id: "README"
version: "1.1"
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

Tämä osio täydennetään projektin vaiheessa 2, kun MkDocs on asennettu ja määritetty.

Osioon kirjataan tällöin:

- vaaditut ohjelmistoversiot
- asennuskomennot
- paikallisen esikatselun käynnistäminen
- sivuston rakentaminen

---

# 7 Julkaisu

Huoltokansio julkaistaan GitHub Pagesissa.

Julkaisuketju on:

```text
Markdown → MkDocs → Material for MkDocs → GitHub Pages
```

Julkaisuosoite täydennetään, kun sivusto on julkaistu.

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

Projektin ensisijainen varmuuskopio sijaitsee OneDrivessa.

GitHub toimii versionhallinnan ja julkaisemisen välineenä. Se ei korvaa erillistä varmuuskopiota.

---

# 10 Käyttöoikeus

Tämä on yksityinen dokumentaatioprojekti.

Sisältöä ei ole tarkoitettu yleiseen jakeluun ilman omistajan lupaa.

---

# Muutoshistoria

| Versio | Päivämäärä | Muutos | Tekijä |
|--------|------------|--------|--------|
| 1.0 | 2026-07-28 | Ensimmäinen hyväksytty versio | Jukka & Claude |
| 1.1 | 2026-07-28 | Lisätty dokumentti `instructions-field.md` lukuun 3 ja hakemistorakenteeseen. | Jukka & Claude |
