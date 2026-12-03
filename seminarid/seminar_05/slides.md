---
marp: true
theme: default
paginate: true
header: Sissejuhatus tarkvaraarendusse
footer: Seminar 5 – avaldamine, tagasiside ja järgmine ring
---

# Seminar 5

## Avaldamine, tagasiside ja järgmine ring

<!-- Seminarides 2–4 tegime läbi elutsükli esimese poole: leidsime probleemi, kirjutasime kasutajalood ja nõuded, kavandasime süsteemi ning seminaris 4 kontrollisime kvaliteeti ja riske. Kõik see toimus enne, kui ükski kasutaja lahendust näeb. Täna vaatame, mis saab edasi. Süsteem avaldatakse, kasutajad hakkavad seda kasutama ja neilt tuleb tagasiside. Tagasisidest algab järgmine arendusring. Päris süsteemi meil pole, seega mõtleme ette, nagu seminaris 4 testisime kavandit, mitte koodi. Tänane põhisõnum: elutsükkel on ring, mitte sirge joon. -->

---

## Kogu kursuse teekond: kus oleme?

1. probleem ja vajadused – seminar 2
2. planeerimine ja nõuded – seminar 3
3. disain – seminar 3
4. arendamine – seminar 4
5. testimine – seminar 4
6. **avaldamine – täna**
7. **kasutamine ja hooldus – täna**
8. **tagasiside ja järgmine ring – täna**

17.12 on viimane kohtumine: tiimid esitlevad oma teekonda.

<!-- Need on samad kaheksa etappi, mida nägime seminaris 1. Seminar 2 oli probleemi ja vajaduste juures, seminar 3 nõuete ja disaini juures. Seminaris 4 käsitlesime arendamist ja testimist, aga ainult mõistena ja kavandi peal, sest koodi kursusel ei kirjutata. Täna jõuame etappideni 6–8: avaldamine, kasutamine ja hooldus, tagasiside ja järgmine ring. Neid ei saa me päriselt teha, aga saame need läbi mõelda. Pange tähele kaheksandat etappi: see viib tagasi esimese juurde. 17.12 on viimane kohtumine. Seal esitleb iga tiim oma teekonda release'ide ajajoonena ja iga õppija teeb lühikese mõistete testi. -->

---

## Tänane päev

1. Projectsi tahvel ja `v0.3.0`, rollivahetus
2. Avaldamine
3. Tagasiside
4. Järgmine ring
5. Harjutus: „Tagasiside tuli, mis nüüd?”
6. Ajajoon: release notes'ist esitluseni
7. Viimane kohtumine 17.12

**Põhiküsimus:** mis juhtub süsteemiga pärast selle loomist?

<!-- Päeval on kaks poolt. Esimene pool on lühike teooria kolmest teemast: avaldamine, tagasiside ja järgmine ring. Iga teema kohta on konspekti 5. osas leht, kus on rohkem selgitusi ja näiteid; slaididel on lingid. Teises pooles teeb iga tiim ühe harjutuse oma lahenduse peal: saate väljamõeldud tagasiside ja otsustate, mida sellega teha. Pärast seda vaatame, kuidas oma tööst release'ide ajajoon ja esitlus kokku panna. Lõpus räägime viimasest kohtumisest. Põhiküsimus kehtib terve päeva: mis juhtub süsteemiga pärast selle loomist? -->

---

## 1. Tahvel ja `v0.3.0`

Üks arvuti tiimi kohta. Vaadake Projectsi tahvlit:

1. Kas kodutöö 4 kaardid on veerus Done?
2. Kuidas läksid kokku hinnang ja tegelik aeg?
3. Mis jäi backlog'i ja miks?
4. Kas release `v0.3.0` on tehtud ja tag olemas?

Kodutöö 4 tagasiside on teie Issue's. Kui midagi on valesti hinnatud, kirjutage sinna vastus.

