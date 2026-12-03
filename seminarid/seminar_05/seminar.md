# Seminar 5: avaldamine, tagasiside ja järgmine ring

Meeskonna ühine GitHubi töövoog on kirjas [projekti töökorralduse juhendis](../../docs/projekti-tookorraldus.md).

## Eesmärk

Seminari lõpuks õppija:

- teab, mis vahe on release'il ja avaldamisel;
- teab, milleks on keskkonnad ja tagasipööramine;
- eristab väljundit, tulemust ja mõju;
- otsustab tagasiside põhjal, kas lahendust parandada või probleem uuesti läbi uurida;
- teab, kuidas koostada release'idest ajajoon ja sellest esitlus.

## Põhiküsimus

> Mis juhtub süsteemiga pärast selle loomist?

## Kus me oleme

Seminaris 1 nägime tarkvaraarenduse elutsükli kaheksat etappi:

1. probleem ja vajadused – seminar 2;
2. planeerimine ja nõuded – seminar 3;
3. disain – seminar 3;
4. arendamine – seminar 4;
5. testimine – seminar 4;
6. **avaldamine – seminar 5;**
7. **kasutamine ja hooldus – seminar 5;**
8. **tagasiside ja järgmine ring – seminar 5.**

Seni tegime kõik, mis käib enne, kui kasutaja lahendust näeb. Täna vaatame, mis saab edasi. Päris süsteemi meil pole, seega mõtleme selle läbi, nagu seminaris 4 testisime kavandit, mitte koodi.

17.12 on viimane kohtumine. Seal esitleb iga tiim oma teekonda release'ide ajajoonena.

## Avaldamine

**Release** fikseerib versiooni: mis on valmis ja mis muutus. Kasutajani see midagi ei vii.

**Avaldamine** ehk **kasutuselevõtt** (*deployment*) viib versiooni sinna, kus päris kasutajad seda kasutavad. Enne seda proovitakse muudatust **testkeskkonnas**, kus päris kasutajad seda ei näe. Kui uus versioon teeb toodangus asja katki, tehakse **tagasipööramine**: taastatakse eelmine töötav versioon.

Loe edasi: [Avaldamine ja hooldus](../../handbook/05-deployment-and-evolution/01-deployment-and-operations.md)

## Tagasiside

Alles kasutuses selgub, kas lahendus aitab. Selleks tuleb eristada kolme asja:

- **väljund:** mida tegime, näiteks järgmise loengu vaade;
- **tulemus:** mida inimene saab nüüd teisiti teha, näiteks leiab loengu 10 sekundiga;
- **mõju:** kas algne probleem vähenes, näiteks valesse ruumi minejaid on vähem.

Hea mõõdik aitab otsustada, mida edasi teha. Külastuste arv seda ei tee.

Loe edasi: [Tagasiside ja järgmine ring](../../handbook/05-deployment-and-evolution/02-feedback-and-evolution.md)

## Järgmine ring

Iga olulise tagasiside puhul küsi: **kas viga on lahenduses või meie arusaamises probleemist?**

- Lahendus ei tee seda, mida pidi → **parandus**.
- Lahendus töötab, aga probleem ei kao → **uus uurimine**, nagu seminaris 2.

Mõlemal juhul saab tagasisidest Issue, see läheb backlog'i ja sellest saab järgmine versioon. Elutsükkel on ring, mitte sirge joon.

## Harjutus: „Tagasiside tuli, mis nüüd?”

**Mõte:** kujutage ette, et teie lahendus on kuu aega kasutusel olnud ja kasutajatelt tuli tagasiside. Teie otsustate, mida sellega teha.

**Kes:** kogu tiim koos, üks arvuti tiimi kohta. Vastutab tooteomanik, väiksemas tiimis projektijuht.

**Aeg:** umbes 35 minutit.

### Mida teete

1. Leidke allolevast tabelist oma tiimi **kaart**. Sellel on väljamõeldud tagasiside teie enda lahenduse kohta.
2. Lugege kaart koos läbi ja vastake allolevale neljale küsimusele.
3. Kirjutage vastused tiimi repos faili `decisions/005-kasutuselevott-ja-areng.md`.
4. Looge tiimi repos Issue, mis tuleb vastusest 3.
5. Lõpus ütleb iga tiim klassile kahe lausega, mis oli tagasiside ja mida otsustasite.

### Tiimide kaardid

Kujutage ette, et teie lahendus avaldati ja kuu aega hiljem tuli selline tagasiside.

