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
| 02 | Järgmine koolipäev avavaates, kursus salvestub brauserisse | Kui kursus on valitud, avaneb leht järgmise koolipäevaga. Aga tudengid vaatavad tunniplaani nii telefonis kui ka arvutis, sh kooli arvutites. Igas uues kohas tuleb kursus uuesti valida. Mitu tudengit kirjutas: „Pean ikka iga kord kursust otsima, midagi ei muutunud.” | parandus, seotud tiimi riskiga R8: kompromiss otsuses 004 ja soovitud tulemus „ilma lisasammudeta” otsuses 001 |
| 04 | Teavitused jälgitava rühma muudatustest | Pooled tudengid lülitasid teavitused välja. Teateid tuli ka nende rühma ainete kohta, mida nad ei võta, ja oma muudatus läks teiste vahel kaduma. | parandus, seotud tiimi lahtise küsimusega „Kas rühmapõhisest jälgimisest piisab?” (otsus 004) |
| 06 | Ainult oma eriala ained (Issue #1, probleem 2) | Eriala valik töötab ja nimekirjas on ainult oma eriala ained. Aga kursuse grupivestluses küsitakse sama palju kui enne, mis tund homme on. Mitu tudengit ütles, et ei tea, kust tunniplaani üldse leida. | uus uurimine, seotud tiimi probleemiga 3 (tunniplaani on raske leida) |
| 07 | Järgmine loeng selgemalt, kursuse nimi nähtav, valikud jäävad meelde | Tunniplaan näitab nüüd kohe järgmist loengut. Aga mitu tudengit kirjutas: „Tunniplaan ütles, et järgmine loeng on kell 14 ruumis 201. Tegelikult oli mul siis valikaine, mida tunniplaanis polnudki.” | uus uurimine, seotud teekonna sammuga 4 ja välja jäetud suunaga B (otsus 003) |
| 08 | Kalendrivaade tabeli asemel | Uus kalendrivaade töötab ja kes selle avas, sai kiiresti ülevaate. Aga enamik tudengeid avas seda ainult paar korda. Üks kirjutas: „Mu Google'i kalendris on ka töö ja trenn. Kooli kalendrit eraldi vaadata on lihtsalt üks koht juures.” | uus uurimine: tudengid ei taha oma kalendrist loobuda, vaid kõike ühes kohas; tiim seda ei kontrollinud |
| 10 | Isiklik tunniplaan Sahtli andmevoost | Kool läheb üle uuele tunniplaanisüsteemile ja Sahtli andmevoog lõpeb kahe nädala pärast jäädavalt. 120 tudengit on oma isikliku tunniplaani juba kinnitanud. | tagasipööramine või lõpetamine; mis saab kinnitatud valikutest (vrd tiimi risk R4, mis eeldab ajutist katkestust) |

**Tiim 06.** Tiimi repos on ainult README ja Issue #1 kolme probleemikandidaadiga. Otsusefaile, backlog'i ega release'e pole. Kaart eeldab, et tiim valis probleemi 2. Kui tiim valis tegelikult muu lahenduse, kohanda kaarti tunnis suuliselt. Kaardi mõte on näidata, et lahendus võib töötada, kuigi probleem ei kao. Tiimi oma probleem 3 osutub siin tegelikuks takistuseks.

### Näidisvastus (tiim 02)

1. Leht avaneb järgmise koolipäevaga ja see töötab. Aga igas uues seadmes tuleb kursus uuesti valida, nii et paljude tudengite jaoks ei muutunud midagi.
2. Viga on lahenduses. Tiim tegi ise kompromissi, et valik salvestub ainult brauserisse (otsus 004, risk R8). See puudutab rohkem tudengeid, kui tiim arvas.
3. Issue „Kursus jääb lingi sisse, nii et sama link avab õige kursuse igas seadmes”, hinnang 3 h. Otsus 005 viitab otsusele 004.
4. Mõõdik: mitu korda nädalas valitakse kursus uuesti. Kui see ei vähene, vaatame kompromissi uuesti üle.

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
