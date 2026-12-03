# Seminar 5: tiimide kaardid

Kaardid on harjutuse „Tagasiside tuli, mis nüüd?” jaoks. Iga kaart on väljamõeldud tagasiside teie enda lahenduse kohta.

Kujutage ette, et teie lahendus avaldati ja kuu aega hiljem tuli selline tagasiside. Võrrelge kaarti oma probleemiga: kas lahendus töötab ja kas probleem kadus?

## Kuidas harjutus käib

Kogu tiim töötab koos ühes arvutis. Tööd juhib tooteomanik, väiksemas tiimis projektijuht. Aega on umbes 35 minutit.

### 1. Lugege kaart (2 min)

Leidke allpool oma tiimi kaart. Lugege valjult ette kolm rida: probleem, lahendus ja kaart.

### 2. Vastake neljale küsimusele (15 min)

Arutage küsimused järjest läbi. Tooteomanik kirjutab vastused kohe üles.

1. **Mida tagasiside ütleb?** Mis on valmis tehtud ja mis kasutaja jaoks siiski ei muutunud?
2. **Kus on viga?** Lahenduses → parandame. Arusaamises probleemist → uurime probleemi uuesti.
3. **Mida teeme?** Järgmine töö: pealkiri ja ajahinnang tundides.
4. **Kuidas näeme, et see aitas?** Üks mõõdik, mis aitab otsustada.

