Do súbora configuration.xml sa pri vypnutí zaznamenávajú informácie o feedoch. Pri opätovnom zapnutí sa z neho toto info načíta a stiahnu sa feedy, s ktorými užívateľ naposledy aplikáciu vypol.

Koreňový element sources obsahuje elementy source s parametrom name (užívateľom zadaný názov feedu), pod ním je element url obsahujúci URL zdroja a elementy init a refresh špecifikujúce obnovovací interval.

