[← Tagasiside ja järgmine ring](02-feedback-and-evolution.md) | [Sisukord](../README.md) | [Järgmine: Sõnastik →](../glossary.md)

# Giti oskus: tag ja ajajoon

**Märge:** Seminaris

Igal projektietapil on release. Kokku moodustavad need **ajajoone**: loo sellest, kuidas meeskonna arusaam probleemist ja lahendusest muutus.

## git tag

**Tag** on nimi, mis on kinnitatud ühele commit'ile (vt osa 2 [Giti oskus: pull ja release](../02-from-request-to-task/07-git-pull-and-release.md)). Iga release'i taga on tag. Tag'id tulevad GitHubist kaasa `pull`-iga.

```bash
git switch main
git pull
git tag                                          # kõik versioonid
git log --oneline --merges v0.1.0..v0.2.0        # ühendatud PR-id kahe versiooni vahel
git log --oneline v0.1.0..v0.2.0 -- decisions/   # otsuste muudatused kahe versiooni vahel
```

`v0.1.0..v0.2.0` tähendab „commit'id, mis on versioonis `v0.2.0`, aga mida polnud versioonis `v0.1.0`”. Nii näed, mis tehti ühe etapi jooksul.

Kahe versiooni vahel võib olla kümneid commit'e. Võti `--merges` näitab ainult ühendatud pull request'e ja `-- decisions/` ainult otsuste muudatusi. Neid on palju vähem ja need ütlevad rohkem.

## Ajajoon

Ajajoon ei ole commit'ide nimekiri. See näitab, **mis muutis meeskonna arusaama** ja milline otsus sellest tulenes. Iga release'i kohta on kolm rida:

```markdown
## v0.1.0 – Probleem sõnastatud

- **Mida arvasime:** tudengid ei leia tunniplaanist pikemat perioodi.
- **Mis muutis arusaama:** lehe kontroll näitas, et nädala- ja kuuvaade on olemas, aga leht avaneb tühjas päevavaates.
- **Mida otsustasime:** probleem on vaikevaates, mitte vaadete puudumises. Vt otsus 003.
```

Näide on väljamõeldud. Allikad on sul olemas: release notes'i osad „Olulisemad otsused” ja „Mis muutus pärast eelmist release'i?”, otsuste logi ja `git log`.

Hea commit'i sõnum ja otsuste logi teevad ajajoone koostamise lihtsaks. Halbadest sõnumitest ja puuduvatest otsustest ei saa hiljem lugu kokku panna.

## Kontrolli ennast

1. Mida näitab `git log --oneline --merges v0.1.0..v0.2.0`?
2. Miks ei pea ajajoon näitama kõiki commit'e?
3. Vali oma projektist üks otsus ja kirjuta, mis selle põhjustas.

---

[← Tagasiside ja järgmine ring](02-feedback-and-evolution.md) | [Sisukord](../README.md) | [Järgmine: Sõnastik →](../glossary.md)
