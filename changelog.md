---
title: "Changelog"
description: "Huoltokansio-projektin projektitason muutoshistoria."
document_id: "CHANGELOG"
version: "1.0"
status: "Approved"
author: "Jukka & Claude"
category: "Project Documentation"
last_updated: "2026-07-28"
---

# Changelog

> Tämä dokumentti sisältää Huoltokansio-projektin projektitason muutoshistorian.
>
> Yksittäisten dokumenttien sisältömuutokset kirjataan kunkin dokumentin omaan muutoshistoriaan.

---

# 1 Dokumentin tarkoitus

Tämän dokumentin tarkoitus on:

- kertoa, mitä projektissa on tehty ja milloin
- säilyttää tieto tehtyjen ratkaisujen perusteluista
- helpottaa projektin tilan selvittämistä myöhemmin

Tähän dokumenttiin ei kirjata tulevia tehtäviä. Ne kirjataan dokumenttiin `roadmap.md`.

---

# 2 Kirjausperiaatteet

Noudata seuraavia periaatteita.

- Kirjaa uusin merkintä ylimmäksi.
- Kirjaa vain projektitason muutokset.
- Kirjaa yksi muutos yhdelle riville.
- Käytä päivämäärämuotoa `YYYY-MM-DD`.
- Älä muuta aiempia merkintöjä.

Projektitason muutoksia ovat esimerkiksi:

- uuden dokumentin lisääminen
- dokumentin poistaminen
- tiedoston uudelleennimeäminen
- rakenteellinen muutos
- ohjelmiston käyttöönotto
- julkaisuun liittyvä muutos

Dokumentin sisällön korjaaminen kirjataan vain kyseisen dokumentin omaan muutoshistoriaan.

---

# 3 Merkintöjen rakenne

Merkinnät ryhmitellään päivämäärän mukaan.

Jokaisessa taulukossa käytetään samoja sarakkeita.

| Sarake | Tarkoitus |
|--------|-----------|
| Tyyppi | Muutoksen laji |
| Kohde | Mitä tiedostoa tai asiaa muutos koskee |
| Muutos | Mitä tehtiin |

Käytettävät tyypit ovat seuraavat.

| Tyyppi | Tarkoitus |
|--------|-----------|
| Lisäys | Uusi tiedosto tai sisältö |
| Muutos | Olemassa olevan asian muuttaminen |
| Korjaus | Virheen korjaaminen |
| Poisto | Tiedoston tai sisällön poistaminen |

---

# 4 Muutokset

## 2026-07-28

| Tyyppi | Kohde | Muutos |
|--------|-------|--------|
| Muutos | README, project, project_instructions, roadmap, 12 | Varmuuskopiointi, näkyvyys, hakemistorakenne ja julkaisutiedot päivitetty julkaisun jälkeen. |
| Lisäys | Projekti | Sivusto julkaistu osoitteessa `https://jukkarouhe.github.io/poreallas/`. Julkaisutapa on manuaalinen komennolla `mkdocs gh-deploy`. |
| Lisäys | Projekti | GitHub Pages otettu käyttöön haarasta `gh-pages`. |
| Lisäys | Projekti | Repositorio `jukkarouhe/poreallas` luotu julkisena. Ensimmäinen lähetys tehty. |
| Lisäys | .gitignore | Tiedosto laadittu. Kansio `site` ja `.DS_Store` rajattu versionhallinnan ulkopuolelle. |
| Lisäys | Projekti | Versionhallinta otettu käyttöön. Projektikansio siirretty OneDrivesta polkuun `~/Projects/poreallas`. |
| Lisäys | requirements.txt | Ohjelmistoversiot lukittu tiedostoon. |
| Lisäys | mkdocs.yml, docs/index.md | Sivuston asetukset ja etusivu laadittu. |
| Lisäys | Projekti | MkDocs 1.6.1 ja Material for MkDocs 9.7.7 asennettu virtuaaliympäristöön `~/.venvs/mkdocs`. |
| Muutos | README.md, project_instructions.md | Lisätty maininta dokumentista `instructions-field.md`. |
| Korjaus | project_mini_instructions.md | Tiedosto nimetty uudelleen `instructions-field.md`. Lisätty YAML-lohko ja roolin kuvaus. |
| Lisäys | changelog.md | Dokumentti laadittu ja hyväksytty versioksi 1.0. |
| Lisäys | project.md | Dokumentti laadittu ja hyväksytty versioksi 1.0. |
| Korjaus | 00–12 | Päiväys `2026-08-06` korjattu arvoon `2026-07-28`. Alkuperäinen päiväys oli tulevaisuudessa. |
| Muutos | 00 | Status `Hyväksytty` yhdenmukaistettu arvoon `Approved`. |
| Muutos | 01–12 | Status `Draft` muutettu arvoon `Approved` sisällöllisen tarkistuksen jälkeen. |
| Lisäys | roadmap.md | Dokumentti laadittu ja hyväksytty versioksi 1.0. |
| Korjaus | 07-talvikäyttö.md | Tiedosto nimetty uudelleen `07-talvikaytto.md`. Ääkköset eivät ole sallittuja tiedostonimissä. |
| Korjaus | 00-dokumentointiperiaatteet_v1_0.md | Tiedosto nimetty uudelleen `00-dokumentointiperiaatteet.md`. Versionumeroa ei käytetä tiedostonimessä. |
| Korjaus | 00, 01 | YAML-lohko siirretty tiedoston ensimmäiseksi riviksi. MkDocs ei tunnista metatietoja muualta. |
| Lisäys | README.md | Dokumentti laadittu ja hyväksytty versioksi 1.0. |

## 2026-07-27

| Tyyppi | Kohde | Muutos |
|--------|-------|--------|
| Lisäys | project_instructions.md | Dokumentti laadittu ja hyväksytty versioksi 1.0. |

## 2026-07-23

| Tyyppi | Kohde | Muutos |
|--------|-------|--------|
| Lisäys | 00–12 | Huoltokansion dokumenttien ensimmäiset versiot laadittu. |
| Lisäys | Projekti | Projekti aloitettu. |

> **Huomautus**
>
> Dokumenttien 00–12 laatiminen jakautui usealle päivälle. Yksittäisten dokumenttien valmistumispäiviä ei kirjattu, joten ne on merkitty projektin aloituspäivälle.

---

# 5 Dokumentin ylläpito

Lisää uusi merkintä aina, kun projektissa tehdään projektitason muutos.

Lisää uusi päivämääräotsikko luvun 4 alkuun ja kirjaa muutokset sen alle.

Älä muokkaa aiempia merkintöjä. Jos aiempi merkintä on virheellinen, kirjaa korjaus uutena merkintänä.

---

# Muutoshistoria

| Versio | Päivämäärä | Muutos | Tekijä |
|--------|------------|--------|--------|
| 1.0 | 2026-07-28 | Ensimmäinen hyväksytty versio | Jukka & Claude |
