Úkoly

Vytvoření gui
možnost zadání linku pro feedy (seznam)
požadavek na zobrazení feedů
otevirání linku v prohlížeči
Získávání feedů z linku
refrešovací interval
Ukládání feedů
parsování feedů
Filtrování zobrazených feedů
kategorie
fulltextové vyhledávání
Kategorie
definovani kategorii
ukladani do xml
Návrh GUI aplikácie (28. 4.)

![](http://i.imgur.com/manpFmn.png)

Skutočná podoba GUI (7. 5. 2015)

![](http://i.imgur.com/jd2Tcfp.png)

ukladat sa bude všetko, načitavat tiež všetko, p
pri stiahnutí feedu sa obnový xml súbor a obnoví zobrazovací panel
v okne sa budú zobrazovat feedy v html
pridat kagetorie do ulozneho xml a do transformaci
XML zalezitosti

přepsat ukladanie pomoci java xml api - mayo505 (hotovo)
validace configuration.xml -> zobrazeni chyby - Richard
validate kategorii - Misa
validace ulozenych feedu (xml) - mayo505 (hotovo)
transformace do html pro nase gui - Richard
transformace do html pro weby mayo505 (hotovo)
GUI implementace

Add Feed - Drimal (hotovo)
Remove Feed - Drimal (hotovo)
Show all - zobrazit uplne vsechno
Add to categry, bez none
Erase from category - dialog s vyberem moznosti, bez none - Drimal
Show category - dialog a uziv vybere jake kategorie - Drimal
New category - muzu vytvorit jakoukoliv kategorii - Drimal
Remove category - dialog s vyberem moznosti, bez none Misa
Filter - Misa

ak nie je nastavená kategoria feed.getCategory().getTitle() vráti "none"