| Tiim | Teie lahendus | Kaart |
|---|---|---|
| 01 | Nädala- ja kuuvaade telefonis | 70% kasutajatest avab lehe telefonis, kuuvaadet avati telefonis kaks korda. |
| 02 | Järgmine koolipäev avavaates | Tugi sai 6 kirja: tunniplaan näitab vale kursuse päevi. Uues telefonis polnud kursus valitud. |
| 04 | Muudatuste teavitused | Pooled tudengid lülitasid teavitused välja, sest neid tuli ka teiste rühmade kohta. |
| 06 | Ainult oma eriala ained | Eriala valik töötab ja nimekirjas on ainult oma eriala ained. Aga kursuse grupivestluses küsitakse sama palju kui enne, mis tund homme on. Mitu tudengit ütles, et ei tea, kust tunniplaani üldse leida. |
| 07 | Valitud vaade jääb meelde | Vaade jääb meelde, aga tudengid jõuavad ikka valesse ruumi, sest valikained on ÕIS-is. |
| 08 | Kalendrivaade | Enamik tudengeid kasutab ikka oma Google'i kalendrit ja kooli kalendrivaadet ei ava. |
| 10 | Isiklik tunniplaan | Kool läheb üle uuele tunniplaanisüsteemile ja andmevoog katkeb kahe nädala pärast. |

Tiimi 06 kaart lähtub teie Issue #1 probleemist 2. Kui valisite muu lahenduse, öelge seda õpetajale.

### Neli küsimust

1. **Mida tagasiside ütleb?** Mis on valmis tehtud ja mis kasutaja jaoks siiski ei muutunud?
2. **Kus on viga?** Vali üks:
   - lahendus ei tee seda, mida pidi → **parandame lahendust**;
   - lahendus töötab, aga probleem ei kao → **uurime probleemi uuesti**.
3. **Mida teeme?** Kirjuta Issue: pealkiri ja ajahinnang tundides.
4. **Kuidas näeme, et see aitas?** Kirjuta üks mõõdik. Mõõdik peab aitama otsustada, näiteks „mitu kaebust tuleb nädalas”, mitte „mitu korda lehte avati”.

### Näide (väljamõeldud)

**Kaart:** *Tunniplaanis saab nüüd otsida õppejõu nime järgi. Kuu aega pärast avaldamist sai tugi 5 kirja: kui õppejõu nimes on täpitäht, näiteks „Mägi”, ei leia otsing midagi.*

1. **Mida tagasiside ütleb?** Otsing on valmis ja töötab enamiku nimedega. Aga täpitähtedega nimega õppejõu tunde tudeng ei leia.
2. **Kus on viga?** Lahenduses. Otsing ei tee seda, mida pidi: täpitähtedega nimesid ei testitud.
3. **Mida teeme?** Issue „Otsing leiab ka täpitähtedega nimed”, hinnang 3 h.
4. **Kuidas näeme, et see aitas?** Tulemuseta otsingute arv nädalas. Kui see ei vähene, otsime teise põhjuse.

**Valmis, kui:** failis on nelja küsimuse vastused ja Issue on tiimi repos olemas.

## Ajajoon ja esitlus

17.12 esitlete oma teekonda. Ajajoon näitab, kuidas tiimi arusaam muutus. Toormaterjal on teie release notes'is: osad „Olulisemad otsused” ja „Mis muutus pärast eelmist release'i?”.

Fail `releases/ajajoon.md`, iga release'i kohta kolm rida:

```markdown
## v0.1.0 – Probleem sõnastatud

- **Mida arvasime:** ...
- **Mis muutis arusaama:** tõend, risk või tagasiside
- **Mida otsustasime:** link otsusele
```

Mis kahe versiooni vahel muutus, näed terminalis:

```bash
git switch main
git pull
git tag                                          # kõik versioonid
git log --oneline --merges v0.1.0..v0.2.0        # ühendatud PR-id
git log --oneline v0.1.0..v0.2.0 -- decisions/   # otsuste muudatused
```

Esitlusel on kolm osa:

1. **Probleem:** kelle oma ja millises olukorras?
2. **Kuidas arusaam muutus:** ajajoon, vähemalt üks muutunud otsus.
3. **Mida õppisime:** mida tiim nüüd tarkvaraarendusest teisiti mõistab.

Loe edasi: [Giti oskus: tag ja ajajoon](../../handbook/05-deployment-and-evolution/03-git-tag-and-timeline.md)

## Kodutöö

[Kodutöö 5 ja esitluse juhend](homework.md)
