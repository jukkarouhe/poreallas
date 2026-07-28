---
title: "Roadmap"
description: "Huoltokansio-projektin vaiheet, tehtävät ja etenemisen seuranta."
document_id: "ROADMAP"
version: "1.0"
status: "Approved"
author: "Jukka & Claude"
category: "Project Documentation"
last_updated: "2026-07-28"
---

# Roadmap

> Tämä dokumentti kuvaa Huoltokansio-projektin vaiheet ja niihin kuuluvat tehtävät.
>
> Vaiheiden sisältö ja tavoitteet on määritelty dokumentissa [project_instructions.md](project_instructions.md). Tämä dokumentti seuraa niiden toteutumista.

---

# 1 Dokumentin tarkoitus

Tämän dokumentin tarkoitus on:

- jakaa projekti hallittaviin tehtäviin
- osoittaa, missä vaiheessa projekti on
- osoittaa, mikä tehtävä on seuraavana
- rajata työ selkeästi

Tähän dokumenttiin ei kirjata tehtyjä muutoksia. Ne kirjataan dokumenttiin `changelog.md`.

---

# 2 Tehtävien tilamerkinnät

Kaikissa tämän dokumentin taulukoissa käytetään samoja tilamerkintöjä.

| Merkintä | Tarkoitus |
|----------|-----------|
| Valmis | Tehtävä on tehty ja hyväksytty. |
| Kesken | Tehtävä on aloitettu. |
| Avoin | Tehtävää ei ole aloitettu. |

---

# 3 Vaiheiden yleiskuva

| Vaihe | Sisältö | Tila |
|-------|---------|------|
| 1 | Sisällön suunnittelu ja dokumentointi | Valmis |
| 2 | Dokumentaatioympäristön rakentaminen | Kesken |
| 3 | Jatkuva ylläpito | Avoin |

Vaiheet tehdään järjestyksessä. Vaihetta 2 ei aloiteta ennen kuin vaihe 1 on hyväksytty.

---

# 4 Vaihe 1 – Sisältö

Vaiheen tavoite on saada huoltokansion sisältö ja projektin perusdokumentit valmiiksi Markdown-muodossa.

## 4.1 Huoltokansion dokumentit

| Tehtävä | Tila |
|---------|------|
| Dokumentointistandardin laatiminen | Valmis |
| Dokumenttien 01–12 ensimmäiset versiot | Valmis |
| YAML-lohkojen sijainnin korjaus | Valmis |
| Tiedostonimien yhdenmukaistaminen | Valmis |
| Dokumenttien sisällöllinen tarkistus | Valmis |
| Dokumenttien statuksen nostaminen hyväksytyksi | Valmis |

## 4.2 Projektin dokumentit

| Tehtävä | Tila |
|---------|------|
| project_instructions.md | Valmis |
| README.md | Valmis |
| roadmap.md | Valmis |
| project.md | Valmis |
| changelog.md | Valmis |

## 4.3 Vaiheen 1 hyväksymiskriteerit

Vaihe 1 on valmis, kun:

- kaikki huoltokansion dokumentit ovat luettavissa ja sisällöllisesti tarkistettuja
- kaikki projektin dokumentit on kirjoitettu
- tiedostonimet noudattavat dokumentointistandardia
- jokainen dokumentti alkaa YAML-lohkolla

---

# 5 Vaihe 2 – Dokumentaatioympäristö

Vaiheen tavoite on saada huoltokansio julkaistua GitHub Pagesissa.

Tämä vaihe sisältää ohjelmistojen asennuksia. Jokainen asennusvaihe käydään läpi erikseen ja hyväksytään ennen seuraavaan siirtymistä.

## 5.1 Työaseman valmistelu

| Tehtävä | Tila |
|---------|------|
| Pythonin asennuksen tarkistaminen | Avoin |
| MkDocsin asennus | Avoin |
| Material for MkDocs -teeman asennus | Avoin |
| Asennettujen versioiden kirjaaminen | Avoin |

MkDocs edellyttää Pythonia. Asennetut versionumerot kirjataan dokumenttiin `README.md`, kun asennus on tehty ja testattu.

## 5.2 Sivuston rakenne

| Tehtävä | Tila |
|---------|------|
| Hakemistorakenteen luominen | Avoin |
| Dokumenttien siirto hakemistoon `docs/` | Avoin |
| Tiedoston `mkdocs.yml` laatiminen | Avoin |
| Etusivun `index.md` laatiminen | Avoin |
| Navigaation määrittely | Avoin |
| Paikallisen esikatselun testaus | Avoin |

## 5.3 Ulkoasu ja toiminnot

