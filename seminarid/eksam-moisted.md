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
- **Probleem ja nõuded:** soov, probleem ja lahendusidee, kasutajalugu, kontrolltingimus, funktsionaalne ja mittefunktsionaalne nõue (kvaliteediomadus).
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

| Mõiste | Lühiselgitus materjali järgi | Kus |
|---|---|---|
| programm | käskude kogum ühe ülesande täitmiseks | (1) T |
| tarkvara | programmist laiem: kood, andmed, seadistused, dokumentatsioon, teegid | (1) T |
| süsteemitarkvara, rakendustarkvara, veebirakendus, sardtarkvara | tarkvara liigid | (1) T |
| „minu arvutis töötab” | töötamine enda arvutis ei tõesta, et lahendus sobib | (1) T |
| tarkvaraarendus ≠ programmeerimine | programmeerimine on üks osa protsessist | (1) T, (1) K |
| tarkvaraarendus on meeskonnatöö | otsused ja vastutus jäävad inimestele ka AI-ga | (1) T, (1) K, (4) S |
| tarkvaraarenduse eesmärk | lahendada kellegi probleem; tarkvara on üks võimalik lahendus | (2) T |

## 2. Elutsükkel ja tööviisid

| Mõiste | Lühiselgitus | Kus |
|---|---|---|
| tarkvaraarenduse elutsükkel (SDLC) | etapid probleemist hoolduseni | (1) T, (2) T, (3) T, (5) P |
| elutsükkel on ring | tagasiside järel algab uus arendusring | (1) T, (5) P |
| kosemudel (Waterfall) | etapid järjest, tulemus selgub lõpus | (1) T, (1) K, (2) T, (3) T |
| agiilne arendus | väärtused: koostöö, sage tagasiside, plaani kohandamine | (1) T, (1) K, (2) T, (2) U, (3) T |
| kosemudeli ja agiilse arenduse sobivus | valik sõltub nõuete stabiilsusest ja riskist | (1) T, (2) S, (3) T, (3) K |
| iteratiivne arendus | lahendust täpsustatakse korduvate ringidega | (1) T, (3) T |
| inkrementaalne arendus | tervik kasvab kasutatavate osade kaupa | (1) T, (3) M |
| MVP | väikseim kasutatav toode oletuse kontrolliks, mitte katkine toode | (1) T, (2) S, (3) T |
| Scrum | agiilne raamistik sprintide ja rollidega | (1) U, (2) U, (3) T põgusalt |
| sprint | Scrumi ajaliselt piiratud tsükkel | (3) M |
| Scrum master | Scrumi protsessi läbiviija | (2) S, (3) S |
| Kanban | nähtav töövoog tahvlil | (1) U, (2) T, (3) T |
| DevOps | ainult kodutöö video kaudu | (1) U |
| Lean | väärtus, õppimine, raiskamise vähendamine | (3) M |
| agiilse tarkvaraarenduse manifest | dokument, mis selgitab agiilsete meetodite tekkepõhjust | (2) S, (2) U |
| GOV.UK discovery- ja alpha-etapp | uurimine enne ehitamist; riskantsete oletuste katsetamine | (2) M, (3) T |

## 3. Rollid

| Mõiste | Lühiselgitus | Kus |
|---|---|---|
| roll | vastutus ja vaatenurk; ühel inimesel võib olla mitu rolli | (2) T, (3) T |
| rollivahetus | sama otsust nähakse eri vaatenurgast | (3) T, (4) T |
| tellija | klient: eesmärk, eelarve, piirangud | (1) T, (2) T |
| tootejuht / tooteomanik | esindab kliendi vajadust, järjestab töid | (2) T, (3) T, (3) K |
| projektijuht | jälgib tähtaegu ja töö takerdumist | (2) T, (3) T |
| ärianalüütik | uurib reegleid ja süsteemi käitumise ootusi | (2) T, (3) T |
| UX-disainer, UI-disainer | kasutajakogemus; välimus | (2) T, (3) T, UI (2) S |
| tarkvaraarhitekt | kavandab süsteemi suuremad osad ja seosed | (2) T, (3) T |
| tarkvaraarendaja | muudab kavandi töötavaks tarkvaraks | (2) T, (3) T |
| testija / kvaliteedispetsialist | teeb ootused kontrollitavaks ja kontrollib tulemust | (2) T, (3) T, (4) S |
| käitaja / DevOps-spetsialist | avaldab, jälgib ja hoiab süsteemi töös | (2) T, (3) T, (4) T |
| release manager | koondab etapi tulemuse release'iks | (2) T, (3) T, (2–5) K |