<!-- Umbes 10 minutit, üks arvuti tiimi kohta. Esimene küsimus kontrollib, kas tahvel peegeldab tegelikkust: kui kodutöö 4 on tehtud, aga kaardid on veel In progress veerus, siis tahvlit ei uuendatud. Teine küsimus: hinnangu ja tegeliku aja võrdlus on teil release notes'is, vaadake korraks, kas alahindasite või ülehindasite. Täpset hinnangut keegi ei oota, oluline on vahest järeldus teha. Kolmas küsimus on tänase päeva sissejuhatus. Backlog'is on tööd, mis jäid järgmiseks korraks. Päris projektis tuleb backlog'i pidevalt juurde ka kasutajate tagasisidest ja just sellest täna räägimegi. Kodutöö 4 tagasiside saadetakse kirjalikult enne seminari, tunnis sellele rohkem aega ei kulu.Neljas küsimus: release on kodutöö tulemus, ilma selleta pole versiooni, mille juurde tagasi tulla. Tahvlite ja release'ide seis 3.12 hommikul. Tiim 01: release v0.3.0 on olemas; #60 ja #63 on veel In progress; hinnang ja tegelik aeg on täpselt võrdsed, 5,5 h ja 5,5 h, küsi, kas aeg on päriselt mõõdetud; backlog'is laadimisviga ja järgmine õppepäev. Tiim 02: release on olemas, kõik kodutöö 4 kaardid on Done; 17,2 h hinnatud, 19,45 h tegelik; backlog'is #85, kontroll, kas tunniplaanilehte saab üldse muuta, sellest sõltub nende suund A. Tiim 04: release v0.3.0 puudub, tag'id on ainult v0.1.0 ja v0.2.0, kuigi release notes'i PR #73 on ühendatud, küsi, kas release jäi tegemata; tegelik aeg on kirjas ainult kahel kaardil kaheksast. Tiim 06: Projectsi tahvlit ega ühtegi release'i pole. Tiim 07: release on olemas, aga tahvel ei vasta tegelikkusele, suletud #63 on In progress, suletud #73 In review ja 18 kaardil pole staatust; tegeliku aja välja pole. Tiim 08: release on olemas, aga suletud #100 on In Progress; 16,25 h hinnatud, 28,75 h tegelik, peaaegu kaks korda alahinnatud, hea näide teise küsimuse jaoks. Tiim 10: release on olemas, kõik kaardid on Done; 9,5 h ja 9,5 h; backlog'is eelduse kontroll ja minu ainete reeglid. -->

---

## Rollivahetus

Viimases etapis on uued rollid. Kirjutage need tiimi repo `README.md`-sse, samasse kohta, kus rollid on varemgi.

- `v1.0.0` release manager ei ole varem olnud release manager.
- Iga õppija esitleb 17.12 vähemalt ühte release'i või otsust.

<!-- Rollid vahetuvad viimast korda. Viimase release'i v1.0.0 release manager peab olema keegi, kes pole seda rolli varem kandnud. Nii on iga tiimiliige vähemalt korra näinud, mida tähendab terviku eest vastutamine enne avaldamist. Kirjutage uued rollid tiimi repo juurkaustas olevasse README.md faili, nagu eelmistel kordadel. Esitluse osad jagame teises pooles, kui ajajoon on läbi räägitud: iga õppija esitleb 17.12 vähemalt ühte release'i või otsust. Seepärast tasub juba täna mõelda, millise etapi juures teie panus kõige suurem oli. -->

---

# 2. Kas release jõudis kasutajani?

<!-- Küsi klassilt ja oota vastuseid: kui tiim tegi GitHubis release'i v0.3.0, kas mõni tudeng sai sellest midagi? Kas tunniplaan muutus kellegi jaoks? Vastus on ei. Release on meile tuttav, oleme neid teinud seminarist 2 alates. Aga release ei vii midagi kasutajani. See on tiimi enda jaoks: mis on valmis, mis muutus, millele saab hiljem tagasi viidata. Kasutajani jõudmiseks on vaja veel üht sammu ja sellest järgmisel slaidil. -->

---

## Release ja avaldamine

**Release** fikseerib versiooni: mis on valmis ja mis muutus.

**Avaldamine** ehk **kasutuselevõtt** (*deployment*) viib versiooni sinna, kus päris kasutajad seda kasutavad.

Näide: tunniplaani uus vaade läheb kooli serverisse ja iga tudeng näeb seda järgmisel avamisel.

[Konspekt: Avaldamine ja hooldus](../../handbook/05-deployment-and-evolution/01-deployment-and-operations.md)

