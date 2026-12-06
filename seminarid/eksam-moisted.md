# Eksami mõistete test: läbitud mõisted

Õpetaja töömaterjal testi koostamiseks. Koostatud 3.12.2026 seminaride 1–5 slaidide, juhendite ja kodutööde ning seminaride 2–4 salvestuste põhjal.

Testis on ainult mõisted, mida on seminarides või kodutöödes käsitletud ([eksami juhend](eksam-esitlus.md)). Seepärast on iga mõiste juures märgitud, kuidas õppija sellega kokku puutus.

## Tähised

| Tähis | Tähendus |
|---|---|
| **T** | Käsitleti tunnis. Seminari 1 puhul slaidide ja juhendi järgi, seminaride 2–4 puhul on see salvestusega kinnitatud. |
| **M** | Ainult materjalis (slaidid, juhend). Salvestuse järgi tunnis ei käsitletud. |
| **S** | Ainult tunnis suuliselt, materjalis puudub. |
| **K** | Kodutöös harjutati. |
| **U** | Kodutöös paluti ise uurida või oma sõnadega selgitada. |
| **P** | Seminar 5 (3.12), plaanitud. Kinnita pärast seminari. |

Seminari number on sulgudes: (1), (2) jne.

## Soovitatud tuum

Need mõisted on tunnis käsitletud, enamasti mitmes seminaris, ja neid on kodutöös harjutatud. Need sobivad testi kõige paremini.

- **Tarkvara ja arendus:** programm ja tarkvara, tarkvaraarendus ≠ programmeerimine, elutsükkel ja selle etapid, elutsükkel kui ring.
- **Tööviisid:** kosemudel ja agiilne arendus, iteratiivne arendus, MVP, Kanban.
- **Rollid:** roll ja inimene, tooteomanik, projektijuht, release manager, testija.
- **Probleem ja nõuded:** kasutajalugu, kontrolltingimus, funktsionaalne ja mittefunktsionaalne nõue (kvaliteediomadus).
- **Kvaliteet ja vead:** testjuhtum, viga, silumine, koodi ülevaatus, kompromiss.
- **Risk:** eeldus, risk, maandus, riskikaart, vastutaja kui roll.
- **Töö planeerimine:** Issue, backlog, ajahinnang ja tegelik aeg, WIP-piirang, blokeerija.
- **Otsused:** otsuste logi, otsuse muutmine ei ole läbikukkumine.
- **Töövahendid:** IDE, terminal ja käsukest, Markdown.
- **Git ja GitHub:**
  - Git ja GitHub, repositoorium, kloonimine;
  - commit, push ja pull;
  - haru, pull request, ülevaatus ja merge;
  - merge-konflikt, `git log`, `git diff`, `git restore`;
  - tag ja release.
- **Seminar 5 (P):** release ja avaldamine, keskkond, tagasipööramine, väljund, tulemus ja mõju, edevusmõõdik, järgmine ring.

Seminaride 4 ja 5 viimasel slaidil on õpetaja enda loetelu „Tänased mõisted eksami testiks”. Ülaltoodud tuum sisaldab mõlemat loetelu.

## 1. Tarkvara ja tarkvaraarendus

| Mõiste | Selgitus | Kus |
|---|---|---|
| programm | Käskude kogum, mis täidab ühe kindla ülesande, näiteks kalkulaator. | (1) T |
| tarkvara | Programmist laiem mõiste. Tarkvara alla kuuluvad ka andmed, seadistused, dokumentatsioon ja teegid, mida programm vajab. | (1) T |
| süsteemitarkvara, rakendustarkvara, veebirakendus, sardtarkvara | Süsteemitarkvara paneb arvuti tööle, näiteks operatsioonisüsteem. Rakendustarkvaraga teeb inimene oma tööd, näiteks kirjutab teksti. Veebirakendus töötab brauseris. Sardtarkvara on peidetud seadme sisse, näiteks pesumasinasse või autosse. | (1) T |
| „minu arvutis töötab” | See, et lahendus töötab arendaja arvutis, ei tähenda veel, et see töötab kasutaja juures või lahendab tema probleemi. | (1) T |
| tarkvaraarendus ≠ programmeerimine | Koodi kirjutamine on ainult üks osa. Enne seda uuritakse probleemi, pannakse paika nõuded ja kavandatakse lahendus. Pärast seda testitakse, avaldatakse ja hooldatakse. | (1) T, (1) K |
| tarkvaraarendus on meeskonnatöö | Tarkvara teeb tavaliselt meeskond, kus igaühel on oma roll. Otsused ja vastutus jäävad inimestele ka siis, kui tööd aitab teha AI. | (1) T, (1) K, (4) S |
| tarkvaraarenduse eesmärk | Tarkvara eesmärk on lahendada kellegi päris probleem. Tarkvara on üks võimalik lahendus, aga mitte alati parim. | (2) T |

