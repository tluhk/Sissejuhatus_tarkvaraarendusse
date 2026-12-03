# Seminar 5: töökava

Töödokument seminari 5 ülesehitamiseks. Täiendame seda samm-sammult. Kui kava on kinnitatud, saavad sellest seminari slaidid, peatükid, kodutöö ja õpetaja juhis. Seejärel see fail kustutatakse.

## Põhiidee

Seminarides 2–4 jõudsid tiimid elutsüklis disaini ja testimiseni. Seminar 5 näitab, mis saab edasi: süsteem avaldatakse, kasutajatelt tuleb tagasiside ja sellest algab järgmine arendusring. Elutsükkel on ring, mitte sirge joon.

Release ja tag ei ole uued teemad, neid on tehtud seminarist 2 alates. Uus on see, et release ei vii veel midagi kasutajani. Selleks on avaldamine.

## Eesmärk

Tiim näeb oma lahenduse peal, kuidas tagasisidest saab järgmise versiooni töö: kas lahendust parandatakse või tuleb probleem uuesti läbi uurida.

## Tulemus

Seminaris:

- **Tagasiside analüüs:** harjutuse vastused failis `decisions/005-kasutuselevott-ja-areng.md`.
- **Järgmine ring:** tagasisidest tulnud Issue koos hinnangu ja mõõdikuga.

Kodutöös: eksamiesitluse ettevalmistus, vt osa „Kodutöö 5”.

## Seminari sammud

1. Projectsi tahvli ja `v0.3.0` läbivaatus, rollivahetus.
2. Teooria: avaldamine, keskkonnad ja tagasipööramine.
3. Teooria: tagasiside, väljund, tulemus ja mõju, mõõdik, mis aitab otsustada.
4. Teooria: järgmine ring. Tagasisidest saab Issue ja Issue'st järgmine versioon.
5. Harjutus „Tagasiside tuli, mis nüüd?”.
6. Ajajoon: release notes'ist esitluseni.
7. Kodutöö 5 ja eksam.

## Projectsi tahvlist vaatame

- Kas kodutöö 4 kaardid on veerus Done?
- Kuidas läksid kokku hinnang ja tegelik aeg?
- Mis jäi backlog'i? See on sissejuhatus sammule 4.

## Teooria

Iga teema kohta on lühike selgitus. Põhjalikum sisu on konspekti 5. osas.

- **Avaldamine.** Release fikseerib versiooni, avaldamine viib selle kõigile kasutajatele. Läbi tuleb mõelda, millal avaldada, kuidas kasutajad muudatusest teada saavad ja kes vastutab, kui midagi läheb katki.
- **Keskkonnad.** Tarkvara liigub arendaja arvutist testkeskkonda ja sealt toodangusse. Viga testis on odav, viga toodangus mõjutab päris inimesi.
- **Tagasipööramine.** Kui uus versioon teeb asja katki, taastatakse eelmine töötav versioon. Tingimus tuleb ette kirja panna.
- **Tagasiside.** Väljund on see, mis valmis tehti. Tulemus on see, mida inimene saab nüüd teisiti teha. Mõju on see, kas algne probleem vähenes. Hea mõõdik aitab otsustada, külastuste arv üksi seda ei tee.
- **Järgmine ring.** Tagasisidest tuleb Issue, see läheb backlog'i ja sellest saab järgmine versioon. Mõnikord tuleb alustada uuesti probleemi uurimisest.

## Harjutus: „Tagasiside tuli, mis nüüd?”

Tiimiharjutus, umbes 35 minutit. Iga tiim saab väljamõeldud tagasiside oma lahenduse kohta, vastab neljale küsimusele ja kirjutab vastused faili `decisions/005-kasutuselevott-ja-areng.md`.

1. **Mida tagasiside ütleb?** Mis on valmis (väljund) ja mis kasutaja jaoks ei muutunud (tulemus)?
2. **Kus on viga?** Kas lahenduses (parandame) või probleemi arusaamises (uurime uuesti)?
3. **Mida teeme?** Issue koos hinnanguga.
4. **Mille järgi näeme, et see aitas?** Üks mõõdik, mis aitab otsustada.

