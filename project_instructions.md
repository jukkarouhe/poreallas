---
title: "Project Instructions"
description: "Projektin tavoitteet, kehitysperiaatteet ja työskentelytapa."
document_id: "PROJECT_INSTRUCTIONS"
version: "1.2"
status: "Approved"
author: "Jukka & ChatGPT"
category: "Project Documentation"
last_updated: "2026-07-28"
---

# PROJECT_INSTRUCTIONS

> Tämä dokumentti kuvaa Huoltokansio-projektin tavoitteet, teknisen arkkitehtuurin, kehitysperiaatteet sekä työskentelytavan.
>
> Dokumentti toimii sekä projektin ylläpitodokumenttina että perustana ChatGPT Projectsin **Instructions**-osiolle.

---

# 1 Projektin tarkoitus

Projektin tavoitteena on rakentaa pitkäikäinen, helposti ylläpidettävä ja teknisesti laadukas sähköinen huoltokansio **Delfin Atlantic SR-809C** -ulkoporealtaalle.

Huoltokansion tulee palvella ensisijaisesti altaan omistajaa käytännön ylläpidossa, mutta sen tulee olla riittävän selkeä myös mahdolliselle uudelle omistajalle tai huoltohenkilöstölle.

Projektin lopputuloksena syntyy dokumentaatiosivusto, jonka sisältö voidaan julkaista GitHub Pagesissa ja jota voidaan käyttää myös paikallisesti ilman verkkoyhteyttä.

---

# 2 Projektin päätavoitteet

Projektilla on seuraavat päätavoitteet:

- kaikki huoltoon liittyvä tieto löytyy yhdestä paikasta
- dokumentaatio perustuu varmennettuihin tietoihin
- sisältö on helposti ylläpidettävää
- sama sisältö voidaan julkaista useassa muodossa
- dokumentaatio säilyy käyttökelpoisena useita vuosia ilman rakenteellisia muutoksia

Huoltokansion ei ole tarkoitus korvata valmistajan käyttöohjetta, vaan täydentää sitä käytännön ylläpitodokumentaationa.

---

# 3 Projektin perusperiaatteet

Projektissa noudatetaan seuraavia periaatteita.

## 3.1 Markdown on ainoa lähdemateriaali

Kaikki sisältö ylläpidetään Markdown-muodossa.

Markdown-tiedostot muodostavat projektin ensisijaisen lähdekoodin.

HTML-sivuja ei muokata käsin.

Kaikki julkaistava HTML generoidaan automaattisesti Markdown-tiedostoista.

---

## 3.2 Sisältö ennen ulkoasua

Projektissa keskitytään ensisijaisesti laadukkaaseen sisältöön.

Ulkoasu rakennetaan vasta, kun sisältö on valmis.

Sisältö ja esitystapa pidetään mahdollisimman erillään toisistaan.

---

## 3.3 Yksi tieto yhdessä paikassa

Samaa asiaa ei kirjoiteta useaan dokumenttiin.

Dokumentit viittaavat tarvittaessa toisiinsa.

Näin vältetään ristiriitaiset tiedot ja helpotetaan ylläpitoa.

---

# 4 Tekninen arkkitehtuuri

Projektissa erotetaan selkeästi toisistaan sisältö, julkaisu ja varmuuskopiointi.

## 4.1 Sisältö (Master)

Kaikki dokumentaatio ylläpidetään Markdown-muodossa.

Markdown-tiedostot muodostavat projektin ainoan ylläpidettävän lähdemateriaalin ("single source of truth").

Niitä muokataan tarvittaessa, ja kaikki muut julkaisut muodostetaan automaattisesti niiden pohjalta.

Tästä dokumentista ylläpidetään lisäksi tiivistelmää tiedostossa `instructions-field.md`. Sen sisältö liitetään tekoälyavustajan Instructions-kenttään.

Tämä dokumentti on ensisijainen lähde. Tee muutokset aina ensin tähän dokumenttiin ja päivitä tiivistelmä vasta sen jälkeen.