## 4. Probleem ja nõuded

| Mõiste | Lühiselgitus | Kus |
|---|---|---|
| soov, probleem, lahendusidee | klient ütleb soovi; probleem on kasutaja takistus; lahendusidee kõrvaldab takistuse | (2) T, (3) S |
| kliendi briif | lühike, ebamäärane soov, mida tuleb täpsustada | (2) S, (3) S |
| kasutajaintervjuu, vaatlus | küsi viimase päris kasutuskorra kohta | (2) T, (2) K |
| tõend, tõlgendus, oletus | mida nägime; mida järeldame; mida pole kinnitatud | (2) M, (2) K; tõend (3) T |
| probleemiväide | „[Kasutajal] on [olukorras] raske …, sest …” | (2) M |
| probleemikandidaat | uurimist vajav võimalik probleem | (2) T, (2) K |
| valideerimine | oletuse kontroll sõltumatu info abil | (2) M, (2) K |
| lähteülesanne | kasutaja, takistus, mõju, ulatus, piirangud | (2) M, (2) K |
| persona | sihtrühma esindaja profiil | (3) S |
| kasutaja teekond | sammud eesmärgini ja kohad, kus kasutaja takerdub | (2) T, (3) T, (3) K |
| kasutajalugu | „Kasutajana soovin …, et …” | (3) T, (3) K |
| kontrolltingimus | mille järgi kontrollime, kas vajadus on täidetud | (3) T, (3) K, (4) T |
| funktsionaalne nõue | mida süsteem teeb | (3) T, (4) T |
| epic, alampilet | suur töö jaguneb väiksemateks | (2) S, (3) S |

## 5. Süsteemi kontseptsioon

Seminaris 3 jäi see osa ajapuudusel peaaegu käsitlemata. Õppijad tegid selle osa kodutöös materjali põhjal.

| Mõiste | Lühiselgitus | Kus |
|---|---|---|
| süsteemi kontseptsioon | mis süsteem, kellele, kuidas põhimõtteliselt töötab | (3) T, (3) K |
| süsteemi piir | mis jääb süsteemi sisse ja mis välja | (3) M, (3) K |
| osalised | kes süsteemiga suhtleb | (3) M, (3) K |
| kõrgtaseme arhitektuur | suuremad osad, nende vastutus ja seosed | (3) M, (3) K |
| välised sõltuvused | välised süsteemid, nt ÕIS | (3) M, (3) K, (4) T |

## 6. Kvaliteet ja testimine

| Mõiste | Lühiselgitus | Kus |
|---|---|---|
| töötamine ≠ kvaliteet | süsteem teeb, mida peab, aga võib olla aeglane või ebaturvaline | (1) T, (4) T |
| kvaliteediomadus ehk mittefunktsionaalne nõue | kui hästi ja millistel tingimustel süsteem töötab | (4) T, (4) K |
| kvaliteediomaduste liigid | kasutatavus, jõudlus, töökindlus, andmete õigsus, hooldatavus | (4) T |
| ebamäärane ja mõõdetav nõue | „kiiresti” vs arv või tingimus, mida saab kontrollida | (4) T, (4) K |
| piiri allikas | arv tuleb uuringust või parameetrist, mitte peast | (4) T, (4) U |
| kvaliteedi vaatenurgad | kasutaja, organisatsioon, arendaja, käitaja, ühiskond | (4) T |
| kompromiss (trade-off) | teadlik ja kirja pandud loobumine | (4) T, (4) K |
| tehniline võlg | kiire tarne jätab korrastamise hilisemaks | (4) M |
| ligipääsetavus | ekraanilugeja, klaviatuur, väike ekraan, aeglane võrk | (4) T |
| privaatsus, andmete minimeerimine | kas andmeid on vaja, kellel on ligipääs, kui kaua neid hoitakse | (4) T |
| testimine | oodatud ja tegeliku tulemuse võrdlus kindlates tingimustes | (3) T, (4) T |
| testjuhtum | eeldused, sammud, oodatud tulemus | (4) T, (4) K |
| kontrolltingimus vs testjuhtum | mis peab olema tõsi vs kuidas seda kontrollida | (4) M |
| vea olukorra testimine | tühi sisend, katkenud võrk | (4) T, (4) K |
| automaattest | testi teeb masin | (3) S, (4) S |
| vastuvõtutest | kas süsteem rahuldab kasutaja vajadust | (4) M |

