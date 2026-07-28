---
title: "00 – Dokumentointiperiaatteet"
description: "Porealtaan huoltokansion dokumentointistandardi."
document_id: "00"
version: "1.0"
status: "Approved"
author: "Jukka & ChatGPT"
category: "Huoltokansio"
last_updated: "2026-07-28"
---

# 00 – Dokumentointiperiaatteet

> Tämä dokumentti määrittelee koko huoltokansion dokumentointisäännöt.
>
> Kaikki huoltokansion dokumentit noudattavat tässä dokumentissa kuvattuja periaatteita.

---

# 1 Dokumentin tarkoitus

Tämän dokumentin tarkoitus on yhdenmukaistaa koko huoltokansion rakenne, kirjoitustapa ja ylläpitokäytännöt.

Kaikki huoltokansion dokumentit noudattavat tässä määriteltyjä sääntöjä. Näitä sääntöjä ei toisteta muissa dokumenteissa.

---

# 2 Dokumentointifilosofia

Huoltokansion tavoitteena on olla:

- teknisesti täsmällinen
- helposti luettava
- nopeasti käytettävä
- helposti ylläpidettävä
- laajennettavissa tulevaisuudessa

Huoltokansio on ensisijaisesti sähköinen dokumentaatio.

---

# 3 Dokumentoinnin tärkeimmät periaatteet

## 3.1 Yksi tieto yhdessä paikassa

Jokainen tieto kirjoitetaan vain yhteen dokumenttiin.

Muut dokumentit viittaavat oikeaan dokumenttiin sen sijaan, että sama sisältö kirjoitettaisiin uudelleen.

### Esimerkki

Oikein:

- 04 – Vedenhoito sisältää pH-arvojen tavoitealueet.
- 03 – Viikoittainen huolto viittaa dokumenttiin 04.

Väärin:

- pH-arvot kirjoitetaan sekä dokumenttiin 03 että dokumenttiin 04.

---

## 3.2 Yksi dokumentti – yksi päätarkoitus

Jokaisella dokumentilla on yksi selkeä tehtävä.

Dokumenttiin ei lisätä sisältöä, joka kuuluu toiseen dokumenttiin.

### Esimerkki

| Dokumentti | Sisältö |
|------------|---------|
| 01 | Porealtaan perustiedot |
| 04 | Vedenhoito |
| 05 | Suodattimen huolto |

Dokumenttien vastuut eivät saa mennä päällekkäin.

---

## 3.3 Kirjoita aktiivimuodossa

Kirjoita aina aktiivimuodossa.

Kerro lukijalle selkeästi mitä hänen tulee tehdä.

### Oikein

- Tyhjennä allas.
- Irrota suodatin.
- Huuhtele suodatin huolellisesti.
- Asenna suodatin takaisin.

### Väärin

- Allas tyhjennetään.
- Suodatin irrotetaan.
- Suodatin huuhdellaan.
- Suodatin asennetaan takaisin.

Aktiivimuotoinen teksti on yksiselitteistä ja nopeampaa lukea.

---

## 3.4 Käytä mahdollisimman lyhyitä lauseita

Yksi lause sisältää yhden ajatuksen.

Pitkiä virkkeitä vältetään.

### Oikein

> Huuhtele suodatin puhtaalla vedellä.

### Väärin

> Suodatin kannattaa huuhdella huolellisesti puhtaalla vedellä, jotta siihen mahdollisesti jääneet epäpuhtaudet poistuvat mahdollisimman tehokkaasti.

---

## 3.5 Käytä taulukoita aina kun mahdollista

Pysyvät tiedot esitetään taulukkoina.

Taulukot ovat nopeampia lukea kuin pitkä leipäteksti.

### Esimerkki

| Ominaisuus | Arvo |
|------------|-------|
| Malli | Atlantic SR-809C |
| Käyttö | Ulkokäyttö |
| Kapasiteetti | 5 henkilöä |

---

## 3.6 Käytä vaiheittaista numerointia

Työvaiheet numeroidaan.

Esimerkki:

1. Katkaise virta.
2. Avaa kansi.
3. Irrota suodatin.
4. Puhdista suodatin.
5. Asenna suodatin takaisin.

Lukijan tulee pystyä seuraamaan työvaiheita ilman tulkintaa.

---

## 3.7 Käytä huomautuksia tarkoituksenmukaisesti

Huomautuksia käytetään vain silloin, kun niillä on todellista lisäarvoa.

Esimerkki:

> **Huomautus**
>
> Käytä aina tyyppikilven tietoja varaosia tilattaessa.

Huomautuksia ei käytetä tavallisen tekstin korvikkeena.

---