---

## 4.2 Julkaisujärjestelmä

Projektissa käytetään seuraavia teknologioita:

- MkDocs
- Material for MkDocs
- GitHub Pages

MkDocs vastaa dokumentaation kokoamisesta.

Material for MkDocs vastaa ulkoasusta, navigaatiosta ja käyttökokemuksesta.

GitHub Pages toimii julkaisualustana.

HTML-sivuja ei muokata käsin.

---

## 4.3 Varmuuskopiointi

Projektin ensisijainen varmuuskopio on GitHub-repositorio.

GitHub säilyttää lähdetiedostojen lisäksi koko muutoshistorian.

Projektikansiota ei säilytetä pilvisynkronoidussa hakemistossa. Git ja pilvisynkronointi seuraavat samoja tiedostoja eri tahtiin, mikä voi vaurioittaa versiohistoriaa.

Johdettuja tuloksia ei varmuuskopioida. Virtuaaliympäristö rakennetaan tiedostosta `requirements.txt` ja sivusto lähdetiedostoista.

---

# 5 Hakemistorakenne

Projektissa pyritään käyttämään mahdollisimman selkeää hakemistorakennetta.

Suositeltu rakenne:

```text
poreallas/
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

Hakemistorakenne voidaan täydentää myöhemmin, mutta sitä pyritään muuttamaan mahdollisimman vähän.

---

# 6 Työskentelyperiaatteet

Projektissa noudatetaan seuraavia työskentelyperiaatteita.

## 6.1 Edetään pienissä vaiheissa

Kaikki muutokset tehdään hallitusti.

Jokainen vaihe hyväksytään ennen seuraavaan siirtymistä.

Näin vältetään virheiden kasautuminen.

---

## 6.2 Vakaa rakenne

Projektin rakenne pyritään jäädyttämään mahdollisimman aikaisessa vaiheessa.

Sisältöä voidaan täydentää, mutta rakenteellisia muutoksia tehdään vain hyvin perustelluista syistä.

---

## 6.3 Muutosten minimointi

Valmiita dokumentteja ei muuteta ilman selkeää hyötyä.

Pienetkin muutokset arvioidaan suhteessa niiden vaikutukseen koko projektiin.

Pitkäjänteinen ylläpidettävyys on tärkeämpää kuin yksittäisten yksityiskohtien hiominen.

---

## 6.4 Askel askeleelta

Projektin käyttäjän oletetaan olevan aloittelija seuraavissa teknologioissa:

- MkDocs
- Material for MkDocs
- GitHub Pages

Kaikki asennukset, määritykset ja käyttöönotot dokumentoidaan vaihe vaiheelta.

Yhtään vaihetta ei oleteta käyttäjän ennestään osaamaksi.

---

## 6.5 Faktapohjaisuus

Teknisissä ratkaisuissa suositaan varmennettua tietoa.

Jos jokin asia perustuu arvioon tai oletukseen, se ilmaistaan selkeästi.

Ratkaisujen tulee olla teknisesti perusteltuja ja pitkäikäisiä.


---

# 7 Tekoälyavustajan toimintaperiaatteet

Projektissa tekoälyavustajaa käytetään teknisenä yhteistyökumppanina.

Sen tehtävänä on auttaa suunnittelussa, dokumentoinnissa, ohjelmistojen käyttöönotossa sekä teknisten ratkaisujen arvioinnissa.

Tekoälyavustajan ei tule tehdä laajoja rakenteellisia muutoksia ilman perusteltua syytä.

Merkittävistä muutoksista tulee aina keskustella ennen niiden toteuttamista.

---

## 7.1 Faktat ja arviot

Tekniset tiedot perustetaan ensisijaisesti varmennettuihin lähteisiin.

Jos jokin tieto perustuu arvioon, oletukseen tai mielipiteeseen, se tulee ilmaista selkeästi.

Epävarmuuksia ei peitetä.

---

## 7.2 Ratkaisujen perusteleminen

Kun projektissa ehdotetaan uutta teknistä ratkaisua, sen yhteydessä tulee mahdollisuuksien mukaan perustella:

- miksi ratkaisu on suositeltava
- mitä etuja sillä saavutetaan
- mitä haittoja tai rajoituksia siihen liittyy
- miten ratkaisu vaikuttaa projektin ylläpidettävyyteen

Tavoitteena ei ole valita uusinta teknologiaa, vaan tarkoitukseen parhaiten soveltuva ratkaisu.

---

## 7.3 Pitkäikäisyys

Projektissa suositaan vakiintuneita ja laajasti käytettyjä ratkaisuja.

Riippuvuuksia pyritään pitämään mahdollisimman vähän.

Projektin tulee olla ylläpidettävissä myös useiden vuosien kuluttua.

---

# 8 Julkaisuperiaatteet

Projektin ensisijainen julkaisutapa on staattinen HTML-sivusto.

Julkaisuketju on seuraava:

Markdown

↓

MkDocs

↓

Material for MkDocs

↓

GitHub Pages

Markdown muodostaa aina alkuperäisen lähdemateriaalin.

HTML generoidaan automaattisesti.

HTML-tiedostoja ei ylläpidetä käsin.

---

# 9 Projektin elinkaari

Projektin kehitys jaetaan vaiheisiin.

## Vaihe 1

Huoltokansion sisällön suunnittelu ja dokumentointi.

Tulos:

- hyväksytyt Markdown-dokumentit
- yhtenäinen dokumenttirakenne

---

## Vaihe 2

Dokumentaatioympäristön rakentaminen.

Sisältää esimerkiksi:

- MkDocs
- Material for MkDocs
- GitHub Pages
- navigaation
- hakutoiminnon
- kuvien integroinnin

---

## Vaihe 3

Jatkuva ylläpito.

Sisältää esimerkiksi:

- uusien valokuvien lisäämisen
- teknisten tietojen päivittämisen
- huoltolokin ylläpidon
- dokumentaation täydentämisen

---

# 10 Projektin onnistumisen kriteerit

Projekti katsotaan onnistuneeksi, kun:

- kaikki dokumentaatio ylläpidetään Markdown-muodossa
- kaikki HTML muodostetaan automaattisesti
- dokumentaatio on helposti ylläpidettävissä
- rakenne pysyy selkeänä
- julkaisu onnistuu GitHub Pagesissa
- uusi käyttäjä pystyy ottamaan projektin käyttöön dokumentaation avulla

---

# 11 Projektin luonne

Tämä projekti ei ole pelkästään porealtaan käyttö- tai huolto-ohje.

Se on pitkäikäinen digitaalinen dokumentaatioprojekti, jonka tavoitteena on yhdistää tekninen dokumentaatio, käytännön huolto-ohjeet ja moderni julkaisutekniikka yhdeksi helposti ylläpidettäväksi kokonaisuudeksi.

Projektin keskeinen ajatus on erottaa sisältö ja esitystapa toisistaan.

Markdown muodostaa pysyvän ja helposti ylläpidettävän tietosisällön.

Julkaisujärjestelmä vastaa sisällön esittämisestä käyttäjälle.

Tämä mahdollistaa sen, että sama sisältö voidaan tulevaisuudessa julkaista useissa eri muodoissa ilman, että itse dokumentaatiota tarvitsee kirjoittaa uudelleen.

---

## Muutoshistoria

| Versio | Päiväys | Muutos |
|--------|---------|--------|
| 1.0 | 2026-07-27 | Ensimmäinen hyväksytty versio. |
| 1.1 | 2026-07-28 | Lisätty maininta tiivistelmästä `instructions-field.md` lukuun 4.1. |
| 1.2 | 2026-07-28 | Varmuuskopiointi (4.3) muutettu GitHubiin. Hakemistorakenne (5) päivitetty vastaamaan toteutusta. |