## 7. Viga, silumine ja ülevaatus

| Mõiste | Lühiselgitus | Kus |
|---|---|---|
| viga (bug) | süsteem käitub teisiti, kui oodati | (4) T, (4) K |
| silumine (debugging) | korda viga, kitsenda põhjust, kontrolli oletust | (1) T, (4) T, (4) K |
| vea kirjeldus | olukord, oodatud ja tegelik tulemus, kuidas viga korrata | (4) K |
| koodi ülevaatus (code review) | kaaslane loeb muudatuse enne ühendamist läbi | (1) K, (2) T, (4) T, (4) K |
| hea ülevaatuskommentaar | konkreetne küsimus, mitte „korras” | (4) T, (4) K |

## 8. Risk ja sõltuvused

| Mõiste | Lühiselgitus | Kus |
|---|---|---|
| eeldus | väide, mida peame tõeseks, kuigi pole seda kontrollinud | (4) T, (4) K |
| riskantne oletus | kontrollimata eeldus, mis võib osutuda valeks | (3) T |
| risk | mis juhtub, kui eeldus ei pea | (4) T, (4) K |
| maandus | tegevus, mis vähendab tõenäosust või mõju | (4) T, (4) K |
| riskikaart | mis juhtub, mõju, tõenäosus, kuidas märkame, maandus, vastutaja | (4) T, (4) K |
| vastutaja on roll | „meeskond” ei ole vastutaja | (4) T, (4) K |
| kolmas osapool / sõltuvus | teek, pilveteenus, andmestik, AI-mudel | (4) T, (4) K |
| tagasipööramine (rollback) | eelmise töötava versiooni taastamine | (4) M, (5) P |

## 9. Töö planeerimine

| Mõiste | Lühiselgitus | Kus |
|---|---|---|
| Issue / pilet | tööülesanne, millel on vastutaja ja tähtaeg | (1) T, (2) T, (2–4) K |
| vastutaja (assignee) | inimene, kellele pilet on määratud | (2) T, (3) K |
| valmisoleku tingimus | millal Issue loetakse valmis | (2) M, (2) K |
| Kanbani veerud | Backlog, In progress, Review, Done | (2) T, (2–4) K |
| GitHub Projects | repoga seotud ühine ülesannete tahvel | (1) T, (2) T |
| backlog | järjestatud nimekiri tegemata töödest | (2) S, (3) M, (3) K, (4) T |
| ajahinnang ja tegelik aeg | hinnangu ja tegeliku aja vahest õpitakse plaanima | (2) M, (3) K, (4) T, (4) K |
| WIP-piirang | korraga pooleli olevat tööd piiratakse | (2) M, (3) M, (4) T |
| blokeerija (blocker) | takistus, mille tõttu töö ei saa edasi minna | (4) T |
| silt `blocked`, „Mark as blocked by” | | (4) M, (4) K |

## 10. Avaldamine ja tagasiside (seminar 5)

| Mõiste | Lühiselgitus | Kus |
|---|---|---|
| release vs avaldamine (deployment) | release fikseerib versiooni; avaldamine viib selle kasutajateni | (5) P |
| keskkond | arendus-, test- või toodangukeskkond | (5) P; testkeskkond (2) S, (4) S |
| tagasipööramise tingimus | kirjutatakse üles enne avaldamist | (5) P |
| väljund, tulemus, mõju | mida tegime; mida inimene saab teisiti teha; kas probleem vähenes | (5) P |
| edevusmõõdik ja otsustusmõõdik | number, mis näeb hea välja, vs number, mis aitab otsustada | (5) P |
| seire | süsteemi pidev jälgimine | (5) P |
| järgmine ring: parandus vs uus uurimine | viga lahenduses vs viga probleemist arusaamises | (5) P |

