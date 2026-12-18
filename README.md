# Dnevnik dogodkov – vaja A: Beri, zaženi, spremeni

Repozitorij za vajo A pri predmetu **Spletno programiranje (SP)**, Alma Mater Europaea, 2026/27. Aplikacija je ista kot v predavanjih, le da so v `script.js` **tri napake**.

Vse delate v brskalniku: na GitHubu (spletni vmesnik) in v DevTools (F12). Ničesar ni treba nameščati.

## 1. Pripravite svojo kopijo

1. Prijavite se v GitHub in zgoraj desno kliknite **Fork** > **Create fork**. Repozitorij je zdaj na vašem računu.
2. V svojem repozitoriju: **Settings > Pages**, Source: *Deploy from a branch*, Branch: `main`, mapa `/ (root)`, **Save**.
3. Po minuti ali dveh je aplikacija na naslovu `https://<vaše-uporabniško-ime>.github.io/dnevnik-dogodkov/`. Odprite jo v Chromu in pritisnite F12.

Datoteko urejate tako, da jo na GitHubu odprete in kliknete ikono svinčnika. Ko končate, spodaj napišete sporočilo in kliknete **Commit changes**. Vsak commit je ena shranjena sprememba. Objavljena stran se posodobi v minuti ali dveh.

## 2. Najdite in popravite tri napake

| Napaka | Kaj opazite |
| --- | --- |
| 1 | Seznam se ne prikaže, v Console je rdeče sporočilo. |
| 2 | Dodate dogodek in osvežite stran (F5): dogodka ni več, v Console je napaka. Poglejte tudi Application > Local storage. |
| 3 | Dogodki niso urejeni po datumu, čeprav bi morali biti. |

Vsako napako popravite v **svojem commitu**. Sporočilo pove, kaj ste popravili, na primer »Popravi selektor seznama«.

Pomagajo vam: sporočilo v Console (klik na ime datoteke in vrstico), prelomna točka v Sources, Application > Local storage in komentarji v kodi. AI smete uporabiti, vendar morate vsak popravek razumeti in razložiti.

## 3. Dodajte polje »lokacija«

Dogodek naj ima poleg naziva in datuma tudi lokacijo (na primer »Maribor« ali »spletno«):

- polje z oznako `label` v obrazcu (`index.html`),
- lokacija se shrani skupaj z dogodkom (`script.js`),
- lokacija se izpiše v seznamu.

Preverite: dodate dogodek z lokacijo, osvežite stran, lokacija ostane.

## 4. Zapišite, kaj ste naredili

Tukaj v README (ikona svinčnika) izpolnite tabelo:

| Napaka | Vzrok | Popravek | Kako sem preveril |
| --- | --- | --- | --- |
| 1 | `querySelector('.seznam')` išče element z razredom seznam, seznam v HTML pa ima id `seznam`. Spremenljivka `seznam` je bila zato `null` in `seznam.replaceChildren()` je vrgel napako. | Selektor `.seznam` zamenjan z `#seznam` (commit »Popravi selektor seznama«). | V Console ni več rdeče napake, prikažeta se seznam in števec. |
| 2 | `localStorage` hrani samo besedilo. `setItem(KLJUC, dogodki)` je seznam objektov shranil kot besedilo `[object Object]`, ki ga `JSON.parse` ob osvežitvi ne zna prebrati. | V funkciji `shrani()` `dogodki` zamenjan z `JSON.stringify(dogodki)` (commit »Shrani dogodke kot JSON«). | Prvi test je še vedno vrgel napako, ker je v Application > Local storage ostala stara vrednost `[object Object]`. Po izbrisu ključa `dogodki-vajaA` sta dodana dogodka ostala tudi po F5. |
| 3 | Seznam se je urejal po nazivu (`a.naziv.localeCompare(b.naziv)`), komentar v kodi in naloga pa zahtevata urejanje po datumu. | V primerjavi `naziv` zamenjan z `datum` (commit »Uredi seznam po datumu«). Datumi so v obliki LLLL-MM-DD, zato jih `localeCompare` uredi pravilno. | Najprej dodan dogodek 20. 1. 2027, nato 18. 12. 2026; po F5 je prvi prikazan 18. 12. 2026. |

Če ste uporabljali AI, dodajte kratek **dnevnik rabe AI**: datum, orodje, povzetek poziva, kaj ste prevzeli in kako ste preverili.

### Dnevnik rabe AI

| Datum | Orodje | Povzetek poziva | Kaj sem prevzel | Kako sem preveril |
| --- | --- | --- | --- | --- |
| 18. 12. 2026 | Claude (Anthropic) | Prosil sem za razlago, kako deluje GitHub (repozitorij, fork, commit, GitHub Pages) in kako rešiti vajo. Claude mi je razložil vzrok vsake napake in postopek po korakih ter sproti razlagal, kaj posamezna sprememba naredi. | Tri popravke v `script.js`, polje lokacija (`index.html`, `script.js`) in nove barve v `style.css`. Vsak popravek je v svojem commitu. | Diff vsakega commita; na objavljeni strani dodajanje dogodkov, F5, vrstni red po datumu in prikaz lokacije; Console brez napak. |

## 5. Oddaja

V Moodle (naloga »Vaja A«) do **23:59 na dan vaje** oddate povezavo do svojega repozitorija (`https://github.com/<vaše-uporabniško-ime>/dnevnik-dogodkov`). Upošteva se tudi prepozna oddaja. Oddana vaja prinese +0,25 k končni oceni.

Kdor GitHuba res ne more uporabljati, odda ZIP s popravljenimi datotekami in izpolnjeno tabelo.

## Licenca

MIT – glejte `LICENSE`.
