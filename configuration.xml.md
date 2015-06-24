[<< Dokumentácia](https://github.com/Drimix20/PB138-RSS-ctecka/wiki/Dokument%C3%A1cia)
***
Do súbora configuration.xml sa pri vypnutí zaznamenávajú informácie o feedoch. Pri opätovnom zapnutí sa z neho toto info načíta a stiahnu sa feedy, s ktorými užívateľ naposledy aplikáciu vypol.

Koreňový element sources obsahuje elementy source s parametrom name (užívateľom zadaný názov feedu), pod ním je element url obsahujúci URL zdroja a elementy init a refresh špecifikujúce obnovovací interval. Je validovaný súborom ConfigurationSchema.xsd.

```
<?xml version="1.0" encoding="UTF-8"?>
    <sources>
        <source name="Test">
        <url>http://www.zive.cz/rss/sc-47/default.aspx?rss=1</url>
        <init>0</init>
        <refresh>300</refresh>
    </source>
    <source name="Zdroj_z_gui">
        <url>http://pctuning.tyden.cz/index.php?option=com_ninjarsssyndicator&feed_id=3&format=raw</url>
        <init>0</init>
        <refresh>60</refresh>
    </source>
</sources>
```