## 11. Töövahendid ja arenduskeskkond

| Mõiste | Lühiselgitus | Kus |
|---|---|---|
| arenduskeskkond | arendamiseks vajalike töövahendite ja seadistuste kogum | (1) T, (1) K |
| tekstiredaktor, koodiredaktor, IDE | IDE koondab redaktori, käivitamise, silumise ja versioonihalduse | (1) T, (1) K |
| VS Code, laiendused, Source Control | | (1) T, (2) T, (4) S |
| paketihaldur | programmide paigaldamine terminalist | (1) T |
| Node.js, npm | JavaScript väljaspool brauserit; pakettide haldus | (1) T |
| Docker, konteiner | rakendus pakitakse koos käituskeskkonnaga | (1) T |

## 12. Terminal

| Mõiste | Lühiselgitus | Kus |
|---|---|---|
| terminal, käsukest (shell) | tekstikäskude liides; programm, mis käske tõlgendab | (1) T, (1) K |
| Bash, Zsh, PowerShell, Git Bash | levinud käsukestad | (1) T |
| `pwd`, `ls` | praegune kaust, kausta sisu | (1) T, (1) K, (2) T |
| `cd` | kaustade vahel liikumine | (1) U |
| terminal ≠ Git ≠ GitHub | eraldi asjad | (1) T |

## 13. Git

| Mõiste | Lühiselgitus | Kus |
|---|---|---|
| versioonihaldus | ajalugu, millest saab muudatusi taastada | (1) T, (2) S |
| Git vs GitHub | tarkvara vs veebiplatvorm | (1) T, (1) K, (2) S |
| repositoorium; kohalik ja kaug-repositoorium | failid koos ajalooga | (1) T, (2) T |
| clone vs fork | koopia arvutisse vs uus repo GitHubis | (1) T, (2) T |
| commit | tähenduslik salvestatud muudatus koos sõnumiga | (1) T, (2) T, (1–4) K |
| üks commit = üks loogiline muudatus | commit'ide arv ei ole eesmärk | (2) T, (3) T, (5) P |
| commit'i sõnum | ütleb, mis muutus; „fix” ei ütle midagi | (1) T, (2) T, (4) T |
| `git add`, ettevalmistusala (staging) | valib muudatused järgmisse commit'i | (1) U, (2) T |
| push, pull | saadab commit'id GitHubi; toob muudatused GitHubist | (1) T, (2) T |
| salvestamine vs commit vs push | | (1) T, (1) K |
| `git status` | näitab haru ja muudatusi | (1) U, (2) M |
| haru (branch), peaharu | eraldi tööliin; peaharu on alati töötav | (1) K, (2) T |
| `git switch` / `git checkout` | haru vahetamine | (1) K, (2) T |
| merge | haru ühendamine peaharuga | (1) K, (2) T |
| merge-konflikt | kaks haru muudavad sama rida, otsustab inimene | (2) T, (3) T põgusalt, (3) K, (4) T |
| `git log --oneline` | commit'ide ajalugu | (4) T, (5) P |
| `git diff` | commit'imata muudatused | (1) K, (4) T |
| `git restore` | viib faili viimase commit'i seisu | (4) T, (4) K vabatahtlik |
| `git revert` | parandav vastupidine commit | (4) M |
| tag | märgib kindlat commit'i (versioon) | (2) T, (3) S, (5) P |

## 14. GitHubi koostöö

