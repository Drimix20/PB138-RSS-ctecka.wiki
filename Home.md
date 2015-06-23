#PB138-RSS-čtečka

Vytvořte desktopovou aplikaci pro čtení RSS zdrojů, aplikace umožní zadání URL RSS feedu, načtení, uložení pro offline čtení, šablonu pro zobrazení jako (X)HTML

* Aplikace provádí pravidelné refreshování feedů.
* Aplikace stahuje xml soubory a ukládá na disk.
* Aplikace je schopná načíst feedy z více zdrojů a kategorizovat je.
* Aplikace by měla být schopná využít i metadata feedů (ikony, ...).
* Aplikace má režim náhled (částečná informace o feedu, nezobrazuje celý článek, ale pouze počáteční část) a pak celkový pohled na feed.
* Aplikace umožňuje základní filtrování feedů.

***

### Rozdělení práce
**[Martin Dřímal](https://github.com/Drimix20/PB138-RSS-ctecka/wiki/Martin-D%C5%99%C3%ADmal)** - získávání feedů z linku + parsování do objektů

**Michaela Bocánová** - filtrovanie a kategorizácia feedov

**[Marek Turis](https://github.com/Drimix20/PB138-RSS-ctecka/wiki/Marek-Turis)** - šablona pre export do xhtml, schema pre validovanie uložených feedov, vytvorenie tried pre uloženie containera do súbora a načítanie súbora do containera. Sfunkčnenie zobrazovania feedov v GUI a tlačítko "Export to HTML"

**Richard Žember** - gui aplikace

***

### Úkoly

1. Vytvoření gui
      * možnost zadání linku pro feedy (seznam)
      * požadavek na zobrazení feedů
      * otevirání linku v prohlížeči
2. Získávání feedů z linku
      * refrešovací interval
3. Ukládání feedů
      * parsování feedů
3. Filtrování zobrazených feedů
      * kategorie
      * fulltextové vyhledávání
4. Kategorie
      * definovani kategorii
      * ukladani do xml
      




***

Návrh GUI aplikácie (28. 4.)

![](http://i.imgur.com/manpFmn.png)

Skutočná podoba GUI (7. 5. 2015)

![](http://i.imgur.com/jd2Tcfp.png)

- ukladat sa bude všetko, načitavat tiež všetko, p
- pri stiahnutí feedu sa obnový xml súbor a obnoví zobrazovací panel
- v okne sa budú zobrazovat feedy v html
- pridat kagetorie do ulozneho xml a do transformaci

XML zalezitosti
- přepsat ukladanie pomoci java xml api - mayo505 (hotovo)
- validace configuration.xml -> zobrazeni chyby - Richard
- validate kategorii - Misa 
- validace ulozenych feedu (xml) - mayo505 (hotovo)
- transformace do html pro nase gui - Richard
- transformace do html pro weby mayo505 (hotovo)


GUI implementace
- Add Feed - Drimal (hotovo)
- Remove Feed - Drimal (hotovo)
- Show all - zobrazit uplne vsechno
- Add to categry, bez none
- Erase from category - dialog s vyberem moznosti, bez none - Drimal
- Show category - dialog a uziv vybere jake kategorie - Drimal
- New category - muzu vytvorit jakoukoliv kategorii - Drimal
- Remove category - dialog s vyberem moznosti, bez none Misa
- Filter - Misa

- ak nie je nastavená kategoria feed.getCategory().getTitle() vráti "none"
- xquery na filtrovani