| Tehtävä | Tila |
|---------|------|
| Teeman perusasetukset | Avoin |
| Hakutoiminnon käyttöönotto | Avoin |
| Tyylitiedoston `extra.css` laatiminen | Avoin |
| Kuvien lisääminen dokumentteihin | Avoin |

## 5.4 Versionhallinta ja julkaisu

| Tehtävä | Tila |
|---------|------|
| Gitin asennus | Avoin |
| GitHub-tilin valmistelu | Avoin |
| Repositorion luominen | Avoin |
| Tiedoston `.gitignore` laatiminen | Avoin |
| Ensimmäinen julkaisu GitHubiin | Avoin |
| GitHub Pagesin käyttöönotto | Avoin |
| Julkaisuosoitteen kirjaaminen README:hen | Avoin |

## 5.5 Vaiheen 2 hyväksymiskriteerit

Vaihe 2 on valmis, kun:

- sivusto rakentuu virheittä paikallisesti
- sivusto on julkaistu GitHub Pagesissa
- navigaatio toimii
- haku toimii
- julkaisu onnistuu ilman HTML-tiedostojen käsin muokkaamista

---

# 6 Vaihe 3 – Jatkuva ylläpito

Vaihe 3 alkaa, kun sivusto on julkaistu. Se jatkuu koko porealtaan käyttöiän ajan.

Vaiheeseen kuuluvat esimerkiksi seuraavat toistuvat tehtävät.

| Tehtävä | Toistuvuus |
|---------|------------|
| Huoltolokin merkinnät | Huoltotapahtumien mukaan |
| Valokuvien lisääminen | Tarpeen mukaan |
| Teknisten tietojen täydentäminen | Kun tiedot varmistuvat |
| Yhteystietojen päivitys | Kun tiedot muuttuvat |
| Varmuuskopioinnin tarkistus | Vuosittain |
| Ohjelmistoversioiden päivitys | Vuosittain |

Vaiheella 3 ei ole päättymispäivää eikä hyväksymiskriteerejä.

---

# 7 Täydennettävät tiedot

Huoltokansiossa on kohtia, jotka on merkitty täydennettäviksi. Ne täydennetään, kun tieto on varmennettavissa altaasta tai valmistajan dokumentaatiosta.

| Kohde | Dokumentti |
|-------|------------|
| Tyyppikilven tiedot | 11-tekniset-tiedot.md |
| Sähköliitännän tiedot | 11-tekniset-tiedot.md |
| Pumppujen tiedot | 11-tekniset-tiedot.md |
| Mitat ja vesitilavuus | 11-tekniset-tiedot.md |
| Varaosien tuotenumerot | 11-tekniset-tiedot.md |
| Käytettävät tuotemerkit | 10-kemikaalit.md |
| Huolto- ja yhteystiedot | 12-yhteystiedot-ja-liitteet.md |

Näitä tietoja ei arvioida eikä täydennetä muistista.

---

# 8 Avoimet päätökset

Seuraavat asiat on päätettävä ennen vaihetta 2.

| Päätös | Vaikutus |
|--------|----------|
| GitHub-repositorion nimi | Julkaisuosoite |
| Repositorion näkyvyys | Yksityinen vai julkinen |
| Julkaisutapa | Manuaalinen vai automaattinen |
| Kuvien lisäysjärjestys | Työn laajuus vaiheessa 2 |

---

# 9 Rajaukset

Tähän projektiin ei kuulu:

- porealtaan valmistajan käyttöohjeen korvaaminen
- huoltokansion kääntäminen muille kielille
- dynaaminen verkkosovellus
- huoltolokin automatisointi
- integraatiot altaan etäohjaukseen

Rajauksia voidaan muuttaa, mutta muutos kirjataan tähän dokumenttiin.

---

# 10 Dokumentin ylläpito

Päivitä tätä dokumenttia, kun:

- tehtävän tila muuttuu
- uusi tehtävä lisätään
- avoin päätös ratkaistaan
- rajaus muuttuu

Älä kirjaa tähän dokumenttiin tehtyjen muutosten historiaa. Käytä siihen dokumenttia `changelog.md`.

## 10.1 Poikkeus versiointiin

Tämä dokumentti on seurantadokumentti. Tehtävien tilat muuttuvat jatkuvasti.

Tehtävän tilan muuttamista ei versioida eikä kirjata muutoshistoriaan. Versionumero nostetaan vain, jos dokumentin rakenne tai tehtäväluettelo muuttuu.

Tämä on tietoinen poikkeus dokumentointistandardista.

---

# Muutoshistoria

| Versio | Päivämäärä | Muutos | Tekijä |
|--------|------------|--------|--------|
| 1.0 | 2026-07-28 | Ensimmäinen hyväksytty versio | Jukka & Claude |