## 2. Elutsükkel ja tööviisid

| Mõiste | Selgitus | Kus |
|---|---|---|
| tarkvaraarenduse elutsükkel (SDLC) | Etapid, mille tarkvara läbib: probleem ja vajadused, planeerimine ja nõuded, disain, arendamine, testimine, avaldamine, kasutamine ja hooldus ning tagasiside. | (1) T, (2) T, (3) T, (5) P |
| elutsükkel on ring | Pärast avaldamist tuleb kasutajatelt tagasiside ja sellest algab uus arendusring. Tarkvara ei ole kunagi päris valmis. | (1) T, (5) P |
| kosemudel (Waterfall) | Etapid tehakse kindlas järjekorras ükshaaval: kõigepealt kõik nõuded, siis kogu disain ja nii edasi. Kasutaja näeb tulemust alles lõpus. | (1) T, (1) K, (2) T, (3) T |
| agiilne arendus | Töö tehakse väikeste osade kaupa ja tagasisidet küsitakse sageli. Kui selgub midagi uut, muudetakse plaani. Tähtis on koostöö kliendiga ja meeskonnas. | (1) T, (1) K, (2) T, (2) U, (3) T |
| kosemudeli ja agiilse arenduse sobivus | Kui nõuded on algusest selged ja ei muutu, sobib kosemudel. Kui nõuded on ebaselged või muutuvad, sobib agiilne arendus. | (1) T, (2) S, (3) T, (3) K |
| iteratiivne ja inkrementaalne arendus | Iteratiivne: sama lahendust parandatakse korduvate ringidega. Inkrementaalne: tervik kasvab tükkhaaval ja iga lisatud osa on kohe kasutatav. | (1) T, (3) T |
| MVP | Minimaalne toimiv toode (minimum viable product). Väikseim versioon, millega saab kontrollida, kas idee töötab. See ei ole poolik ega katkine toode. | (1) T, (2) S, (3) T |
| Scrum | Agiilne raamistik, kus töö käib lühikeste sprintidena ja meeskonnas on kindlad rollid. | (1) U, (2) U, (3) T põgusalt |
| sprint | Scrumis lühike kindla pikkusega tööperiood, tavaliselt 1–4 nädalat. Lõpus on valmis midagi, mida saab näidata. | (3) M |
| Kanban | Töö on tahvlil kaartidena näha. Kaardid liiguvad veergudes vasakult paremale, nii et kogu meeskond näeb, mis on tegemata, pooleli ja valmis. | (1) U, (2) T, (3) T |

## 3. Rollid