Näidisvastus on [õppija juhendis](seminar.md#näide-väljamõeldud).

### 3. Kirjutage otsus reposse (10 min)

Töövoog on sama mis varem: Issue, haru, commit ja PR.

1. Looge tiimi repos Issue „Otsus 005: tagasiside ja järgmine ring”.
2. Tehke Issue'st haru ja kirjutage vastused uude faili `decisions/005-kasutuselevott-ja-areng.md`:

```bash
git switch main
git pull
git switch -c issue-<number>-feedback-decision
# looge fail decisions/005-kasutuselevott-ja-areng.md
git add decisions/005-kasutuselevott-ja-areng.md
git commit -m "Add decision 005 on feedback and next round"
git push -u origin issue-<number>-feedback-decision
```

3. Avage GitHubis PR ja lisage ülevaatajaks tiimikaaslane. Ülevaatuse ja ühendamise võite lõpetada kodutöö 5 käigus.

Faili mall:

```markdown
# 005. Kasutuselevõtt ja areng

**Kaart:** kopeerige siia oma tiimi kaart.

## 1. Mida tagasiside ütleb?

## 2. Kus on viga?

Parandame lahendust / uurime probleemi uuesti, sest ...

## 3. Mida teeme?

Issue: #<number> „pealkiri”, hinnang ... h.

## 4. Kuidas näeme, et see aitas?

Mõõdik: ...
```

### 4. Looge järgmise töö Issue (3 min)

Kolmanda küsimuse vastusest tehke tiimi repos veel üks Issue. Sellel on pealkiri ja ajahinnang. Pange see Projectsi tahvlil veergu Backlog. Seda tööd täna ei tehta: Issue näitab, et tagasisidest sai järgmise versiooni töö. Kirjutage selle number otsuse 005 kolmandasse vastusesse.

### 5. Rääkige klassile (umbes 3 min tiimi kohta)

Üks tiimiliige ütleb kahe lausega, mis oli tagasiside ja mida otsustasite. Näiteks: „Tagasiside oli, et ... . Otsustasime parandada / uurida uuesti, sest ... .”

**Valmis, kui:** failis on nelja küsimuse vastused, PR on avatud ja järgmise töö Issue on Backlog'is.

## Tiim 01

**Teie probleem:** tudengil on raske saada kiiret ülevaadet oma kursuse õppepäevadest ja kellaaegadest. Tühjal nädalal ei näe ta, millal järgmine õppetöö toimub.

**Teie lahendus:** eraldi ülevaatevaade, mis võtab tunnid kolledži tunniplaani iCal-ekspordist. Nädal on arvutis ja telefonis korraga näha ning tühjal nädalal näitab vaade järgmist õppepäeva. Vt otsused 003 ja 004.

**Kaart:** ülevaade näitab nädala õppepäevi ja tühjal nädalal järgmist õppepäeva. Aga teisipäeval tõsteti reedene loeng hommikule ja ülevaade näitas veel järgmisel päeval vana aega. Neli tudengit tuli kooli valel ajal.

## Tiim 02

**Teie probleem:** sessioonõppe tudeng ei näe kiiresti, millistel päevadel on lähinädalatel koolipäevad. Leht avaneb tänase päeva vaates, mis on enamasti tühi.

**Teie lahendus:** leht avaneb järgmise koolipäevaga ja näitab nelja nädala koolipäevi. Kursuse valik salvestub ainult brauserisse. Vt otsused 003 ja 004.

**Kaart:** kui kursus on valitud, avaneb leht järgmise koolipäevaga. Aga tudengid vaatavad tunniplaani nii telefonis kui ka arvutis, sh kooli arvutites. Igas uues kohas tuleb kursus uuesti valida. Mitu tudengit kirjutas: „Pean ikka iga kord kursust otsima, midagi ei muutunud.”

## Tiim 04

**Teie probleem:** sessioonõppe tudeng ei saa tunniplaani muudatusest õigel ajal teada. Ta kontrollib plaani korduvalt või sõidab kooli asjata.

**Teie lahendus:** tudeng valib rühma, mida jälgida, ja saab teate selle rühma muudatuste kohta. Muudatuste vaates saab kontrollida, mis muutus. Vt otsused 004 ja 005.

**Kaart:** pooled tudengid lülitasid teavitused välja. Teateid tuli ka nende rühma ainete kohta, mida nad ei võta, ja oma muudatus läks teiste vahel kaduma.

## Tiim 06

**Teie probleem:** kui tudeng on eriala valinud, näitab ainefilter ikka kõigi kolledži aineid. Vt Issue #1, probleem 2.

**Teie lahendus:** pärast eriala valikut on nimekirjas ainult selle eriala ained.

**Kaart:** eriala valik töötab ja nimekirjas on ainult oma eriala ained. Aga kursuse grupivestluses küsitakse sama palju kui enne, mis tund homme on. Mitu tudengit ütles, et ei tea, kust tunniplaani üldse leida.

Kaart lähtub teie Issue #1 probleemist 2. Kui valisite muu lahenduse, öelge seda õpetajale.

## Tiim 07

**Teie probleem:** tudeng tahab telefonis või arvutis kiiresti leida järgmise loengu aja ja ruumi ning olla kindel, et vaatab õige kursuse plaani.

**Teie lahendus:** järgmine loeng on selgemalt näha, kursuse nimi jääb nähtavaks ja valikud jäävad meelde. Vt otsused 003 ja 004.

**Kaart:** tunniplaan näitab nüüd kohe järgmist loengut. Aga mitu tudengit kirjutas: „Tunniplaan ütles, et järgmine loeng on kell 14 ruumis 201. Tegelikult oli mul siis valikaine, mida tunniplaanis polnudki.”

## Tiim 08

**Teie probleem:** tudeng tahab kiiret ülevaadet oma päevast, nädalast või kuust. Praegu kasutab ta selleks tunniplaani kõrval eraldi kalendrirakendust.

**Teie lahendus:** tabeli asemel on päeva-, nädala- ja kuuvaatega kalender. Valik jääb brauserisse meelde ja muudetud tundidel on märge „Muudetud”. Vt otsused 004–006.

**Kaart:** uus kalendrivaade töötab ja kes selle avas, sai kiiresti ülevaate. Aga enamik tudengeid avas seda ainult paar korda. Üks kirjutas: „Mu Google'i kalendris on ka töö ja trenn. Kooli kalendrit eraldi vaadata on lihtsalt üks koht juures.”

## Tiim 10

**Teie probleem:** valikainete või mitme rühma ainetega tudeng vahetab rühmavaateid ja kirjutab oma nädala käsitsi kokku.

**Teie lahendus:** isiklik tunniplaan, mis koostatakse reeglite põhjal Sahtli andmevoost ja mida tudeng saab kinnitada või parandada. Vt otsused 003 ja 005.

**Kaart:** kool läheb üle uuele tunniplaanisüsteemile ja Sahtli andmevoog lõpeb kahe nädala pärast jäädavalt. 120 tudengit on oma isikliku tunniplaani juba kinnitanud.
