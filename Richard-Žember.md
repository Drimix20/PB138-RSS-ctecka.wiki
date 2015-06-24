# Richard Žember

## Odvedená práca
* Návrh GUI aplikácie
* Schéma a validácia konfiguračného súboru,
* Šablóna pre zorazenie feedov v aplikácii + zoradenie podľa dátumu publikovania
***

### Návrh GUI aplikácie

* Vytvorenie návrhu v grafickom editore
* Prevedenie návrhu do formy Swing UI pomocou NetBeans
* Editácia parametrov - hlavné textové pole needitovateľné, nastavené na zobrazenie HTML
***
Prvotná verzia UI
![](https://camo.githubusercontent.com/5aae0aed1c86a3dcb18bb0e2583e6a2307399321/687474703a2f2f692e696d6775722e636f6d2f6a6432546366702e706e67)

***
### Schéma a validácia konfiguračného súboru,
* Vytvorená schéma ConfigurationSchema.xsd
* Vytvorená trieda ConfigurationValidator.java určená na validáciu dokumentom proti schéme ConfigurationSchema.xsd
* Implementácia tejto triedy do hlavnej triedy ReaderUI 
* Implementácia triedy CategoryValidator do hlavnej triedy ReaderUI
***
### Šablóna pre zorazenie feedov v aplikácii + zoradenie podľa dátumu publikovania
* Vytvorená šablóna app-sources.xsl určená na transformáciu dát pre zobrazenie v aplikácii
![](http://i.imgur.com/Lw5VoCk.png)

* Funkcionalita hyperlinkov zabezpečená pridaním HyperlinkListener do triedy ReaderUI.java
* Problém zoradenia záznamov
* XSLT funkcia xsl:sort triedi pubDate abecedne
* potreba vytvorenia premennej na preklad slovných častí dátumu na čísla