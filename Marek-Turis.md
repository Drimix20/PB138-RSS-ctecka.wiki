## Marek Turis

### Odvedená práca
* Vytvorenie tried pre ukladanie Containera do súbora a načítanie súboru do Containera
* XSLT Šablóna pre export do HTML a tlačítko v GUI s výberom cieľovej cesty pre uloženie súboru
* XML Schema na validáciu uložených feedov
* Zobrazovanie Containera v GUI a aktualizácia pri zmene

**Vytvorenie tried pre ukladanie Containera do súbora a načítanie súboru do Containera**
* Trieda RssFileWriter zapíše obsah Containera do súbora pomocou API pre prácu s XML
* Trieda RssFileReader s využitím API pre prácu s XML pre načítanie feedov a RssFeedReader pre vytvorenie jednotlivých feedov načíta súbor a feedy uloží do Containera. 

**XSLT Šablóna pre export do HTML a tlačítko v GUI s výberom cieľovej cesty pre uloženie súboru**
* Šablóna pre transformovanie uložených feedov do súboru. Použítie CSS a Javascriptu umožňuje prehľadné prezeranie feedov v prehliadači
* tlačítko "Export to HTML"
* ![Export](http://i.imgur.com/d83XCsN.png)

**XML Schema na validáciu uložených feedov**
* XML Schema pre kontrolu správneho formátu ukladaných feedov. Využité pri načítaní feedov pomocou triedy RssFileReader

**Zobrazovanie Containera v GUI a aktualizácia pri zmene**
* Zobrazenie feedov v Containery pri spustení a automatická aktualizácia pri stiahnutí nových feedov
* Zobrazenie feedov po pretriedení na základe kategórii/hľadaného výrazu