<!-- Release fikseerib versiooni. See ütleb: see on seis, mis on valmis, ja see on muutunud võrreldes eelmisega. Avaldamine ehk kasutuselevõtt, inglise keeles deployment, on hetk, kus see versioon viiakse sinna, kus päris kasutajad seda kasutavad. Veebilehe puhul tähendab see, et uus versioon läheb serverisse ja iga külastaja näeb seda järgmisel avamisel. Kõik saavad selle korraga. Alles avaldamise järel selgub, kas lahendus päriselt aitab: ilmnevad vead, ootamatud kasutusviisid ja uued vajadused. Seminari 1 elutsüklis on see kuues etapp. Konspekti lehel on sama selgitus pikemalt. Release'i ja kõigile avaldamise vahel on sageli eelversioon ehk pre-release. Seminaris 2 nägime semantilist versioonimist: MAJOR.MINOR.PATCH. Eelversiooni numbrile lisatakse sidekriipsuga märge, näiteks v1.0.0-alpha.1, v1.0.0-beta.2 või v1.0.0-rc.1. Alpha on varajane ja võib olla poolik. Beta on funktsioonid koos, aga vigu on veel sees. Rc ehk release candidate on kandidaat, millest saab lõplik versioon, kui vigu ei leita. Lõpus olev number kasvab iga uue eelversiooniga. Eelversioon on alati madalam kui lõplik: 1.0.0-rc.1 tuleb enne 1.0.0. Eelversioone antakse proovimiseks testkeskkonnas või väikesele kasutajarühmale, enne kui kõigile avaldatakse. GitHubis on release'i juures linnuke „Set as a pre-release”, siis ei näidata seda uusima versioonina. Ka teie v0.x.y release'id näitavad, et projekt on alles arenduses. v1.0.0 on esimene valmis versioon. -->

---

## Keskkonnad

| Keskkond | Kes kasutab | Milleks |
|---|---|---|
| Arenduskeskkond | arendaja | kirjutab ja proovib |
| Testkeskkond | testija, tellija | kontrollib enne avaldamist |
| Toodang | päris kasutajad | igapäevane kasutus |

Viga testis on odav. Sama viga toodangus mõjutab päris inimesi.

<!-- Tarkvara ei liigu arendaja arvutist otse kasutajani. Arenduskeskkond on arendaja enda arvuti, seal kirjutatakse ja proovitakse. Testkeskkond on eraldi koht, kus muudatust saab kontrollida nii, et päris kasutajad seda ei näe. Seal tehakse näiteks need testjuhtumid, mida seminaris 4 kirjutasite, ja seal saab tellija tulemuse üle vaadata. Toodang, inglise keeles production, on see, mida kõik päriselt kasutavad. Miks see oluline on? Viga testkeskkonnas on odav, selle leiab tiim ise ja parandab. Sama viga toodangus jõuab sadade tudengiteni, kes näevad vale tunniplaani. -->

---

## Enne avaldamist

- **Millal avaldame?** Mitte sessiooni keskel.
- **Kuidas kasutajad teada saavad?** Teade lehel või Moodle'is.
- **Kes vastutab,** kui midagi läheb katki?
- **Millal pöörame tagasi?**

<!-- Need neli küsimust pannakse kirja enne avaldamist, mitte pärast. Esimene on aeg. Tunniplaani puhul on vahe suur: kui uus vaade läheb käima sessiooni keskel ja midagi on valesti, satub kõige rohkem inimesi segadusse. Parem on avaldada sessioonide vahel. Teine on teavitamine: kui vaade muutub ilma hoiatuseta, otsivad inimesed tuttavaid nuppe ja arvavad, et midagi on katki. Kolmas on vastutaja, nagu riskikaardil: roll, mitte „meeskond”. Neljas küsimus on nii oluline, et sellel on oma slaid. -->

---

## Tagasipööramine

**Tagasipööramine** (*rollback*): eelmise töötava versiooni taastamine.

Kui uus versioon teeb asja katki, ei parandata kiirustades toodangus. Minnakse tagasi eelmise versiooni juurde ja parandatakse rahulikult.

Tingimus pannakse kirja enne avaldamist: *kui avavaade näitab vale kursuse päevi, taastame eelmise vaate.*