| Mõiste | Selgitus | Kus |
|---|---|---|
| roll | Roll on vastutus ja vaatenurk, mitte inimene. Ühel inimesel võib olla mitu rolli. | (2) T, (3) T |
| rollivahetus | Kui rollid vahetuvad, näeb sama tööd ja otsust uue nurga alt. Kursusel vahetuvad rollid seminarist seminari. | (3) T, (4) T |
| tellija | Klient, kes tarkvara tellib ja selle eest maksab. Tema määrab eesmärgi, eelarve ja piirangud. | (1) T, (2) T |
| tootejuht / tooteomanik | Esindab meeskonnas kliendi ja kasutaja vajadust. Otsustab, milline töö on kõige tähtsam ja tehakse esimesena. | (2) T, (3) T, (3) K |
| projektijuht | Jälgib, et töö liiguks ja tähtajad peaksid. Märkab, kui töö jääb toppama, ja aitab takistuse eemaldada. | (2) T, (3) T |
| ärianalüütik | Uurib, kuidas organisatsioon töötab ja mis reeglid kehtivad. Paneb kirja, mida süsteem peab tegema. | (2) T, (3) T |
| UX-disainer, UI-disainer | UX-disainer mõtleb, kuidas kasutaja süsteemiga oma eesmärgini jõuab. UI-disainer kujundab, kuidas ekraan välja näeb. | (2) T, (3) T, UI (2) S |
| tarkvaraarhitekt | Kavandab, millistest suurematest osadest süsteem koosneb ja kuidas need omavahel suhtlevad. | (2) T, (3) T |
| tarkvaraarendaja | Kirjutab koodi, mis muudab kavandi töötavaks tarkvaraks. | (2) T, (3) T |
| testija / kvaliteedispetsialist | Mõtleb välja, kuidas kontrollida, et süsteem teeb seda, mida peab. Siis kontrollib seda ja kirjutab leitud vead üles. | (2) T, (3) T, (4) S |
| käitaja / DevOps-spetsialist | Viib tarkvara kasutajateni, jälgib, et see töötaks, ja tegutseb, kui midagi läheb katki. | (2) T, (3) T, (4) T |
| release manager | Paneb etapi lõpus tiimi töö kokku release'iks ja kirjutab release notes'i. | (2) T, (3) T, (2–5) K |

## 4. Probleem ja nõuded

| Mõiste | Selgitus | Kus |
|---|---|---|
| kliendi briif | Kliendi lühike ja sageli ebamäärane kirjeldus sellest, mida ta tahab. Briif on uurimise algus, mitte valmis nõue. | (2) S, (3) S |
| kasutajaintervjuu, vaatlus | Intervjuus küsitakse, kuidas kasutaja viimati asja päriselt tegi, mitte mida ta arvab või tahaks. Vaatlusel jälgitakse, kuidas ta seda teeb. | (2) T, (2) K |
| tõend, tõlgendus, oletus | Tõend on see, mida nägime või kuulsime. Tõlgendus on see, mida me sellest järeldame. Oletus on väide, mida pole veel kontrollitud. | (2) M, (2) K; tõend (3) T |
| probleemiväide | Üks lause, mis ütleb, kellel, millises olukorras ja miks on raske. Näiteks: „Sessioonõppe tudengil on raske leida järgmist koolipäeva, sest tunniplaan avaneb tänase päeva vaates.” | (2) M |
| probleemikandidaat | Võimalik probleem, mida pole veel kontrollitud. Tiim uurib mitut kandidaati ja valib neist ühe. | (2) T, (2) K |
| valideerimine | Oletuse kontrollimine infoga, mis ei tule meilt endilt, näiteks kasutajatelt või andmetest. | (2) M, (2) K |
| lähteülesanne | Kokkuvõte valitud probleemist: kes on kasutaja, mis teda takistab, mis on selle mõju, mida lahendus hõlmab ja millised on piirangud. | (2) M, (2) K |
| persona | Väljamõeldud, aga uuringule tuginev kirjeldus tüüpilisest kasutajast. Aitab meeles pidada, kelle jaoks lahendust tehakse. | (3) S |
| kasutaja teekond | Sammud, mida kasutaja teeb oma eesmärgini jõudmiseks. Teekonnale märgitakse kohad, kus ta jääb hätta. | (2) T, (3) T, (3) K |
| kasutajalugu | Vajadus kasutaja vaatest kujul „Kasutajana soovin …, et …”. Ütleb, kes mida vajab ja miks. | (3) T, (3) K |
| kontrolltingimus | Tingimus, mille järgi saab kontrollida, kas kasutajalugu on täidetud. Näiteks „järgmine koolipäev on näha ilma kerimata”. | (3) T, (3) K, (4) T |
| funktsionaalne nõue | Ütleb, mida süsteem peab tegema. Näiteks „süsteem näitab valitud kursuse järgmist koolipäeva”. | (3) T, (4) T |
| epic, alampilet | Epic on suur töö, mida ei saa teha korraga, näiteks „tudeng näeb oma isiklikku tunniplaani”. See jagatakse väiksemateks Issue'deks ehk alampiletiteks, näiteks „kursuse valik”, „nädalavaade” ja „muudatuste märge”. Igaüks neist on paari tunni töö ja selle saab eraldi valmis teha ja üle vaadata. Epic on valmis, kui kõik alampiletid on valmis. | (2) S, (3) S |

