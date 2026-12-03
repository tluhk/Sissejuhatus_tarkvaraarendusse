# Õpetaja juhend: seminar 5

## Fookus

Seminarides 2–4 jõudsid tiimid elutsüklis disaini ja testimiseni. Seminar 5 näitab, mis saab edasi: süsteem avaldatakse, kasutajatelt tuleb tagasiside ja sellest algab järgmine arendusring. Elutsükkel on ring, mitte sirge joon.

Release ja tag ei ole uued teemad. Uus on see, et release ei vii veel midagi kasutajani, selleks on avaldamine.

Põhjalikum teooria on konspekti 5. osas (`handbook/05-deployment-and-evolution/`).

## Ajakava

Ajad on soovituslikud.

### I osa, 90 minutit

| Tegevus | Aeg |
|---|---:|
| Projectsi tahvel ja `v0.3.0`, rollivahetus | 15 min |
| Avaldamine: release ja avaldamine, keskkonnad, enne avaldamist, tagasipööramine | 25 min |
| Tagasiside: väljund, tulemus ja mõju, mõõdik, tagasiside allikad | 25 min |
| Järgmine ring: parandus või uus uurimine | 15 min |
| Puhver | 10 min |

### II osa, 90 minutit

| Tegevus | Aeg |
|---|---:|
| Harjutus „Tagasiside tuli, mis nüüd?” | 35 min |
| Tiimid räägivad oma kaardist ja otsusest | 20 min |
| Ajajoon: release notes'ist esitluseni, `git tag` ja `git log` | 15 min |
| Viimane kohtumine 17.12, kodutöö 5 ja hindamine | 15 min |
| Puhver | 5 min |

## Harjutus „Tagasiside tuli, mis nüüd?”

Iga tiim saab väljamõeldud tagasiside oma lahenduse kohta. Tiim vastab neljale küsimusele failis `decisions/005-kasutuselevott-ja-areng.md` ja loob tiimi repos Issue'i.

Kaardid on õppijatele avalikult failis `team-cards.md`, millele viitab õppija juhend (`seminar.md`), nii et tiimid võivad neid juba enne seminari näha. Oodatav suund on ainult siin.

### Kaardid ja oodatav suund

Osa kaarte viib parandusele, osa uue uurimiseni, nii et klass näeb mõlemat juhtumit.

| Tiim | Lahendus | Kaart: „kuu aega pärast avaldamist...” | Oodatav suund |
|---|---|---|---|
| 01 | Nädala ülevaade ja järgmine õppepäev | Ülevaade näitab nädala õppepäevi ja tühjal nädalal järgmist õppepäeva. Aga teisipäeval tõsteti reedene loeng hommikule ja ülevaade näitas veel järgmisel päeval vana aega. Neli tudengit tuli kooli valel ajal. | parandus, seotud tiimi riskiga R4 ja eeldusega E4 |
| 02 | Järgmine koolipäev avavaates | Tugi sai 6 kirja: tunniplaan näitab vale kursuse päevi. Uues telefonis polnud kursus valitud. | parandus, seotud tiimi kompromissiga otsuses 003 |
| 04 | Muudatuste teavitused | Pooled tudengid lülitasid teavitused välja, sest neid tuli ka teiste rühmade kohta. | parandus |
| 06 | Ainult oma eriala ained (Issue #1, probleem 2) | Eriala valik töötab ja nimekirjas on ainult oma eriala ained. Aga kursuse grupivestluses küsitakse sama palju kui enne, mis tund homme on. Mitu tudengit ütles, et ei tea, kust tunniplaani üldse leida. | uus uurimine, seotud tiimi probleemiga 3 (tunniplaani on raske leida) |
| 07 | Valitud vaade jääb meelde | Vaade jääb meelde, aga tudengid jõuavad ikka valesse ruumi, sest valikained on ÕIS-is. | uus uurimine |
| 08 | Kalendrivaade | Enamik tudengeid kasutab ikka oma Google'i kalendrit ja kooli kalendrivaadet ei ava. | uus uurimine |
| 10 | Isiklik tunniplaan | Kool läheb üle uuele tunniplaanisüsteemile ja andmevoog katkeb kahe nädala pärast. | tagasipööramine või lõpetamine |

**Tiim 06.** Tiimi repos on ainult README ja Issue #1 kolme probleemikandidaadiga. Otsusefaile, backlog'i ega release'e pole. Kaart eeldab, et tiim valis probleemi 2. Kui tiim valis tegelikult muu lahenduse, kohanda kaarti tunnis suuliselt. Kaardi mõte on näidata, et lahendus võib töötada, kuigi probleem ei kao. Tiimi oma probleem 3 osutub siin tegelikuks takistuseks.

### Näidisvastus (tiim 02)

1. Avavaade on valmis, aga uues telefonis pole kursus valitud ja tudeng näeb võõraid päevi.
2. Viga on lahenduses. Tiim tegi ise kompromissi, et valik salvestub ainult brauserisse.
3. Issue „Uues seadmes küsi kursust avavaates kohe”, hinnang 2 h. Otsus 005 viitab otsusele 003.
4. Mõõdik: vale kursuse kohta tulnud kirjade arv. Kui see ei vähene, vaatame kompromissi uuesti üle.

### Juhendamine

- Teine küsimus on kõige tähtsam. Kui tiim jääb toppama, küsi: kas lahendus teeb seda, mida pidi? Kui jah, aga probleem ei kadunud, on viga arusaamises.
- Issue luuakse päriselt tiimi repos ja sellel on ajahinnang.
- Vestlusringi lõpus küsi klassilt: kelle kaart viis parandusele ja kelle oma uue uurimiseni? Mis oli vahe?

## Ohukohad

- Õppijad nimetavad väljundit mõjuks. Küsi: „Mis inimese olukorras päriselt muutub?”
- Mõõdikuks valitakse külastuste või kasutajate arv. Küsi, millise otsuse see number võimaldab teha.
- Release'i ja avaldamist peetakse samaks. Release fikseerib versiooni, avaldamine viib selle kasutajateni.
- Ajajoon loetleb iga faili või commit'i. Palu jätta alles ainult sündmused, mis näitavad arusaamise muutust.

## Eksamile üleminek

Viimased 15 minutit kasuta selleks, et tutvustada kodutööd 5, release'i `v1.0.0` ja esitluse ülesehitust. Iga õppija peab 17.12 esitlusel selgitama vähemalt üht otsust või release'i. Kodutöö 5 ja eksamijuhend on üks juhend (`../eksam-esitlus.md`).

Mõistete testi jaoks on läbitud mõistete nimekiri failis [`../eksam-moisted.md`](../eksam-moisted.md). Pärast seminari märgi seal, millised seminari 5 mõisted jõuti tegelikult läbi võtta.
