[← Avaldamine ja hooldus](01-deployment-and-operations.md) | [Sisukord](../README.md) | [Järgmine: Giti oskus: tag ja ajajoon →](03-git-tag-and-timeline.md)

# Tagasiside ja järgmine ring

**Märge:** Seminaris

## Väljund, tulemus ja mõju

| Mõiste | Küsimus | Näide (väljamõeldud) |
|---|---|---|
| **Väljund** (*output*) | mida me valmis tegime? | tunniplaanis on järgmise loengu vaade |
| **Tulemus** (*outcome*) | mida inimene saab nüüd teisiti teha? | tudeng leiab järgmise loengu 10 sekundiga, varem kulus 40 |
| **Mõju** (*impact*) | kas algne probleem vähenes? | valesse ruumi minevaid tudengeid on vähem |

Funktsiooni valmimine ei tõesta, et probleem vähenes. Selleks on vaja teada, kuidas oli enne (**lähtetase**), ja mõõta, kuidas on nüüd.

## Mõõdik

Hea mõõdik aitab otsustada, mida edasi teha.

| | Näide | Miks |
|---|---|---|
| **Edevusmõõdik** | lehte külastati 5000 korda | Arv näeb hea välja, aga ei ütle, kas inimesed leidsid vajaliku. Võib-olla käisid nad mitu korda, sest ei leidnud. |
| **Otsustusmõõdik** | 9 tudengit 10-st leidis järgmise loengu ilma rühma uuesti valimata | Näitab, kas lahendus töötab, ja annab põhjuse midagi muuta või mitte. |

Küsi iga mõõdiku kohta: **millise otsuse ma selle põhjal teen?** Kui vastust pole, on see edevusmõõdik.

Osa 4 mõõdetavad kvaliteedinõuded on head mõõdikud, sest neil on juba piir.

## Tagasiside

Tagasiside tuleb mitmest kohast:

- kasutajatega vestlemine ja nende tegevuse vaatlemine, nagu osas 2;
- toe pöördumised ja veateated;
- seire andmed;
- tagasiside vorm või Issue'd.

## Järgmine ring

Elutsükkel ei lõpe avaldamisega. Tagasiside viib tagasi selle alguse juurde ja sealt algab järgmine versioon.

```mermaid
flowchart LR
    A[Avaldamine] --> T[Tagasiside]
    T --> K{Kus on viga?}
    K -->|lahenduses| P[Parandus]
    K -->|probleemi arusaamises| U[Uus uurimine]
    P --> I[Issue backlog'is]
    U --> I
    I --> V[Järgmine versioon]
    V --> A
```

Iga olulise tagasiside puhul küsi: **kas viga on lahenduses või meie arusaamises probleemist?**

- **Lahenduses:** lahendus ei tee seda, mida pidi. Näiteks uues telefonis pole kursus valitud ja tudeng näeb võõraid päevi. Parandus: avavaade küsib kursust kohe.
- **Probleemi arusaamises:** lahendus töötab, aga probleem ei kao. Näiteks vaade jääb meelde, aga tudengid jõuavad ikka valesse ruumi, sest valikained on teises süsteemis. Siis ei aita parandus. Tuleb probleem uuesti läbi uurida, nagu osas 2.

Mõlemal juhul saab tagasisidest **Issue**, mis läheb backlog'i nagu iga teine töö. Uus otsus viitab vanale, nagu osas 4.

Ka toimiv teenus võib aja jooksul sobimatuks muutuda, sest kasutajad ja nende vajadused muutuvad. Näiteks Ühendkuningriigi justiitsministeeriumi digimeeskond läks tagasi juba toimiva teenuse juurde ja uuris selle uuesti läbi ([What we learned from revisiting a live service](https://mojdigital.blog.gov.uk/2026/03/18/what-we-learned-from-revisiting-a-live-service/)).

## Kontrolli ennast

1. Mis vahe on väljundil, tulemusel ja mõjul?
2. Miks on külastuste arv sageli edevusmõõdik?
3. Millal tagasiside järel parandada ja millal probleem uuesti läbi uurida?

---

[← Avaldamine ja hooldus](01-deployment-and-operations.md) | [Sisukord](../README.md) | [Järgmine: Giti oskus: tag ja ajajoon →](03-git-tag-and-timeline.md)