## 5. Süsteemi kontseptsioon

Seminaris 3 jäi see osa ajapuudusel peaaegu käsitlemata. Õppijad tegid selle osa kodutöös materjali põhjal.

| Mõiste | Selgitus | Kus |
|---|---|---|
| süsteemi kontseptsioon | Lühike kirjeldus sellest, mis süsteem see on, kellele see on mõeldud ja kuidas see põhimõtteliselt töötab. Tehakse enne detailset kavandamist. | (3) T, (3) K |
| välised sõltuvused | Süsteemid väljaspool meie oma, millest meie lahendus sõltub, näiteks ÕIS või kooli tunniplaani andmed. Kui need muutuvad, mõjutab see ka meid. | (3) M, (3) K, (4) T |

## 6. Kvaliteet ja testimine

| Mõiste | Selgitus | Kus |
|---|---|---|
| töötamine ≠ kvaliteet | Süsteem võib teha seda, mida peab, ja olla ometi aeglane, raskesti kasutatav või ebaturvaline. | (1) T, (4) T |
| kvaliteediomadus ehk mittefunktsionaalne nõue | Ütleb, kui hästi ja millistel tingimustel süsteem töötab. Näiteks „leht avaneb telefonis 2 sekundiga”. | (4) T, (4) K |
| kvaliteediomaduste liigid | Kasutatavus: kas on lihtne kasutada. Jõudlus: kas on piisavalt kiire. Töökindlus: kas töötab ka siis, kui midagi läheb valesti. Andmete õigsus: kas andmed on õiged. Hooldatavus: kas süsteemi on lihtne muuta. | (4) T |
| ebamäärane ja mõõdetav nõue | „Leht peab olema kiire” on ebamäärane, sest seda ei saa kontrollida. „Leht avaneb 4G-võrgus 2 sekundiga” on mõõdetav. | (4) T, (4) K |
| piiri allikas | Mõõdetava nõude arv peab kuskilt tulema: uuringust, standardist või kasutajate ootusest. Peast võetud arv ei ole põhjendatud. | (4) T, (4) U |
| kvaliteedi vaatenurgad | Kvaliteeti hindavad kasutaja, organisatsioon, arendaja, käitaja ja ühiskond, igaüks oma pilguga. Mis on ühele hea, võib teisele olla halb. | (4) T |
| kompromiss (trade-off) | Teadlik otsus loobuda ühest asjast teise nimel, näiteks mugavusest turvalisuse pärast. Hea kompromiss on kirja pandud koos põhjusega. | (4) T, (4) K |
| ligipääsetavus | Süsteemi saavad kasutada ka need, kes kasutavad ekraanilugejat või ainult klaviatuuri, ja need, kellel on väike ekraan või aeglane võrk. | (4) T |
| privaatsus, andmete minimeerimine | Kogutakse ainult neid andmeid, mida on päriselt vaja. Tuleb teada, kes neid näeb ja kui kaua neid hoitakse. | (4) T |
| testimine | Kontrollimine, kas süsteem teeb kindlates tingimustes seda, mida oodatakse. Oodatud tulemust võrreldakse tegelikuga. | (3) T, (4) T |
| testjuhtum | Kirjeldus, kuidas üht asja testida: millest alustatakse (eeldused), mida tehakse (sammud) ja mis peab juhtuma (oodatud tulemus). | (4) T, (4) K |
| vea olukorra testimine | Testitakse ka seda, mis juhtub, kui midagi läheb valesti: sisend on tühi, võrk katkeb või andmeid pole. | (4) T, (4) K |

## 7. Viga, silumine ja ülevaatus

