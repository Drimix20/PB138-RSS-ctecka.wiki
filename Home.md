# PB138-RSS-čtečka

Vytvořte desktopovou aplikaci pro čtení RSS zdrojů, aplikace umožní zadání URL RSS feedu, načtení, uložení pro offline čtení, šablonu pro zobrazení jako (X)HTML

* Aplikace provádí pravidelné refreshování feedů.
* Aplikace stahuje xml soubory a ukládá na disk.
* Aplikace je schopná načíst feedy z více zdrojů a kategorizovat je.
* Aplikace by měla být schopná využít i metadata feedů (ikony, ...).
* Aplikace má režim náhled (částečná informace o feedu, nezobrazuje celý článek, ale pouze počáteční část) a pak celkový pohled na feed.
* Aplikace umožňuje základní filtrování feedů.



### Rozdělení práce
**Martin Dřímal** - získávání feedů z linku

**Michaela Bocánova**

**Marek Turis** - šablony pro export do xhtml

**Richard Žember** - gui aplikace

***

1. Vytvoření gui
      * a možnost zadání linku pro feedy (seznam)
*       b požadavek na zobrazení feedů
*       c otevirání linku v prohlížeči
2. Získávání feedů z linku
      a refrešovací interval
3. Ukládání feedů
      a parsování feedů
3. Filtrování zobrazených feedů
      a kategorie
      b fulltextové vyhledávání
4. Kategorie
      a definovani kategorii
      b ukladani do xml
      




