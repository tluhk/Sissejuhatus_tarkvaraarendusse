# Eksam: protsessi esitlus ja mõistete test

## Ülesanne lühidalt

Meeskond vormistab release'i `v1.0.0 – Tarkvaraarenduse protsessi tervik` ja esitleb oma projekti release'ide ajajoonena. Esitlus peab näitama, kuidas probleemist, tõenditest, rollide vaadetest ja riskidest kujunesid põhjendatud otsused.

Lisaks esitlusele teeb iga õppija lühikese testi kursusel läbitud mõistete kohta.

Valmis rakendus ei ole nõutav. Hinnatakse arusaamist ja põhjendamist, mitte tehnilist keerukust, teksti hulka ega visuaalset efekti.

## Eksami eeldus

Meeskonnal on GitHubis release'id `v0.1.0` kuni `v0.3.0`, otsuste logi, release notes'id ja iga õppija refleksioonid. Release'i `v0.4.0` ei tehta: seminari 5 tulemus läheb otse release'i `v1.0.0`. Puuduv või lõpetamata osa tuleb teha nähtavaks; seda ei tohi esitluses valmis tööna näidata.

## Ettevalmistus ja lõplik release `v1.0.0`

Ettevalmistus on [kodutöö 5](seminar_05/homework.md): seminari 5 harjutus, ajajoon, järeldused, esitlus, release `v1.0.0` ja lõpprefleksioon. Siin on kirjas eksami korraldus ja hindamine.

Release ei tähenda, et kavandatud süsteem on valmis. See fikseerib kursusel dokumenteeritud arendusprotsessi terviku.

## Esitluse struktuur

1. **Probleem:** kelle oma, millises olukorras ja millise mõjuga?
2. **Kuidas arusaam muutus:** ajajoon release'ide kaupa:
   - **`v0.1.0`** – mida kontrolliti ja mida tõend muutis?
   - **`v0.2.0`** – kuidas valiti tööviis ja süsteemi kontseptsioon ning millistele kasutajavajadustele see vastab?
   - **`v0.3.0`** – millised kvaliteedi- ja riskivalikud muutsid kavandit?
   - **`v1.0.0`** – mida näitas tagasiside: kas viga oli lahenduses või arusaamises ja millest algaks järgmine ring?
3. **Mida õppisime:** vähemalt üks muutunud otsus, AI kasutamise juhtum ja see, mida meeskond nüüd tarkvaraarendusest teisiti mõistab.

Ebaolulistest commit'idest ja väikestest muudatustest võib üle hüpata. Vähemalt ühe muutunud või tagasi võetud otsuse käsitlemine on oluline.

## Esitluskorraldus

- Soovituslik aeg: 15 minutit esitlust ja 10 minutit küsimusi meeskonna kohta.
- Iga õppija esitleb vähemalt üht release'i või olulist otsust.
- Iga õppija vastab enda rolli, panust ja refleksiooni puudutavatele küsimustele.
- Esitlus viitab repositooriumis olevatele otsustele ja release'idele.
- Demo on vabatahtlik ja peab jääma lühikeseks. See ei asenda protsessi selgitust.

## Mõistete test

Test on individuaalne ja lühike. See kontrollib, kas õppija oskab kursusel läbitud mõisteid oma sõnadega selgitada ja oma projekti näitega siduda. Näiteks: mis vahe on Gitil ja GitHubil, mis on kasutajalugu ja kontrolltingimus, mis on blokeerija.

Testis on ainult mõisted, mida on seminarides või kodutöödes käsitletud. Pähe õppimist test ei eelda: kes on seminarides ja kodutöödes kaasa töötanud, saab sellega hakkama.

## Hindamine

Tabel kirjeldab projekti ja esitluse hindamist. Mõistete testi osakaal lõpphindes lepitakse kokku enne eksamit.

| Hinnatav osa | Osakaal |
|---|---:|
| Otsuste logi ja release'ide sisuline areng | 40% |
| Individuaalsed refleksioonid ning rollide mõistmine | 25% |
| Giti ja GitHubi läbipaistev koostöövoog | 15% |
| Lõpuesitlus ja küsimustele vastamine | 20% |
| **Kokku** | **100%** |

### Otsused ja release'id, 40%

Hinnatakse probleemist lähtumist, alternatiivide võrdlust, põhjendusi, tõendite kasutamist, kompromisse ning seda, kuidas uus info otsuseid muutis.

### Individuaalne arusaamine, 25%

Hinnatakse refleksioonide sisukust, eri rollide vastutuse mõistmist ja võimet selgitada enda panust. Tegevuste loend ilma õppimise analüüsita ei ole piisav.

### Koostöövoog, 15%

Hinnatakse Issues'e, harusid, sisulisi commit'e, PR-e, ülevaatusi, tag'e ja release'e kui meeskonna läbipaistvat tööprotsessi. Commit'ide arv üksi ei näita panuse kvaliteeti.

### Esitlus, 20%

Hinnatakse selget release'ide ajajoont, olulise eristamist ebaolulisest, põhjendatud enesekriitikat ning küsimustele vastamist. Kujundus toetab arusaamist, kuid visuaalne viimistlus ei ole eraldi eesmärk.

## AI kasutamise kontroll

Meeskond peab suutma näidata vähemalt üht olulist otsust, mille juures AI-d kasutati, ning vastata:

- miks AI-d kasutati;
- milline oli sisend;
- mida väljundist kasutati või tagasi lükati;
- kuidas väiteid ja sobivust kontrolliti;
- kas AI vähendas tööd või tekitas lisatööd;
- kes vastutab lõpliku otsuse eest.

Kontrollimata, korduv või ebaoluline AI-materjal vähendab töö selgust ja võib hinnet langetada.

## Enne esitamist

- [ ] `v1.0.0` release ja tag on olemas.
- [ ] Ajajoon näitab olulisi otsuseid ning muutusi.
- [ ] Iga esitluse väide on seostatav repo materjaliga.
- [ ] Iga õppija roll ja panus on nähtav.
- [ ] Iga õppija teab, millist osa ta esitleb.
- [ ] AI kasutus ja kontroll on läbipaistvad.
- [ ] Lahtisi küsimusi ei esitata lõplike faktidena.