<!-- Tagasipööramine, inglise keeles rollback, tähendab eelmise töötava versiooni taastamist. Kui uus versioon teeb midagi katki, on kiusatus see kohe toodangus kiiresti ära parandada. Kiirustades tehtud parandus teeb aga sageli asja hullemaks. Parem on minna tagasi viimase töötava versiooni juurde ja parandada rahulikult, nii et kasutajad seni midagi ei kaota. Tagasipööramise tingimus pannakse kirja enne avaldamist, siis ei pea kriisi ajal vaidlema, kas olukord on piisavalt halb. Siin tulevad appi tag'id: kui on teada, milline versioon töötas, saab selle juurde tagasi minna. Seminaris 4 nägite git restore'i, mis teeb sama ühe faili jaoks teie arvutis. -->

---

# 3. Kuidas teame, et lahendus aitab?

<!-- Küsi klassilt: lahendus on avaldatud ja kõik saavad seda kasutada. Kas see tähendab, et probleem on lahendatud? Lase paar vastust tulla. Avaldamine ei tõesta midagi. Lahendus on kasutajate käes, aga me ei tea veel, kas see aitab. Selleks on vaja tagasisidet ja midagi, mida mõõta. -->

---

## Väljund, tulemus ja mõju

| | Küsimus | Näide |
|---|---|---|
| **Väljund** | mida tegime? | järgmise loengu vaade |
| **Tulemus** | mida inimene saab teisiti teha? | leiab loengu 10 sekundiga, varem 40 |
| **Mõju** | kas probleem vähenes? | valesse ruumi minejaid on vähem |

Valmis funktsioon ei tõesta, et probleem vähenes.

[Konspekt: Tagasiside ja järgmine ring](../../handbook/05-deployment-and-evolution/02-feedback-and-evolution.md)

<!-- Need kolm mõistet aitavad vahet teha. Väljund on see, mis valmis tehti: näiteks järgmise loengu vaade. Tulemus on see, mida inimene saab nüüd teisiti teha: ta leiab loengu 10 sekundiga, varem kulus 40. Mõju on see, kas algne probleem vähenes: valesse ruumi minevaid tudengeid on vähem. Tiimid kipuvad väljundit nimetama mõjuks: tegime vaate, seega probleem on lahendatud. Kui kuulete seda, küsige: mis inimese olukorras päriselt muutus? Tulemuse nägemiseks on vaja teada, kuidas oli enne. Mitu tiimi on seda juba mõõtnud, näiteks klõpsude arvu järgmise koolipäevani. See on lähtetase. -->

---

## Mõõdik peab aitama otsustada

**Edevusmõõdik:** lehte külastati 5000 korda.
Arv näeb hea välja, aga ei ütle, kas inimesed leidsid vajaliku.

**Otsustusmõõdik:** 9 tudengit 10-st leidis järgmise loengu ilma rühma uuesti valimata.

Küsi: **millise otsuse ma selle põhjal teen?**

<!-- Edevusmõõdik on number, mis näeb hea välja, aga ei aita midagi otsustada. Külastuste arv on tüüpiline näide. See võib kasvada ka siis, kui lahendus on halb: inimesed käivad mitu korda, sest ei leia vajalikku. Otsustusmõõdik näitab, kas kasutaja sai oma eesmärgi täidetud, ja annab põhjuse midagi muuta või jätta nii. Lihtne kontroll: küsi iga numbri kohta, millise otsuse ma selle põhjal teen. Kui vastust pole, on see edevusmõõdik. Teil on häid mõõdikuid juba olemas: seminari 4 mõõdetavad kvaliteedinõuded, sest neil on piir. -->

---

## Kust tagasiside tuleb

- vestlused ja vaatlus, nagu seminaris 2
- toe pöördumised ja veateated
- seire: kas süsteem töötab ja kui kiiresti
- tagasiside vorm või Issue'd

<!-- Seminaris 2 kogusite tõendeid enne lahendust: vestlesite tudengitega ja vaatlesite, kuidas nad tunniplaani kasutavad. Pärast avaldamist kogutakse tõendeid samamoodi, lisaks tuleb tagasiside ise kohale. Tugi saab kirju ja veateateid, kasutajad kirjutavad tagasiside vormi või Issue'sse. Seire on süsteemi pidev jälgimine: kas see töötab, kui kiiresti vastab, kui palju vigu tekib. See on seotud teie riskikaardi veeruga „kuidas märkame”: seal kirjutasite, mida jälgida. Kõik need allikad annavad sisendit järgmisele sammule. -->

---

# 4. Mis saab pärast tagasisidet?

