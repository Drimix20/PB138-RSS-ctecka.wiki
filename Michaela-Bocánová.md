## Odvedená práca
- Filtrovanie feedov.
- Kategorizovanie do užívateľom vytvorených kategórií.
- Schéma a validácia súboru s uloženými, užívateľom vytvorenými kategóriami.
- Ukladanie do a načítavanie zo súboru categories.xml.
- Odpovedajúce metódy v GUI.

***

### Filtrovanie
- 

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