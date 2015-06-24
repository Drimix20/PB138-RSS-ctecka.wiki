[<< Dokumentácia](https://github.com/Drimix20/PB138-RSS-ctecka/wiki/Dokument%C3%A1cia)
***


Po pridaní URL užívateľom sa obsah RSS feedu uloží do súboru feeds.xml. Obsahuje údaje o každom zdroji, ktorý užívateľ pridal, a samozrejme články z jednotlivých zdrojov.

Koreňový element sources obsahuje elementy source reprezentujúce jeden RSS zdroj. Každý zdroj má atribút category, ktorý špecifikuje, do ktorej užívateľom vytvorenej kategórie zdroj patrí. Uzly item predstavujú jednotlivé články. Tento Súbor je validovaný súborom sources.xsl.

Súbor temporary-feeds.xml je štruktúrou identický súboru feeds.xml, obsahuje však iba zdroje patriace do kategórií, ktoré si užívateľ praje vidieť (tlačidlo Select Category). Tento súbor sa cez šablónu app-sources.xsl transformuje do HTML a predá textovému oknu na zobrazenie.

V prípade exportu do osobitného súboru HTML sa používa šablóna sources.xsl.



```
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<sources>
    <source category="tech" url="http%3A%2F%2Fwww.dsl.sk%2Fexport%2Frss_articles.php">
        <title><![CDATA[DSL.sk]]></title>
        <link><![CDATA[http://www.dsl.sk/]]></link>
        <description><![CDATA[Digitálny Svet pod Lupou. Portál o počítačoch a Internete, o DSL technológii a iných digitálnych technológiách dneška a zajtrajška.]]></description>
        <language><![CDATA[sk]]></language>
        <copyright/>
        <pubDate><![CDATA[Wed, 24 Jun 2015 12:12:00 GMT]]></pubDate>
        <item>
            <title><![CDATA[Google šetrí, ruší u Kalendáru SMS notifikácie]]></title>
            <description><![CDATA[Google šetrí, ruší u Kalendáru SMS notifikácie]]></description>
            <link><![CDATA[http://www.dsl.sk/article.php?article=17154]]></link>
            <pubDate><![CDATA[Tue, 23 Jun 2015 07:34:00 GMT]]></pubDate>
            <author/>
            <guid/>
        </item>
    <source category="none" url="website.com/rss">
        <title><![CDATA[Another source]]></title>
        <link><![CDATA[http://website.com]]></link>
        <description><![CDATA[A description.]]></description>
        <language><![CDATA[en]]></language>
        <copyright/>
        <pubDate><![CDATA[Wed, 2 Jun 2015 12:12:12GMT]]></pubDate>
        <item>
            <title><![CDATA[Title]]></title>
            <description><![CDATA[Description]]></description>
            <link><![CDATA[http://website.com/article/123456]]></link>
            <pubDate><![CDATA[Sat, 20 Jun 2015 07:58:00 GMT]]></pubDate>
            <author/>
            <guid/>
        </item>
    </source>
</sources>
```