<!-- Tagasiside on käes. Küsi klassilt: mis sellega edasi saab? Kes selle peale midagi teeb ja kuhu see kirja läheb? Lase vastuseid tulla, enne kui järgmise slaidi avad. -->

---

## Järgmine ring

Avaldamine → tagasiside → **kus on viga?**

- lahenduses → **parandus**
- probleemi arusaamises → **uus uurimine**

Mõlemast saab Issue → backlog → järgmine versioon → avaldamine

Elutsükkel on ring, mitte sirge joon.

<!-- See on tänase seminari põhimõte. Pärast avaldamist tuleb tagasiside ja iga olulise tagasiside puhul tuleb otsustada üks asi: kus on viga? Kui lahendus ei tee seda, mida pidi, on viga lahenduses ja seda saab parandada. Kui lahendus töötab, aga probleem ei kao, on viga meie arusaamises probleemist. Siis parandus ei aita ja tuleb probleem uuesti läbi uurida. Mõlemal juhul saab tagasisidest Issue, see läheb backlog'i nagu iga teine töö ja sellest saab järgmine versioon. Seminari 1 elutsüklis viib kaheksas etapp tagasi esimese juurde. Elutsükkel on ring. -->

---

## Parandus või uus uurimine?

**Parandus:** otsing õppejõu nime järgi ei leia täpitähtedega nimesid.
→ Otsing parandatakse ja täpitähtedega nimed lisatakse testi.

**Uus uurimine:** otsing töötab, aga tudengid otsivad tegelikult õppejõu konsultatsiooniaegu, mida tunniplaanis pole.
→ Parandus ei aita. Tuleb uurida, nagu seminaris 2.

<!-- Kaks näidet samast tunniplaanist. Mõlemas on tunniplaani lisatud otsing õppejõu nime järgi. Esimeses ei tee lahendus seda, mida pidi: täpitähtedega nime, näiteks „Mägi”, otsing ei leia. See on viga lahenduses ja parandus on selge. Teises näites otsing töötab, aga tudengid otsisid tegelikult õppejõu konsultatsiooniaegu ja neid tunniplaanis polegi. Ükski otsingu parandus seda ei lahenda. Me saime probleemist valesti aru ja tuleb minna tagasi uurimise juurde, nagu seminaris 2. See on kallim, aga väärtuslikum leid. Uus otsus viitab vanale, nagu seminaris 4: otsuse muutmine ei ole läbikukkumine. -->

---

## 5. Harjutus: „Tagasiside tuli, mis nüüd?”

Kaart: tagasiside teie lahenduse kohta kuu aega pärast avaldamist. Oma tiimi kaardi leiate failist [`seminarid/seminar_05/team-cards.md`](https://github.com/tluhk/Sissejuhatus_tarkvaraarendusse/blob/master/seminarid/seminar_05/team-cards.md).

1. **Mida tagasiside ütleb?** Mis on valmis tehtud ja mis kasutaja jaoks siiski ei muutunud?
2. **Kus on viga?** Lahenduses → parandame. Probleemi arusaamises → uurime uuesti.
3. **Mida teeme?** Issue: pealkiri ja ajahinnang tundides.
4. **Kuidas näeme, et see aitas?** Üks mõõdik, mis aitab otsustada.

Vastused: `decisions/005-kasutuselevott-ja-areng.md`. Issue tiimi repos. 35 min.

<!-- Sammud: 1) avage team-cards.md ja leidke oma tiimi kaart, sellel on teie probleem, teie lahendus ja väljamõeldud tagasiside; 2) lugege kaart koos läbi ja vastake neljale küsimusele, näide on õppija juhendis; 3) kirjutage vastused uude faili decisions/005-kasutuselevott-ja-areng.md harus ja PR-iga nagu tavaliselt, PR-i ülevaatuse võib lõpetada kodutöö 5 käigus; 4) kolmanda küsimuse vastusest tehke tiimi repos Issue koos pealkirja ja ajahinnanguga; 5) lõpus ütleb iga tiim klassile kahe lausega, mis oli tagasiside ja mida otsustasite. Rõhuta, et „vastus 3” tähendab kolmanda küsimuse vastust, mitte kolmandat sammu. Kaardid on tiimide kaupa failis team-cards.md, oodatav suund on õpetaja juhendis. Kaardid on väljamõeldud, aga tehtud iga tiimi enda lahenduse järgi. Üks arvuti tiimi kohta, vastutab tooteomanik, väiksemas tiimis projektijuht. Umbes 35 minutit. Esimene küsimus eristab väljundit ja tulemust. Teine on kõige tähtsam. Kui tiim jääb selle juures toppama, küsi: kas lahendus teeb seda, mida pidi? Kui jah, aga probleem ei kadunud, on viga arusaamises. Kolmas küsimus: Issue luuakse päriselt tiimi repos ja sellel on hinnang. Neljas küsimus: mõõdik peab aitama otsustada, mitte olema külastuste arv. Vastused lähevad faili decisions/005 ja see läheb release'i v1.0.0. -->