| Mõiste | Selgitus | Kus |
|---|---|---|
| viga (bug) | Süsteem käitub teisiti, kui oodati. | (4) T, (4) K |
| silumine (debugging) | Vea põhjuse otsimine. Kõigepealt kordad viga, siis kitsendad, kus see tekib, ja lõpuks kontrollid oma oletust põhjuse kohta. | (1) T, (4) T, (4) K |
| vea kirjeldus | Hea vea kirjeldus ütleb, mis olukorras viga tekkis, mida oodati, mis tegelikult juhtus ja kuidas viga uuesti esile kutsuda. | (4) K |
| koodi ülevaatus (code review) | Kaaslane loeb sinu muudatuse läbi enne, kui see põhiharuga ühendatakse. Nii leitakse vigu ja teadmine levib tiimis. | (1) K, (2) T, (4) T, (4) K |
| hea ülevaatuskommentaar | Ütleb konkreetselt, mis on hästi või mida muuta, või esitab küsimuse. „Korras” või „hea” üksi ei aita. | (4) T, (4) K |

## 8. Risk ja sõltuvused

| Mõiste | Selgitus | Kus |
|---|---|---|
| eeldus | Väide, mida peame tõeseks, kuigi pole seda kontrollinud. Näiteks „tunniplaani andmed on alati ajakohased”. | (4) T, (4) K |
| riskantne oletus | Kontrollimata oletus, mille valeks osutumisel lahendus ei tööta. Selline oletus tuleb kontrollida esimesena. | (3) T |
| risk | Mis võib juhtuda, kui eeldus ei pea paika, ja kui halb see oleks. | (4) T, (4) K |
| maandus | Tegevus, mis vähendab riski tõenäosust või selle mõju. | (4) T, (4) K |
| riskikaart | Ühe riski kirjeldus kindlas vormis: mis juhtub, kui suur on mõju ja tõenäosus, kuidas seda märkame, kuidas maandame ja kes vastutab. | (4) T, (4) K |
| vastutaja on roll | Igal riskil on vastutajaks konkreetne roll, näiteks testija. „Meeskond” ei sobi, sest siis ei vastuta tegelikult keegi. | (4) T, (4) K |
| kolmas osapool / sõltuvus | Midagi, mida meie ei tee, aga millest lahendus sõltub: teek, pilveteenus, andmestik või AI-mudel. Kui see muutub või kaob, mõjutab see meid. | (4) T, (4) K |
| tagasipööramine (rollback) | Kui uus versioon teeb asja katki, taastatakse eelmine töötav versioon. | (4) M, (5) P |

## 9. Töö planeerimine

| Mõiste | Selgitus | Kus |
|---|---|---|
| Issue / pilet | Üks tööülesanne GitHubis. Sellel on pealkiri, kirjeldus, vastutaja ja ajahinnang. | (1) T, (2) T, (2–4) K |
| vastutaja (assignee) | Inimene, kellele Issue on määratud ja kes selle ära teeb. | (2) T, (3) K |
| valmisoleku tingimus | Ütleb ette, millal Issue loetakse valmis. Nii ei teki hiljem vaidlust, kas töö on tehtud. | (2) M, (2) K |
| Kanbani veerud | Backlog (tegemata), In progress (pooleli), Review (ülevaatusel) ja Done (valmis). Kaart liigub töö käigus veerust veergu. | (2) T, (2–4) K |
| GitHub Projects | GitHubi tahvel, kus tiimi Issue'd on kaartidena näha. Kursusel kasutatakse seda Kanbani tahvlina. | (1) T, (2) T |
| backlog | Tegemata tööde nimekiri, kus kõige tähtsam töö on kõige üleval. | (2) S, (3) M, (3) K, (4) T |
| ajahinnang ja tegelik aeg | Enne tööd hinnatakse, mitu tundi see võtab, ja pärast pannakse kirja tegelik aeg. Erinevusest õpitakse paremini plaanima. | (2) M, (3) K, (4) T, (4) K |
| WIP-piirang | Piirang, mitu tööd võib korraga pooleli olla. Kui korraga on pooleli vähem, saavad tööd kiiremini valmis. | (2) M, (3) M, (4) T |
| blokeerija (blocker) | Takistus, mille tõttu töö ei saa edasi minna, näiteks ootab see teise töö valmimist. | (4) T |

## 10. Avaldamine ja tagasiside (seminar 5)