Lõpus ütleb iga tiim ühe lausega oma kaardi ja otsuse.

### Tagasiside kaardid

Kaardid on väljamõeldud ja tehtud iga tiimi lahenduse järgi. Osa viib parandusele, osa uue uurimiseni, nii et klass näeb mõlemat.

| Tiim | Lahendus | Kaart: „kuu aega pärast avaldamist...” | Oodatav suund |
|---|---|---|---|
| 01 | Nädala ülevaade ja järgmine õppepäev | Ülevaade näitab nädala õppepäevi ja tühjal nädalal järgmist õppepäeva. Aga teisipäeval tõsteti reedene loeng hommikule ja ülevaade näitas veel järgmisel päeval vana aega. Neli tudengit tuli kooli valel ajal. | parandus, seotud tiimi riskiga R4 ja eeldusega E4 |
| 02 | Järgmine koolipäev avavaates, kursus salvestub brauserisse | Kui kursus on valitud, avaneb leht järgmise koolipäevaga. Aga tudengid vaatavad tunniplaani nii telefonis kui ka arvutis, sh kooli arvutites. Igas uues kohas tuleb kursus uuesti valida. Mitu tudengit kirjutas: „Pean ikka iga kord kursust otsima, midagi ei muutunud.” | parandus, seotud tiimi riskiga R8: kompromiss otsuses 004 ja soovitud tulemus „ilma lisasammudeta” otsuses 001 |
| 04 | Teavitused jälgitava rühma muudatustest | Pooled tudengid lülitasid teavitused välja. Teateid tuli ka nende rühma ainete kohta, mida nad ei võta, ja oma muudatus läks teiste vahel kaduma. | parandus, seotud tiimi lahtise küsimusega „Kas rühmapõhisest jälgimisest piisab?” (otsus 004) |
| 06 | Ainult oma eriala ained (Issue #1, probleem 2) | Eriala valik töötab ja nimekirjas on ainult oma eriala ained. Aga kursuse grupivestluses küsitakse sama palju kui enne, mis tund homme on. Mitu tudengit ütles, et ei tea, kust tunniplaani üldse leida. | uus uurimine, seotud tiimi probleemiga 3 (tunniplaani on raske leida) |
| 07 | Järgmine loeng selgemalt, kursuse nimi nähtav, valikud jäävad meelde | Tunniplaan näitab nüüd kohe järgmist loengut. Aga mitu tudengit kirjutas: „Tunniplaan ütles, et järgmine loeng on kell 14 ruumis 201. Tegelikult oli mul siis valikaine, mida tunniplaanis polnudki.” | uus uurimine, seotud teekonna sammuga 4 ja välja jäetud suunaga B (otsus 003) |
| 08 | Kalendrivaade tabeli asemel | Uus kalendrivaade töötab ja kes selle avas, sai kiiresti ülevaate. Aga enamik tudengeid avas seda ainult paar korda. Üks kirjutas: „Mu Google'i kalendris on ka töö ja trenn. Kooli kalendrit eraldi vaadata on lihtsalt üks koht juures.” | uus uurimine: tudengid ei taha oma kalendrist loobuda, vaid kõike ühes kohas; tiim seda ei kontrollinud |
| 10 | Isiklik tunniplaan Sahtli andmevoost | Kool läheb üle uuele tunniplaanisüsteemile ja Sahtli andmevoog lõpeb kahe nädala pärast jäädavalt. 120 tudengit on oma isikliku tunniplaani juba kinnitanud. | tagasipööramine või lõpetamine; mis saab kinnitatud valikutest (vrd tiimi risk R4, mis eeldab ajutist katkestust) |

### Näidisvastus (tiim 02)

1. Leht avaneb järgmise koolipäevaga ja see töötab. Aga igas uues seadmes tuleb kursus uuesti valida, nii et paljude tudengite jaoks ei muutunud midagi.
2. Viga on lahenduses. Tiim tegi ise kompromissi, et valik salvestub ainult brauserisse (otsus 004, risk R8). See puudutab rohkem tudengeid, kui tiim arvas.
3. Issue „Kursus jääb lingi sisse, nii et sama link avab õige kursuse igas seadmes”, hinnang 3 h. Otsus 005 viitab otsusele 004.
4. Mõõdik: mitu korda nädalas valitakse kursus uuesti. Kui see ei vähene, vaatame kompromissi uuesti üle.

## Ajajoon: release notes'ist esitluseni

Umbes 15 minutit. Tiimid pole ajajoont kunagi teinud ega näinud. Õpetaja näitab näidise abil, kuidas release notes'ist saab ajajoone rea ja ajajoonest esitlus.

**Toormaterjal on olemas.** Iga tiimi release notes'is on osad „Olulisemad otsused” ja „Mis muutus pärast eelmist release'i?”.

**Mall** `releases/ajajoon.md`. Iga release'i kohta kolm rida:

```markdown
## v0.1.0 – Probleem sõnastatud

- **Mida arvasime:** ...
- **Mis muutis arusaama:** tõend, risk või tagasiside
- **Mida otsustasime:** link otsusele
```

**Näidis:** täidetud ajajoon väljamõeldud tiimi kohta, näiteks repo `tiim-demo-tunniplaan` põhjal.

**Giti käsud** näitavad, mis kahe versiooni vahel muutus:

```bash
git switch main
git pull
git tag                                          # kõik versioonid
git log --oneline --merges v0.1.0..v0.2.0        # ainult ühendatud PR-id
git log --oneline v0.1.0..v0.2.0 -- decisions/   # ainult otsuste muudatused
```

Ilma `--merges` võtmeta oli tiimi 02 repos kahe versiooni vahel 54 commit'i, sellega 18 rida.

**Esitluse struktuur:**

1. Probleem: kelle oma ja millises olukorras.
2. Kuidas arusaam muutus: ajajoon, vähemalt üks muutunud otsus.
3. Mida õppisime: mida tiim nüüd tarkvaraarendusest teisiti mõistab.

## Kodutöö 5: juhend viimaseks seminariks

Kodutöö 5 ja eksamijuhend on üks juhend. Viimane kohtumine on 17.12.2026. Tiim esitleb oma tööd, järeldusi ja õpitut release'ide ajajoonena. Release'i `v0.4.0` ei tehta: seminari 5 tulemus läheb otse release'i `v1.0.0`.

1. **Seminari harjutus lõpuni.** Tagasiside analüüs ja Issue failis `decisions/005-kasutuselevott-ja-areng.md`. See on tiimi viimane otsus.
2. **Ajajoon** `releases/ajajoon.md` malli järgi.
3. **Järeldused ja õpitu.** Vähemalt üks muutunud otsus ja üks AI kasutamise juhtum koos kontrolliga.
4. **Esitlus.** Iga õppija valib release'i või otsuse, mida ta esitleb.
5. **Release `v1.0.0`.**

Iga õppija: oma osa esitlusest, PR ja ülevaatus ning lõpprefleksioon.

**Hindamine** käib nagu varasemates kodutöödes: sisukus, osavõtt, commit'id ja refleksioon. Commit'id on osavõtu märk: nende põhjal on näha, kui palju keegi panustas. Sisuta commit'id, mis on tehtud ainult arvu pärast, ei loe.

## Kokkulepitud muudatused teistes failides

Teeme pärast töökava kinnitamist:

- `seminarid/eksam-esitlus.md`: eeldus „release'id `v0.1.0` kuni `v0.4.0`” muutub kujule „`v0.1.0` kuni `v0.3.0`”, juhend ühendatakse kodutööga 5.
- `docs/kursuseprogramm.md`: seminari 5 kirjeldus ja release `v0.4.0` eemaldatakse.
- `handbook/05-deployment-and-evolution/`: lisandub järgmise ringi osa, avaldamine eristatakse release'ist.

## Lahtised küsimused

- **Ruum.** Tunniplaanis pole 3.12 ja 17.12 ruumi märgitud.
- **Tiim 06.** Repos on ainult README, release'e ega tag'e pole.
- **Andmeallikas.** Kolledži tunniplaanil on CSV- ja iCal-eksport. Kas näidata seda tiimidele seminari 4 kontrollimata eelduse vastusena?
