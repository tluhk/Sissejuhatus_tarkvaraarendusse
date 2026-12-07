---
schema_version: 1
template_id: esitluse-ettevalmistus-ja-release-v1-0-0
title: esitluse ettevalmistus ja release `v1.0.0`
story_points: null
submission_strategy: branch
peer_review_enabled: true
labels:
  - Homework
requiredness: mandatory
learning_outcomes:
  - HKI5113.1
  - HKI5113.2
  - HKI5113.3
  - HKI5113.4
  - HKI5113.5
evidence_expected: []
---

> Juhendi lingid viitavad kursuse reposse GitHubis täislinkidena, sest juhend kopeeritakse tiimi repo Issue'sse. Kui kopeerite lõike edasi, jäävad lingid tööle.

Meeskonna ühine GitHubi töövoog on kirjas [projekti töökorralduse juhendis](https://github.com/tluhk/Sissejuhatus_tarkvaraarendusse/blob/master/docs/projekti-tookorraldus.md).

## Ülesanne lühidalt

17.12 on viimane kohtumine. Seal esitleb iga tiim oma tööd, järeldusi ja õpitut release'ide ajajoonena. See kodutöö on selle esitluse ettevalmistus.

Release'i `v0.4.0` ei tehta. Seminari 5 harjutus ja ajajoon lähevad otse lõplikku release'i `v1.0.0 – Tarkvaraarenduse protsessi tervik`.

Valmis rakendust ei nõuta. Hinnatakse arusaamist ja põhjendamist, mitte tehnilist keerukust, teksti hulka ega kujundust.

## Mida tiim teeb

1. **Seminari harjutus lõpuni.** Failis `decisions/005-kasutuselevott-ja-areng.md` on vastused harjutuse neljale küsimusele ja tiimi repos on Issue, mis neist tuli. See on tiimi viimane otsus. Juhend: [seminar 5](https://github.com/tluhk/Sissejuhatus_tarkvaraarendusse/blob/master/seminarid/seminar_05/seminar.md). Vastutab tooteomanik, väiksemas tiimis projektijuht.

2. **Ajajoon** `releases/ajajoon.md`. Iga release'i kohta kolm rida:

   ```markdown
   ## v0.1.0 – Probleem sõnastatud

   - **Mida arvasime:** ...
   - **Mis muutis arusaama:** tõend, risk või tagasiside
   - **Mida otsustasime:** link otsusele
   ```

   Toormaterjal on release notes'i osades „Olulisemad otsused” ja „Mis muutus pärast eelmist release'i?”. Juhend ja näide: [Giti oskus: tag ja ajajoon](https://github.com/tluhk/Sissejuhatus_tarkvaraarendusse/blob/master/handbook/05-deployment-and-evolution/03-git-tag-and-timeline.md). Kõik ajajoonel olevad väited peavad viitama repos olevale failile.

3. **Järeldused.** Ajajoone lõppu osa „Mida õppisime”:
   - vähemalt üks otsus, mida tiim muutis, ja miks;
   - üks juhtum, kus kasutasite AI-d: milleks, kuidas tulemust kontrollisite ja kas sellest oli kasu;
   - mida tiim nüüd tarkvaraarendusest teisiti mõistab.

4. **Esitlus.** Kolm osa:
   1. **Probleem:** kelle oma ja millises olukorras?
   2. **Kuidas arusaam muutus:** ajajoon, vähemalt üks muutunud otsus.
   3. **Mida õppisime.**

   Esitlus võib olla slaidid või ajajoone fail ekraanil. Pikkus umbes 15 minutit, lisaks 10 minutit küsimusi. Lisage esitlus või link sellele tiimi reposse.

5. **Release `v1.0.0`.** Enne avaldamist läbib release manager kontrollnimekirja: iga väide release notes'is ja ajajoonel vastab failile, topelt- ja kohatäitefaile pole, README viitab otsusele 005 ja ajajoonele. Seejärel loob ta tag'i `v1.0.0` ja GitHub Release'i pealkirjaga `Tarkvaraarenduse protsessi tervik`. Release manager on keegi, kes pole seda rolli varem kandnud.

Puuduv või lõpetamata osa tehakse nähtavaks. Seda ei esitleta valmis tööna.

## Mida iga õppija teeb

- **Oma osa esitlusest.** Iga õppija esitleb vähemalt ühte release'i või otsust ja vastab küsimustele oma rolli ja panuse kohta.
- **Issue, haru ja PR** tiimi repos ning ühe tiimikaaslase PR-i ülevaatus vähemalt ühe sisulise küsimusega.
- **Lõpprefleksioon** `reflections/eesnimi-perenimi-v1.0.0.md` enda `SJTA` repos. Kasutage [refleksiooni malli](https://github.com/tluhk/Sissejuhatus_tarkvaraarendusse/blob/master/seminarid/mallid/individuaalne-refleksioon.md). Lisaks malli küsimustele vasta: mis on sinu jaoks kursuse jooksul tarkvaraarendusest kõige rohkem muutunud?

## Mõistete test

17.12 teeb iga õppija lisaks esitlusele lühikese testi kursusel läbitud mõistete kohta, ilma AI-ta. Test küsib, mis mõiste on oma sõnadega ja mida see teie projektis tähendas. Testis on ainult mõisted, mida seminarides või kodutöödes on käsitletud.

## Hindamine

Hinnatakse nagu varasemates kodutöödes:

- **sisukus:** ajajoon näitab, kuidas arusaam muutus, järeldused on põhjendatud ja esitlus vastab küsimustele;
- **osavõtt:** igaühe Issue, PR, ülevaatus ja esitluse osa. Commit'id näitavad, kui palju keegi panustas. Sisuta commit'id, mis on tehtud ainult arvu pärast, ei loe;
- **refleksioon:** kirjeldab panust ja õpitut, mitte ainult tegevusi.

Dokumentide hulga, tehnilise keerukuse ega kujunduse eest eraldi punkte ei anta.