| Mõiste | Selgitus | Kus |
|---|---|---|
| release vs avaldamine (deployment) | Release fikseerib versiooni: mis on valmis ja mis muutus. Avaldamine viib versiooni päris kasutajateni. | (5) P |
| keskkond | Koht, kus tarkvara töötab. Arenduskeskkond on arendaja arvutis, testkeskkonnas proovitakse muudatust ja toodangukeskkonnas kasutavad seda päris kasutajad. | (5) P; testkeskkond (2) S, (4) S |
| tagasipööramise tingimus | Enne avaldamist pannakse kirja, millal uus versioon võetakse maha ja eelmine taastatakse. Nii ei pea seda otsustama paanikas. | (5) P |
| väljund, tulemus, mõju | Väljund on see, mida tegime. Tulemus on see, mida inimene saab nüüd teisiti teha. Mõju näitab, kas algne probleem vähenes. | (5) P |
| edevusmõõdik ja otsustusmõõdik | Edevusmõõdik on number, mis näeb hea välja, aga ei aita otsustada, näiteks külastuste arv. Otsustusmõõdik aitab otsustada, mida edasi teha. | (5) P |
| järgmine ring: parandus vs uus uurimine | Kui lahendus ei tee seda, mida pidi, parandatakse lahendust. Kui lahendus töötab, aga probleem ei kao, uuritakse probleemi uuesti. | (5) P |

## 11. Töövahendid ja arenduskeskkond

| Mõiste | Selgitus | Kus |
|---|---|---|
| arenduskeskkond | Kõik töövahendid ja seadistused, mida arendaja oma arvutis vajab, näiteks redaktor, terminal ja Git. | (1) T, (1) K |
| tekstiredaktor, koodiredaktor, IDE | Tekstiredaktoriga kirjutatakse lihtsalt teksti. Koodiredaktor aitab koodi kirjutada, näiteks värvib süntaksi. IDE (Integrated Development Environment) koondab ühte kohta koodi kirjutamise, käivitamise, silumise ja versioonihalduse. | (1) T, (1) K |
| VS Code, Source Control | VS Code on kursusel kasutatav koodiredaktor. Source Control on selle vaade, kus näeb muudatusi ning saab teha commit'i ja vahetada haru ilma terminalita. | (1) T, (2) T, (4) S |

## 12. Terminal

| Mõiste | Selgitus | Kus |
|---|---|---|
| terminal, käsukest (shell) | Terminal on aken, kuhu kirjutatakse tekstikäske. Käsukest on programm, mis neid käske tõlgendab ja täidab. | (1) T, (1) K |
| Bash, Zsh, PowerShell, Git Bash | Levinud käsukestad ehk programmid, mis täidavad terminali kirjutatud käske. Bash ja Zsh on Linuxis ja macOS-is, PowerShell Windowsis. Kursusel kasutatakse Windowsis Git Bashi. | (1) T |
| `pwd`, `ls` | Terminali käsud. `pwd` näitab, millises kaustas oled. `ls` näitab, mis selles kaustas on. | (1) T, (1) K, (2) T |
| terminal ≠ Git ≠ GitHub | Terminal on koht, kuhu käske kirjutada. Git on programm, mida terminalis kasutatakse. GitHub on veebisait, kus repod asuvad. | (1) T |

## 13. Git

