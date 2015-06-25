#Martin Dřímal

## Odvedena prace

* Parsovani RssFeedu z url adresy
* Planovac pro stahovani RssFeedu
* Export konfigurace zdroju RssFeedu
* Import konfigurace zdroju RssFeedu
* Funkcionalita kontaineru s RssFeedy
* Implementace funkcionality Gui elementu

### Parsovani RssFeedu z url adresy
Pomoci streamu jsou parsovany zpravy jednotlivych RssFeedu a pak ukladany do kontaineru. Ukladany jsou pouze nove zpravy, ktere jeste nebyly stazeny. Nezavislost na verzi Rss.

### Planovac pro stahovani RssFeedu
Mame vytvoreny downloader pomoci trid z package java.util.concurrent. Downloader se konfiguruje pomoci gui i pomoci konfiguracniho xml souboru. Zdroj je definovan pomoci url, definovaneho jmena, inicalniho casu pro stahovani a periodickeho intervalu stahovani.

### Import konfigurace zdroju RssFeedu
Pri startu aplikace se nejdrive nacte konfigurace zdroju pro stahovani RssFeedu. Uzivatel muze tento konfiguracni soubor upravovat a definovat tak nove zdroje RssFeedu. Soubor je pri importu validovan a pokud neni validni, tak se konfigurace nenacte.


### Export konfigurace zdroju RssFeedu
Pri startu aplikace se nejdrive nacte konfigurace zdroju. Po ukonceni aplikace se ulozi aktualni zdroje do konfiguracniho souboru. Slouzi pro trvale ulozeni konfigurace aplikace.

### Funkcionalita kontaineru s RssFeedy
Implementace pomoci java.util.concurrent package. Implementovana vlastni funkcionalitakontaineru a definovan pristup pomoci rozhrani.

### Implementace funkcionality Gui elementu
Implementace tlacitek AddFeed, removeFeed, selectCategory, removeFromCategory a nektere genericke tridy pro vyber prvku ze seznamu.