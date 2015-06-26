## Odvedená práca
- Filtrovanie feedov.
- Kategorizovanie do užívateľom vytvorených kategórií.
- Schéma a validácia súboru s uloženými, užívateľom vytvorenými kategóriami.
- Ukladanie do a načítavanie zo súboru categories.xml.
- Odpovedajúce metódy v GUI.

***

### Filtrovanie
- Trieda SearchField.java obsahuje vymenovanie polí (atribútov) feedov a itemov, v ktorých je možné vyhľadávať.
- Trieda SearchCondition.java obsahuje vymenovanie podmienok vyhľadávania.
- Trieda SearchQuery.java umožňuje vytvoriť dotaz pozostávajúci z podmienky, poľa a výrazu. Metódy matchFeed a matchItem rozhodujú, či daný feed/item vyhovuje dotazu.
- Trieda SearchQueryManager.java je interface a SarchQueryManagerImpl jeho implementácia. Umožňuje operácie add, remove a getAllQueries.
- Trieda SearchManager.java je interface a SearchManagerImpl.java jeho implementácia. Umožňuje spustiť prehľadávanie feedov a itemov v kontejneri.
- [Príklad...](https://github.com/Drimix20/PB138-RSS-ctecka/wiki/Príklad-filtrovania)

***

### Postup pri zadaní vyhľadávania
1. Vytvorenie dotazov. (Ak nezáleží, ktorý atribút/pole sa má kontrolovať, nastaviť na ANY.)
1. Nastavenie vyhľadávania pre feedy alebo itemy.
1. Nastavenie, či má byť medzi dotazmi logický súčin alebo súčet.
1. Spustenie vyhľadávania.
1. V prípade potreby vrátenie posledného vyhľadávania.

***

### Kategorizácia
- Vytvorená entitná trieda Category.java, interface CategoryManager.java, implementácia interface CategoryManagerImpl.java.
- Entita kategória má atribút názov kategórie.
- Operácie s entitnou triedou:
    - inicializácia zoznamu kategórií (pridanie kategórie none),
    - create, findByName, delete (u feedoch s odpovedajúcou kategóriou sa nastaví kategória none),
    - showFeedsInCategory filtruje feedy podľa kategórie.

***

### XML súbor categories - schéma, validácia, ukladanie, načítavanie
- Vytvorená schéma CategorySchema.xsd.
- Vytvorená trieda CategoryValidator.java na validáciu proti tejto schéme.
- Vytvorená trieda CategorySaver.java na uloženie kategórií do súboru.
- Vytvorená trieda CategoryLoader.java na načítanie kategórií zo súboru.

***

### GUI
- Implementácia, prípadne ďalšia úprava tlačidiel selectCategory, addToCategory, removeFromCategory, createCategory, deleteCategory a search vrátane dialógov.
- Pomocné metódy na naplnenie a aktualizovanie comboBoxov, načítanie z a uloženie zmien do categories.xml.