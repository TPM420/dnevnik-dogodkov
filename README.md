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
| 1 Ob ponovnem nalaganju strani `SyntaxError: Unexpected token 'o' … is not valid JSON` (script.js:22); aplikacija ne deluje | `shrani()` je v localStorage zapisal tabelo brez pretvorbe v JSON, zato se je shranilo besedilo `"[object Object]"`, ki ga `JSON.parse` v `nalozi()` ne zna prebrati | V `shrani()`: `localStorage.setItem(KLJUC, JSON.stringify(dogodki))`; v konzoli z `localStorage.removeItem('dogodki-vajaA')` izbrisal stari pokvarjeni zapis | Z `localStorage.getItem('dogodki-vajaA')` preveril, da je vrednost veljaven JSON (`[{"id":…,"naziv":…,"datum":…}]`); po osvežitvi strani dogodki ostanejo, konzola brez napak |
| 2 `TypeError: Cannot read properties of null (reading 'replaceChildren')` (script.js:50); dogodki se ne prikažejo | `document.querySelector('.seznam')` išče razred, v HTML pa ima seznam `id="seznam"`, zato je spremenljivka `seznam` `null` | V script.js vrstica 12: `.seznam` → `#seznam` | V konzoli `document.querySelector('.seznam')` vrne `null`, `#seznam` pa `<ul>`; po popravku se dogodki pokažejo v seznamu, števec se posodobi, gumb Izbriši deluje |
| 3  Dogodki niso urejeni po datumu (logična napaka, brez sporočila v konzoli) | `sort` v `prikazi()` primerja `naziv` namesto `datum`, zato je seznam urejen po abecedi | V script.js vrstica 51: `a.naziv.localeCompare(b.naziv)` → `a.datum.localeCompare(b.datum)` | Dodal dogodke, pri katerih se abecedni in časovni vrstni red razlikujeta, v pomešanem vrstnem redu; po popravku so urejeni od najzgodnejšega datuma, dogodki z istim datumom ostanejo v vrstnem redu vnosa |

### Dnevnik rabe AI
| Datum | Orodje | Povzetek poziva | Kaj sem prevzel | Kako sem preveril |
|---|---|---|---|---|
| 18. 12. 2026 | Claude Opus 5.5 med. (Anthropic) | Poslal posnetek konzole z napako; prosil za razlago napake in pomoč pri odpravi | Razlago vzroka napak ter predlagane popravke, ki sem jih sam vnesel v kodo | Popravke potisnil na GitHub Pages in preveril v DevTools (Console, Sources, Application → Local Storage) |
| 18.–19. 12. 2026 | Claude Opus 5.5 med. (Anthropic) | Vprašal, zakaj se dogodki ne razvrstijo po datumu, razlago napake in pomoč pri odpravi napake | Popravek urejanja (napaka 3) in postopek testiranja z namensko izbranimi podatki | Ročno testiral z dogodki v pomešanem vrstnem redu |
| 18. 12. 2026 | Claude Opus 5.5 med. (Anthropic) | Prosil za oblikovanje seznama dogodkov v okvirju, kot ga ima obrazec, ter razlago kode | CSS razred `.kocka` in ovojni `<div>` v HTML | Vizualno preveril na objavljeni strani |


Če ste uporabljali AI, dodajte kratek **dnevnik rabe AI**: datum, orodje, povzetek poziva, kaj ste prevzeli in kako ste preverili.

## 5. Oddaja

V Moodle (naloga »Vaja A«) do **23:59 na dan vaje** oddate povezavo do svojega repozitorija (`https://github.com/<vaše-uporabniško-ime>/dnevnik-dogodkov`). Upošteva se tudi prepozna oddaja. Oddana vaja prinese +0,25 k končni oceni.

Kdor GitHuba res ne more uporabljati, odda ZIP s popravljenimi datotekami in izpolnjeno tabelo.

## Licenca

MIT – glejte `LICENSE`.