## 3.8 Käytä yhdenmukaisia otsikoita

Kaikki huoltokansion dokumentit käyttävät samaa otsikkohierarkiaa.

Otsikkotasot:

```text
# Dokumentin nimi

## Pääotsikko

### Alaotsikko

#### Tarvittaessa tarkennus
```

Otsikkotasoja ei hypätä yli.

Esimerkiksi:

Oikein

```
#
##
###
```

Väärin

```
#
###
```

---

## 3.9 Käytä johdonmukaisia termejä

Samaa asiaa kutsutaan koko huoltokansiossa samalla nimellä.

Esimerkkejä

| Käytettävä termi | Vältettävä termi |
|------------------|------------------|
| Poreallas | Spa |
| Suodatin | Patruuna (yleisnimenä) |
| Suodatinpesä | Suodatinkotelo |
| Ohjauspaneeli | Näyttö |
| Aktiivihappi | Happitabletit (yleisnimenä) |

Tuotenimet voidaan mainita tarvittaessa, mutta yleisohjeissa käytetään teknistä nimitystä.

---

## 3.10 Käytä SI-yksiköitä

Kaikki suureet ilmoitetaan SI-järjestelmän mukaisesti.

| Suure | Yksikkö |
|--------|----------|
| Lämpötila | °C |
| Tilavuus | l |
| Massa | g |
| Aika | min, h |
| Pituus | mm |

Esimerkki

Oikein

- 38 °C
- 15 min
- 200 g

Väärin

- 38 astetta
- vartti
- noin kourallinen

---

## 3.11 Käytä täsmällisiä ilmaisuja

Vältä epämääräisiä sanoja.

Esimerkkejä

| Vältä | Käytä |
|--------|--------|
| tarvittaessa | vain jos... |
| melko usein | kerran viikossa |
| riittävästi | valmistajan ohjeen mukaisesti |
| sopiva määrä | ilmoita määrä |

Ohjeiden tulee olla yksiselitteisiä.

---

# 4 Dokumenttien rakenne

Kaikki huoltokansion dokumentit noudattavat samaa perusrakennetta.

1. YAML Front Matter
2. Dokumentin nimi
3. Tarkoitus
4. Varsinainen sisältö
5. Tarvittavat viittaukset muihin dokumentteihin
6. Muutoshistoria

Dokumenttirakennetta ei muuteta yksittäisissä dokumenteissa ilman perusteltua syytä.

---

# 5 YAML Front Matter

Jokaisen dokumentin alussa käytetään yhtenäistä YAML-metatietoa.

Esimerkki

```yaml
---
title: "01 – Porealtaan perustiedot"
description: "Porealtaan pysyvät perustiedot."
document_id: "01"
version: "1.0"
status: "Approved"
author: "Jukka & ChatGPT"
category: "Huoltokansio"
last_updated: "2026-08-06"
---
```

Kenttien merkitys

| Kenttä | Tarkoitus |
|---------|-----------|
| title | Dokumentin nimi |
| description | Lyhyt kuvaus |
| document_id | Dokumentin tunnus |
| version | Versionumero |
| status | Dokumentin tila |
| author | Laatijat |
| category | Dokumenttiluokka |
| last_updated | Viimeisin päivitys |

Näitä kenttiä käytetään myöhemmin HTML-version metatietoina.

---

# 6 Tiedostojen nimeäminen

Markdown-tiedostojen nimet kirjoitetaan ASCII-merkeillä.

Säännöt

- pienet kirjaimet
- ei ääkkösiä
- sanat erotetaan yhdysmerkillä
- dokumenttinumero alussa

Esimerkkejä

```
01-perustiedot.md

02-kayttoonotto.md

03-viikoittainen-huolto.md
```

Sama sääntö koskee HTML-tiedostoja.

---

# 7 Kuvien nimeäminen

Kuvien nimet kirjoitetaan pienillä kirjaimilla.

Esimerkkejä

```
ohjauspaneeli.jpg

suodatinpesa.jpg

suodatinpesa-pohja.jpg

tyyppikilpi.jpg
```

Kuvien nimissä ei käytetä välilyöntejä eikä ääkkösiä.

Kuvat tallennetaan hakemistoon

```
docs/images/
```

---

# 8 Kuvien käyttö

Kuva sijoitetaan aina mahdollisimman lähelle siihen liittyvää tekstiä.

Jokaisella kuvalla on

- vaihtoehtoinen teksti
- kuvateksti
- juokseva numerointi

Esimerkki

```markdown
![Suodatinpesä](images/suodatinpesa.jpg)

*Kuva 3. Suodatinpesä.*
```

Pelkkää kuvaa ilman kuvatekstiä ei käytetä.