| Mõiste | Lühiselgitus | Kus |
|---|---|---|
| töövoog Issue → haru → commit → push → PR → ülevaatus → merge | | (1) K, (2) T, (3) K |
| pull request (PR) | palve muudatus üle vaadata ja ühendada | (1) K, (2) T, (3) T |
| Approve / Request changes | | (1) K, (2) M |
| `Closes #N` | seob PR-i Issue'ga | (1) K, (2) T |
| organisatsioon | tiimirepode ühine koht | (2) T |
| suhteline link vs täislink | suhteline töötab ainult sama repo sees | (4) T, (4) K |
| GitHub CLI (`gh`) | GitHubi käsureatööriist | (1) T, valikuline |
| HTTPS ja SSH | ühendusviisid; kursusel kasutatakse HTTPS-i | (1) T |

## 15. Release ja dokumenteerimine

| Mõiste | Lühiselgitus | Kus |
|---|---|---|
| release / GitHub Release | versiooni hetkeseis koos kirjeldusega | (1) T, (2) T, (2–5) K |
| versiooninumber v0.1.0 … v1.0.0 | | (2) T |
| release notes | hetkeseis, otsused, lahtised küsimused, ajahinnangute võrdlus | (2) M, (2–4) K |
| release'ide ajajoon | mida arvasime, mis muutis arusaama, mida otsustasime | (5) P, (5) K |
| otsuste logi / otsusefail | valik, alternatiivid, põhjendus | (1) T, (3) T, (4) T, (2–5) K |
| otsuse muutmine ei ole läbikukkumine | uus otsus viitab vanale | (4) T, (5) P |
| refleksioon | mida tegin, mida õppisin | (1) T, (2) T, (1–5) K |
| README | projekti ülevaade | (1) T, (2) T |
| Markdown | lihtne märgistuskeel; kirjeldab struktuuri, mitte kujundust | (1) T, (1) K |
| nimetamise konventsioonid | ilma tühikute ja täpitähtedeta | (2) T |

## 16. AI tarkvaraarenduses

| Mõiste | Lühiselgitus | Kus |
|---|---|---|
| AI toetab kogu elutsüklit | | (1) T, (3) T |
| AI on abiline, mitte vastutaja | tulemust tuleb kontrollida, vastutab inimene | (1) T, (3) S, (4) T |
| tundlik info AI-s | paroole, võtmeid ja isikuandmeid ei sisestata | (1) T, (2) M |
| AI väljund ei ole tõend | AI vastus ei tõenda kasutajaprobleemi | (2) M, (3) M |
| AI-agent | AI, mis teeb ise tööd | (3) T |
| AI kasutamise dokumenteerimine | milleks, kuidas kontrolliti, kas oli kasu | (2–5) K |

## 17. Litsentsid

Seminaris 2 jäid litsentsid salvestuse järgi käsitlemata ja seminaris 4 käsitleti neid põgusalt. Testis ainult üldtasemel.

| Mõiste | Lühiselgitus | Kus |
|---|---|---|
| litsents | luba materjali kasutada, muuta ja jagada | (2) M, (4) T põgusalt, (4) U |
| avalik repo ≠ kasutusluba | | (2) M |
| MIT, GPL, CC BY | lubav, copyleft, viitamisnõudega | (2) M |

## Ettevaatust testis

- **Ainult materjalis (M)** olevaid mõisteid tunnis ei käsitletud. Nendega võis õppija kokku puutuda ainult kodutööd tehes või materjali lugedes. Selliseid mõisteid on seminarides 2 ja 3 kõige rohkem: tõend ja tõlgendus, litsentsid, süsteemi piir ja kõrgtaseme arhitektuur, sprint, Lean.
- **Ainult suuliselt (S)** käsitletud mõisteid materjalis ei ole: persona, agiilse tarkvaraarenduse manifest, epic, release candidate. Puudujad ei saa neid kusagilt järele vaadata.
- **Kodutöös uurida (U):** Scrum, Kanban, DevOps, `cd`, `git status`, `git add` (kodutöö 1), agiilne manifest (seminari 2 suuline korraldus), piiri allikas ja litsentsi kontroll (kodutöö 4).
- **Seminar 5** toimub täna. Selle mõisted on plaani järgi; pärast seminari tasub üle vaadata, mis jõuti tegelikult läbi võtta.
- Seminari 3 salvestuses (T1 1:19:48) ütles õppejõud, et eksamil tuleb tõenäoliselt test meetodite ja elutsükli kohta ning et MVP-d peab oskama selgitada.
