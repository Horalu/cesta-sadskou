# Cesta Sadskou – pravidla pro úpravy

Hra pro výuku MakeCode micro:bit na ZŠ Sadská. Běží živě na https://horalu.github.io/cesta-sadskou a žáci ji právě používají.
Každá chyba se hned projeví ve třídě, proto pracuj opatrně a podle postupu níže.

## Role hry podle ročníků

| Ročník | K čemu hra slouží | Známky a odměny |
| --- | --- | --- |
| 5. a 6. | Cvičebnice na doma a k procvičení. Skutečné známky jsou z testů ve škole. | Zastávky (Maják, Tanec robota, levely 1–6) se odemykají postupně podle data: start třídy v `CFG.START`, pak každých 7 dní další. Na zastávku je 21 dní od otevření. Za úkol včas na jedničku si žák vybere **bonusovou jedničku**, za odbočky bonus. |
| 7. | Cvičebnice na doma a k procvičení. Skutečné známky jsou z testů ve škole. | Úkoly do konce pololetí (`CFG.POLOLETI`, 28. 1. 2027). Za úkol na jedničku si žák vybere **bonusovou jedničku**, za odbočky bonus. |
| 8. | **Testovací skupina.** Testují funkčnost hry a hlásí chyby (tlačítko 🐞). | Povinné projekty 4 KNP, 5 Kostka, 6 Láskoměr do 4. 1. 2027 23:59. Neodevzdaný projekt = 5 (dluh). Náprava jen na žádost žáka do 28. 1. 2027, nejlépe na 2. 3× známka 1–3 z projektů = jednička do žákovské. Levely 1–3 jsou trénink bez termínu a bez známky. |

- **5.–7. třída: zabezpečení proti podvádění neřešit.** Kdo podvádí, ošidí sám sebe. Nepřidávat složitost kvůli ochraně.
- **Pravidla 8. třídy a formát kódů (odevzdání, odměna, uložení) neměnit bez výslovného pokynu učitele.** Staré kódy žáků musí dál fungovat. Rozšíření kódu uložení jen tak, aby šly načíst staré kódy (verze 6 a 7) a aby nový kód bez rozšíření šel načíst i ve staré verzi hry.

## Technické mantinely

- **Jeden soubor `index.html`** (HTML + CSS + JS dohromady). Písma `*.woff2` a jejich `LICENSE-*.txt` leží **v hlavní složce repa** (ne ve složce `fonts/`), `@font-face` na ně odkazuje bez cesty.
- **Bez serveru, bez databáze, bez sestavování (build).** GitHub Pages servíruje soubory tak, jak jsou.
- **Žádné externí požadavky** (GDPR, děti): žádné CDN, Google Fonts, analytika ani obrázky z cizích webů. Odkazy, které žák sám otevře (MakeCode, odbočky), jsou v pořádku.
- **Stav jen v `sessionStorage`** (klíč `cesta8`, čas `cesta8t`). Po zavření karty a znovuotevření po více než 5 minutách se vše smaže (sdílená školní PC). Pokračování jinde = kód z minula.
- **Starší Chrome (84+) na školních PC.** Nepoužívat: CSS `inset`, `aspect-ratio`, `:has()`; JS `replaceAll`, `.at()`, `structuredClone`, `Array.findLast`. V pořádku: flex `gap`, `clamp()`, `Object.fromEntries`, `?.`, `??`.
- **Nastavení jen v `CFG`** nahoře v `<script>` (termíny, ročníky, `MAIL`, `START`). Termíny a pravidla se mění tam, ne v textech.

## Odevzdávání

- Vždy **e-mailem s přílohou .hex** na Gmail učitele z `CFG.MAIL`. Odkaz `mailto:` neumí přiložit soubor, proto má žák vždy návod přiložit .hex (a u hlášení chyby snímek obrazovky) ručně.
- „Odesláno“ označuje jen žák tlačítkem **„✓ Odeslal(a) jsem“**. Otevření e-mailu (`mailto:`) nikdy nic neoznačí.
- Předmět e-mailu začíná typem velkými písmeny, pak třída a level, např. `ODEVZDÁNÍ | 8.A | Jan Novák | Kostka`, `HLÁŠENÍ – 8.A – Kostka`. Učitel podle toho třídí poštu.

## Texty pro žáky

- Česky, krátce, jednoduše. Píšeme pro slabšího žáka 5. třídy, který je sám doma.
- Jedna věta = jedna myšlenka. Žádné odborné slovo bez vysvětlení.
- Neopakovat bloky, které žák už zná. Říct, **co je špatně a co má udělat**, ne jen „chyba“.

## Postup práce

1. **Nejdřív audit nebo návrh**, česky a stručně. Učitel není profesionální programátor: vysvětlovat krok po kroku.
2. **Změny až po schválení učitelem.**
3. Každá změna v **samostatné větvi + pull request** (bez práva zápisu: připravit soubory a návod na nahrání přes GitHub „Add file → Upload files“).
4. **Před nasazením automatické testy v prohlížeči** (Playwright + Chrome, místní `python3 -m http.server`), jako u verze 5:
   - hra se načte bez chyb JS a bez externích požadavků,
   - scénáře pro 5./6., 7. a 8. třídu (termíny, posun data přes `G.shift`, známky, odměny),
   - kód z minula z **předchozí ostré verze** jde načíst v nové verzi a naopak, kód odevzdání ověří stará i nová verze,
   - snímek obrazovky mapy a změněných obrazovek.
5. Krátké **shrnutí změn česky**: co se změnilo pro žáky, co pro učitele, co otestováno, jak nahrát.
6. Po nahrání ověřit, že soubory na GitHubu odpovídají připravené verzi.