---

# 9 Sisäiset linkit

Huoltokansion dokumentit muodostavat yhtenäisen kokonaisuuden.

Kun ohje viittaa toiseen dokumenttiin, käytä suhteellista linkkiä.

Esimerkki

```markdown
Lisätiedot löytyvät dokumentista
[04 – Vedenhoito](04-vedenhoito.md).
```

Älä kopioi sisältöä dokumentista toiseen.

---

# 10 Taulukot

Taulukot ovat ensisijainen tapa esittää pysyviä tietoja.

Käytä aina samaa rakennetta.

Esimerkki

| Ominaisuus | Arvo |
|------------|------|
| Malli | Atlantic SR-809C |
| Käyttö | Ulkokäyttö |
| Kapasiteetti | 5 henkilöä |

Säännöt

- ensimmäinen sarake kuvaa ominaisuuden
- toinen sarake sisältää arvon
- käytä mahdollisimman vähän sarakkeita
- vältä pitkiä tekstikappaleita taulukoissa

---

# 11 Huomautukset, varoitukset ja vinkit

Käytä korostuksia harkiten.

Niiden tarkoitus on kiinnittää lukijan huomio tärkeisiin asioihin.

## Huomautus

Käytetään lisätietoon.

**Esimerkki**

> **Huomautus**
>
> Käytä aina tyyppikilven tietoja varaosia tilattaessa.

---

## Varoitus

Käytetään turvallisuuteen liittyvissä tilanteissa.

**Esimerkki**

> **Varoitus**
>
> Katkaise aina porealtaan sähkönsyöttö ennen huoltopaneelin avaamista.

---

## Vinkki

Käytetään työn helpottamiseen.

**Esimerkki**

> **Vinkki**
>
> Käytä kahta suodatinta vuorotellen. Näin puhdistettu suodatin voidaan asentaa heti takaisin altaaseen.

---

# 12 Kuvat

Jokaisella kuvalla tulee olla:

- vaihtoehtoinen teksti
- kuvateksti
- looginen sijoitus tekstin yhteyteen

Kuvia ei sijoiteta irrallisiksi liitteiksi, ellei siihen ole erityistä syytä.

Kuvatekstin rakenne

```text
Kuva 5. Suodatinpesä.
```

---

# 13 Muutoshistoria

Jokaisen dokumentin lopussa ylläpidetään muutoshistoriaa.

Esimerkki

| Versio | Päivämäärä | Muutos |
|---------|------------|---------|
| 1.0 | 2026-08-06 | Ensimmäinen julkaisu |
| 1.1 | 2026-09-10 | Lisätty kuva huoltopaneelista |

Muutoshistoria kuvaa vain dokumenttiin tehdyt muutokset.

---

# 14 HTML-julkaisu

Markdown on huoltokansion ensisijainen lähdemuoto.

HTML muodostetaan Markdown-tiedostoista.

HTML-versiota ei ylläpidetä käsin.

Ulkoasu määritellään CSS-tyylitiedostossa.

---

# 15 Projektin hakemistorakenne

```text
Poreallas/
│
├── mkdocs.yml
│
├── docs/
│   ├── index.md
│   ├── 00-dokumentointiperiaatteet.md
│   ├── 01-perustiedot.md
│   ├── 02-kayttoonotto.md
│   ├── 03-viikoittainen-huolto.md
│   ├── 04-vedenhoito.md
│   ├── 05-suodattimen-huolto.md
│   ├── 06-vedenvaihto.md
│   ├── 07-talvikaytto.md
│   ├── 08-vianetsinta.md
│   ├── 09-huoltoloki.md
│   ├── 10-kemikaalit.md
│   ├── 11-tekniset-tiedot.md
│   ├── 12-liitteet.md
│   ├── images/
│   └── stylesheets/
│       └── extra.css
```

Tätä rakennetta käytetään koko projektin ajan.

---

# 16 Ylläpitoperiaatteet

Huoltokansiota ylläpidetään seuraavien periaatteiden mukaisesti:

- Markdown on ainoa ylläpidettävä lähde.
- HTML muodostetaan Markdown-tiedostoista.
- CSS määrittää ulkoasun.
- Sama tieto esiintyy vain yhdessä dokumentissa.
- Kaikki muutokset kirjataan muutoshistoriaan.
- Uudet kuvat lisätään `docs/images/`-hakemistoon.
- Dokumentit säilytetään versionhallintaan soveltuvassa muodossa.

---

# Muutoshistoria

| Versio | Päivämäärä | Muutos |
|---------|------------|---------|
| 1.0 | 2026-07-28 | Ensimmäinen julkaisu |