---

## Mis teil tuli?

Iga tiim ütleb kahe lausega:

- mis oli tagasiside;
- kas parandate või uurite uuesti ja miks.

<!-- Umbes 3 minutit tiimi kohta, kokku 20 minutit. Kutsu esitlejad ette, et neid oleks ruumi tagaosas ja veebis kuulda. Kaardid on valitud nii, et osa viib parandusele ja osa uue uurimiseni. Kui kõik tiimid on rääkinud, küsi klassilt: kelle kaart viis parandusele ja kelle oma uue uurimiseni? Mis oli vahe? Lõpuks peaks klass nägema mõlemat juhtumit ja seda, et elutsükkel algab tagasiside järel uuesti. Seminari 4 harjutus „Selgita oma otsust” toimis samamoodi hästi. -->

---

## 6. Ajajoon: release notes'ist esitluseni

Toormaterjal on teil olemas: release notes'i osad „Olulisemad otsused” ja „Mis muutus pärast eelmist release'i?”.

`releases/ajajoon.md`, iga release'i kohta kolm rida:

```markdown
## v0.1.0 – Probleem sõnastatud

- **Mida arvasime:** ...
- **Mis muutis arusaama:** tõend, risk või tagasiside
- **Mida otsustasime:** link otsusele
```

[Konspekt: Giti oskus: tag ja ajajoon](../../handbook/05-deployment-and-evolution/03-git-tag-and-timeline.md)

<!-- 17.12 esitlete oma teekonda ajajoonena. Ajajoon ei ole commit'ide nimekiri ega release notes'ide kordus. See on lugu sellest, kuidas tiimi arusaam muutus. Toormaterjal on teil juba olemas: igas release notes'is on osad „Olulisemad otsused” ja „Mis muutus pärast eelmist release'i?”. Iga release'i kohta kirjutage kolm rida: mida arvasime, mis muutis arusaama ja mida otsustasime. Viimane rida viitab otsuse failile repos. Näita näidist demotiimi põhjal ja ühte rida lahti: kust see release notes'ist tuli. Konspekti lehel on sama mall koos näitega. -->

---

## Mis muutus kahe versiooni vahel?

```bash
git switch main
git pull
git tag                                          # kõik versioonid
git log --oneline --merges v0.1.0..v0.2.0        # ühendatud PR-id
git log --oneline v0.1.0..v0.2.0 -- decisions/   # otsuste muudatused
```

Ilma `--merges` võtmeta võib kahe versiooni vahel olla üle 50 commit'i.

<!-- Näita ühe tiimi repo peal terminalis. Rida-realt: git switch main viib põhiharule, kus on ühendatud töö. git pull toob GitHubist viimase seisu ja koos sellega tag'id. git tag näitab kõiki versioone, näiteks v0.1.0, v0.2.0 ja v0.3.0. Kirje v0.1.0..v0.2.0 tähendab commit'e, mis on versioonis v0.2.0, aga ei olnud veel versioonis v0.1.0. Võti --merges näitab ainult PR-ide ühendamisi: üks rida on üks valmis töö. Kahe kriipsu järel kaust decisions/ näitab ainult commit'e, mis muutsid otsuste faile. Tiimide repodes v0.1.0 ja v0.2.0 vahel, kõik commit'id ja --merges korral: 01 33 ja 14, 02 54 ja 18, 04 33 ja 15, 07 36 ja 16, 08 51 ja 18, 10 54 ja 23. Kõik tiimid ühendavad PR-e merge-commit'iga, seega --merges töötab. Tiimil 06 tag'e pole. Kokkuvõttes: Tavaline git log kahe versiooni vahel annab liiga palju ridu: ühes tiimi repos oli v0.1.0 ja v0.2.0 vahel 54 commit'i. Võti --merges näitab ainult ühendatud pull request'e, neid oli 18. Kahe kriipsu järel kausta nimi decisions/ näitab ainult otsuste muudatusi. Neist on ajajoone jaoks kõige rohkem kasu. Siit on näha ka see, miks head commit'i sõnumid olulised on: kui sõnum on „fixed typos” või „muudatus”, ei saa sellest hiljem lugu kokku panna. -->