| Mõiste | Selgitus | Kus |
|---|---|---|
| versioonihaldus | Failide muudatuste ajaloo hoidmine. Näeb, kes mida muutis, ja vajaduse korral saab vanema seisu tagasi. | (1) T, (2) S |
| Git vs GitHub | Git on versioonihalduse programm, mis töötab sinu arvutis. GitHub on veebiplatvorm, kus repod asuvad ja tiim teeb koostööd. | (1) T, (1) K, (2) S |
| repositoorium; kohalik ja kaug-repositoorium | Projekti kaust koos kogu muudatuste ajalooga. Kohalik repo on sinu arvutis, kaug-repo GitHubis. | (1) T, (2) T |
| clone vs fork | Clone teeb repost koopia sinu arvutisse. Fork teeb repost uue koopia GitHubis sinu kontole. | (1) T, (2) T |
| commit | Salvestatud muudatus koos sõnumiga, mis ütleb, mis muutus. Commit'idest tekib projekti ajalugu. | (1) T, (2) T, (1–4) K |
| üks commit = üks loogiline muudatus | Iga commit sisaldab ühte terviklikku muudatust. Eesmärk on loetav ajalugu, mitte võimalikult palju commit'e. | (2) T, (3) T, (5) P |
| commit'i sõnum | Hea sõnum ütleb lühidalt, mis muutus, näiteks „Add timetable problem candidates”. „fix” või „muudatused” ei ütle midagi. | (1) T, (2) T, (4) T |
| `git add`, ettevalmistusala (staging) | Giti käsk, mis kirjutatakse terminali. `git add` valib, millised muudatused lähevad järgmisse commit'i. Valitud muudatused ootavad ettevalmistusalas. | (1) U, (2) T |
| push, pull | Giti käsud, mis kirjutatakse terminali. `git push` saadab sinu commit'id GitHubi. `git pull` toob teiste muudatused GitHubist sinu arvutisse. | (1) T, (2) T |
| salvestamine vs commit vs push | Salvestamine kirjutab faili arvutisse. Commit paneb muudatuse Giti ajalukku sinu arvutis. Push saadab selle GitHubi, kus teised seda näevad. | (1) T, (1) K |
| `git status` | Giti käsk, mis kirjutatakse terminali. Näitab, millises harus oled ja millised failid on muutunud või commit'i jaoks valitud. | (1) U, (2) M |
| haru (branch), peaharu | Eraldi tööliin, kus saad muudatusi teha teisi segamata. Peaharu (`main`) peab alati töötama. | (1) K, (2) T |
| `git switch` / `git checkout` | Giti käsud, mis kirjutatakse terminali. `git switch` viib sind teise harusse. `git checkout` on sama käsu vanem kuju. | (1) K, (2) T |
| merge | Ühe haru muudatuste liitmine teise haruga, tavaliselt põhiharuga. | (1) K, (2) T |
| merge-konflikt | Tekib, kui kaks haru muutsid sama faili samas kohas. Git ei oska valida, kumb jääb, ja selle otsustab inimene. | (2) T, (3) T põgusalt, (3) K, (4) T |
| `git log --oneline` | Giti käsk, mis kirjutatakse terminali. Näitab commit'ide ajalugu, iga commit ühel real. | (4) T, (5) P |
| `git diff` | Giti käsk, mis kirjutatakse terminali. Näitab, mis on failides muutunud võrreldes viimase commit'iga. | (1) K, (4) T |
| `git restore` | Giti käsk, mis kirjutatakse terminali. Tühistab faili commit'imata muudatused ja viib faili tagasi viimase commit'i seisu. | (4) T, (4) K vabatahtlik |
| tag | Silt, mis märgib kindlat commit'i, tavaliselt versiooni, näiteks `v0.2.0`. | (2) T, (3) S, (5) P |

## 14. GitHubi koostöö

| Mõiste | Selgitus | Kus |
|---|---|---|
| töövoog Issue → haru → commit → push → PR → ülevaatus → merge | Iga töö jaoks luuakse Issue ja tehakse haru. Muudatused commit'itakse ja push'itakse. Siis avatakse PR, kaaslane vaatab selle üle ja töö ühendatakse põhiharuga. | (1) K, (2) T, (3) K |
| pull request (PR) | Palve vaadata sinu haru muudatused üle ja ühendada need põhiharuga. PR-is toimuvad ülevaatus ja arutelu. | (1) K, (2) T, (3) T |

## 15. Release ja dokumenteerimine

