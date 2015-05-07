# PB138-RSS-čtečka

Vytvořte desktopovou aplikaci pro čtení RSS zdrojů, aplikace umožní zadání URL RSS feedu, načtení, uložení pro offline čtení, šablonu pro zobrazení jako (X)HTML

* Aplikace provádí pravidelné refreshování feedů.
* Aplikace stahuje xml soubory a ukládá na disk.
* Aplikace je schopná načíst feedy z více zdrojů a kategorizovat je.
* Aplikace by měla být schopná využít i metadata feedů (ikony, ...).
* Aplikace má režim náhled (částečná informace o feedu, nezobrazuje celý článek, ale pouze počáteční část) a pak celkový pohled na feed.
* Aplikace umožňuje základní filtrování feedů.

***

### Rozdělení práce
**Martin Dřímal** - získávání feedů z linku + parsování do objektů

**Michaela Bocánová** - filtrovanie a kategorizácia feedov

**Marek Turis** - šablony pro export do xhtml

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