---

## Esitluse ülesehitus

1. **Probleem:** kelle oma ja millises olukorras?
2. **Kuidas arusaam muutus:** ajajoon, vähemalt üks muutunud otsus.
3. **Mida õppisime:** mida tiim nüüd tarkvaraarendusest teisiti mõistab.

Iga õppija esitleb vähemalt ühte release'i või otsust.

<!-- Esitlus ei ole kõigi failide ülevaade. Sellel on kolm osa. Esiteks probleem: kelle oma ja millises olukorras. Teiseks ajajoon: kuidas arusaam muutus. Siin on kõige väärtuslikum vähemalt üks muutunud otsus, sest see näitab, et tiim õppis. Otsuse muutmine ei ole läbikukkumine, see tähendab uut infot. Kolmandaks järeldus: mida tiim nüüd tarkvaraarendusest teisiti mõistab. Iga õppija esitleb vähemalt ühte release'i või otsust. Jagage täna tiimis ära, kes millist osa esitleb, siis on kahe nädala jooksul selge, kes mida ette valmistab. -->

---

## 7. Viimane kohtumine 17.12

Tiimi repos:

- harjutuse vastus ja Issue failis `decisions/005-kasutuselevott-ja-areng.md`
- ajajoon `releases/ajajoon.md`
- järeldused: vähemalt üks muutunud otsus ja üks AI kasutamise juhtum koos kontrolliga
- release `v1.0.0`

Iga õppija: oma osa esitlusest, PR ja ülevaatus, refleksioon.

[Kodutöö 5 ja esitluse juhend](homework.md)

<!-- Release v0.4.0 jääb ära. Tänane harjutus läheb otse lõplikku release'i v1.0.0. Tiimi repos peab 17.12 olema: harjutuse vastus koos Issue'ga, ajajoon, järeldused ja release v1.0.0. Järeldustes on vähemalt üks muutunud otsus ja üks AI kasutamise juhtum: mida AI tegi, kuidas tulemust kontrollisite ja kas sellest oli kasu. Iga õppija teeb oma osa esitlusest, PR-i ja kaaslase töö ülevaatuse ning kirjutab lõpprefleksiooni. Esitlus on 17.12 samal ajal kui seminarid, lisaks on lühike mõistete test. Täpne juhend on kodutöö failis. -->

---

## Hindamine

Nagu varasemates kodutöödes:

- sisukus
- osavõtt: commit'id näitavad, kui palju keegi panustas
- refleksioon

Sisuta commit'id, mis on tehtud ainult arvu pärast, ei loe.

<!-- Hindamine on sama mis varasemates kodutöödes: sisukus, osavõtt ja refleksioon. Commit'ide arv on osavõtu märk: selle põhjal on näha, kui palju keegi panustas. Aga commit'ide arv ei ole eesmärk. Kui commit'e on tehtud ainult arvu pärast, ilma sisuta, ei loe need midagi. Hea commit teeb ühe sisulise muudatuse ja selle sõnum ütleb, mis muutus. See aitab ka teid ennast: samadest commit'idest koostate ajajoone. -->

---

## Tänased mõisted eksami testiks

release ja avaldamine · keskkond · tagasipööramine · väljund, tulemus ja mõju · edevusmõõdik · järgmine ring · `git tag`

Test eeldab seletust oma sõnadega ja oma projekti näidet.

<!-- Mõistete test on lühike ja individuaalne. Selles on ainult mõisted, mida seminarides või kodutöödes on päriselt käsitletud. Tänased mõisted on sellel slaidil. Test ei eelda definitsioonide pähe õppimist. See küsib, mis mõiste on oma sõnadega ja mida see teie projektis tähendas. Näiteks: mis vahe on release'il ja avaldamisel, või miks külastuste arv on edevusmõõdik. Kes on seminarides ja kodutöödes kaasa töötanud, saab sellega hakkama. -->