| Mõiste | Selgitus | Kus |
|---|---|---|
| release / GitHub Release | Projekti versioon kindlal hetkel, millel on number ja kirjeldus. GitHubis luuakse see tag'i põhjal. | (1) T, (2) T, (2–5) K |
| release notes | Release'i kirjeldus: mis on valmis, mis otsustati, mis on lahtised küsimused ja kuidas ajahinnangud läksid kokku tegeliku ajaga. | (2) M, (2–4) K |
| release'ide ajajoon | Release'ide kaupa lugu sellest, kuidas tiimi arusaam muutus: mida arvasime, mis muutis arusaama ja mida otsustasime. | (5) P, (5) K |
| otsuste logi / otsusefail | Iga olulise otsuse kohta on fail: mis valiti, millised olid alternatiivid ja miks valiti just see. Hiljem näeb, miks midagi tehti. | (1) T, (3) T, (4) T, (2–5) K |
| otsuse muutmine ei ole läbikukkumine | Kui uus info muudab olukorda, tehakse uus otsus, mis viitab vanale. See on arenduse normaalne osa, mitte viga. | (4) T, (5) P |
| refleksioon | Lühike tagasivaade oma tööle: mida tegin, mis õnnestus, mida õppisin ja mida teeksin teisiti. | (1) T, (2) T, (1–5) K |
| README | Repo avaleht. Ütleb, mis projekt see on, kes selles osalevad ja kust mida leida. | (1) T, (2) T |
| Markdown | Lihtne märgistuskeel, millega kirjutatakse pealkirju, loendeid ja linke tavalise tekstina. GitHub näitab teksti vormindatult. | (1) T, (1) K |

## 16. AI tarkvaraarenduses

| Mõiste | Selgitus | Kus |
|---|---|---|
| AI toetab kogu elutsüklit | AI-d saab kasutada igas etapis: uurimisel, nõuete sõnastamisel, kavandamisel, programmeerimisel, testimisel ja dokumenteerimisel. | (1) T, (3) T |
| AI on abiline, mitte vastutaja | AI võib eksida. Tulemust tuleb kontrollida ja vastutus jääb inimesele. | (1) T, (3) S, (4) T |
| tundlik info AI-s | AI-le ei anta paroole, võtmeid, isikuandmeid ega konfidentsiaalset infot. | (1) T, (2) M |
| AI väljund ei ole tõend | Kui AI ütleb, et kasutajatel on mingi probleem, pole see tõend. Tõend tuleb päris kasutajatelt. | (2) M, (3) M |
| AI-agent | AI, mis ei ainult vasta, vaid teeb ise samme: loeb faile, käivitab käske ja muudab koodi. | (3) T |
| AI kasutamise dokumenteerimine | Kirja pannakse, milleks AI-d kasutati, kuidas tulemust kontrolliti ja kas sellest oli kasu. | (2–5) K |

## 17. Litsentsid

Seminaris 2 jäid litsentsid salvestuse järgi käsitlemata ja seminaris 4 käsitleti neid põgusalt. Testis ainult üldtasemel, litsentsitüüpe (MIT, GPL, CC BY) ei küsita.

| Mõiste | Selgitus | Kus |
|---|---|---|
| litsents | Luba, mis ütleb, kuidas teise inimese koodi, pilti või teksti tohib kasutada, muuta ja jagada. | (2) M, (4) T põgusalt, (4) U |
| avalik repo ≠ kasutusluba | See, et kood on GitHubis kõigile näha, ei tähenda, et seda tohib vabalt kasutada. Seda ütleb litsents. | (2) M |

## Ettevaatust testis

- **Ainult materjalis (M)** olevaid mõisteid tunnis ei käsitletud. Nendega võis õppija kokku puutuda ainult kodutööd tehes või materjali lugedes. Selliseid mõisteid on seminarides 2 ja 3 kõige rohkem: tõend ja tõlgendus, probleemiväide, litsentsid, sprint.
- **Ainult suuliselt (S)** käsitletud mõisteid materjalis ei ole: kliendi briif, persona, epic ja alampilet. Puudujad ei saa neid kusagilt järele vaadata.
- **Kodutöös uurida (U):** Scrum, Kanban, `git status`, `git add` (kodutöö 1), piiri allikas ja litsentsi kontroll (kodutöö 4).
- **Seminar 5** toimub täna. Selle mõisted on plaani järgi; pärast seminari tasub üle vaadata, mis jõuti tegelikult läbi võtta.
- Seminari 3 salvestuses (T1 1:19:48) ütles õppejõud, et eksamil tuleb tõenäoliselt test meetodite ja elutsükli kohta ning et MVP-d peab oskama selgitada.
