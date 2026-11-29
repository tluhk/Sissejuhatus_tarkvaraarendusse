[← Osa ülevaade](README.md) | [Sisukord](../README.md) | [Järgmine: Tagasiside ja järgmine ring →](02-feedback-and-evolution.md)

# Avaldamine ja hooldus

**Märge:** Seminaris

## Release ei vii midagi kasutajani

**Release** fikseerib versiooni: see ütleb, mis on valmis ja mis muutus. Kui release on GitHubis olemas, ei ole kasutaja sellest veel midagi saanud.

**Avaldamine** ehk **kasutuselevõtt** (*deployment*) viib versiooni sinna, kus päris kasutajad seda kasutavad. Näiteks tunniplaani uus vaade läheb kooli serverisse ja iga tudeng näeb seda järgmisel avamisel.

Alles kasutuses selgub, kas lahendus aitab. Ilmnevad vead, ootamatud kasutusviisid ja uued vajadused.

## Keskkonnad

Tarkvara ei liigu arendaja arvutist otse kasutajani. Vahel on tavaliselt mitu **keskkonda**:

```mermaid
flowchart LR
    D[Arenduskeskkond<br/>arendaja arvuti] --> T[Testkeskkond<br/>kontrollimiseks]
    T --> P[Toodang<br/>päris kasutajad]
```

| Keskkond | Kes kasutab | Milleks |
|---|---|---|
| **Arenduskeskkond** (*development*) | arendaja | kirjutab ja proovib muudatusi |
| **Testkeskkond** (*test, staging*) | testija, tellija | kontrollib muudatust enne avaldamist |
| **Toodang** (*production*) | päris kasutajad | igapäevane kasutus |

Viga testkeskkonnas on odav. Sama viga toodangus mõjutab päris inimesi.

## Enne avaldamist

Pane kirja:

- **Millal avaldame?** Näiteks mitte sessiooni keskel, kui tunniplaani vaadatakse kõige rohkem.
- **Kuidas kasutajad muudatusest teada saavad?** Näiteks teade lehel või Moodle'is.
- **Kes vastutab,** kui pärast avaldamist midagi katki läheb?
- **Millal pöörame tagasi?**

## Tagasipööramine

**Tagasipööramine** (*rollback*) tähendab eelmise töötava versiooni taastamist. Kui uus versioon teeb asja katki, ei parandata viga kiirustades toodangus, vaid minnakse tagasi eelmise versiooni juurde ja parandatakse rahulikult.

Tagasipööramise tingimus pannakse kirja enne avaldamist. Näiteks: *kui avavaade näitab vale kursuse päevi, taastame eelmise vaate.*

## Seire

*See lõik on iseseisvaks lugemiseks.*

**Seire** (*monitoring*) on süsteemi pidev jälgimine, et probleemid märgataks enne, kui kasutajad neist teatavad. Jälgitakse näiteks, kas süsteem töötab, kui kiiresti see vastab ja kui palju vigu tekib.

Seire on seotud osa 4 riskikaardiga: veerg „kuidas märkame” ütleb, mida jälgida.

## Hooldus

*See lõik on iseseisvaks lugemiseks.*

**Hooldus** (*maintenance*) on süsteemi töökorras hoidmine pärast avaldamist: vigade parandamine, uuendamine ja kohandamine, kui midagi ümberringi muutub. Näiteks muutub andmeallika vorming ja tunniplaan tuleb sellega kohandada.

Sageli kulub hooldusele rohkem aega kui esialgsele arendusele. Hooldusel peab olema **omanik**: inimene või meeskond, kes vastutab süsteemi eest ka pärast projekti lõppu.

## Süsteemi lõpetamine

*See lõik on iseseisvaks lugemiseks.*

Ka süsteemi sulgemine on otsus. Läbi tuleb mõelda, mis saab andmetest, kuidas kasutajaid teavitatakse ja mis tuleb asemele.

## CI/CD

*See lõik on iseseisvaks lugemiseks.*

**CI** (*continuous integration*, pidev integreerimine) tähendab, et iga muudatuse järel käivituvad automaatselt testid ja kontrollid. **CD** (*continuous delivery / deployment*, pidev tarnimine) tähendab, et kontrolli läbinud muudatus jõuab automaatselt test- või toodangukeskkonda. GitHubis tehakse seda **GitHub Actionsi** abil.

## Kontrolli ennast

1. Mis vahe on release'il ja avaldamisel?
2. Miks ei liigu muudatus arendaja arvutist otse toodangusse?
3. Miks pannakse tagasipööramise tingimus kirja enne avaldamist?

---

[← Osa ülevaade](README.md) | [Sisukord](../README.md) | [Järgmine: Tagasiside ja järgmine ring →](02-feedback-and-evolution.md)
