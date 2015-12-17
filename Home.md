[![Zapojte se do chatu](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/Motejl/open-data-certificate?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

# Certifikát otevřených dat: Poznámky k české lokalizaci

Certifikát otevřených dat je webová aplikace od britské společnosti [Open Data Institute](http://theodi.org), jeho českou lokalizaci inicioval [Fond Otakara Motejla](http://motejl.cz). Tato stránka je určená pro ty, kteří by rádi pomohli s vývojem aplikace (například hlášením chyb nebo lokalizací). Pokud vás certifikát zajímá spíš z uživatelského pohledu, můžete [pokračovat například tudy](https://certificates.theodi.org/cs/about).

Ještě jste tady? Skvěle :–) Celý „certifikát“ v obecném smyslu jsou tři věci: (1) webová aplikace, (2) formulář, který se v téhle aplikaci zobrazí, a (3) vygenerovaný certifikát. Tohle rozdělení lokalizaci trochu komplikuje, protože texty nejsou vždy pohromadě a bývá těžké zjistit, kde a v jakém kontextu se který řetězec zobrazí. Například ve zdrojových souborech formuláře (tedy té druhé z výše vyjmenovaných částí) jsou řetězce jak pro interaktivní formulář, který uživatelé vyplňují, tak řetězce pro výsledný vygenerovaný certifikát. Tyto řetězce jsou občas úplně stejné, občas se liší třeba jen velikostí písmen, občas se drobně liší formulací. Je potřeba si uvědomovat, do které části aplikace který řetězec patří.

## Zapojte se!

* [Zkuste si certifikovat nějakou českou datovou sadu](https://certificates.theodi.org/cs) a napište nám, pokud je něco špatně přeložené, nesrozumitelné, nefunguje a podobně.
* Projděte si [certifikáty českých datových sad](https://certificates.theodi.org/cs/datasets?utf8=✓&search=&datahub=&level=&jurisdiction=cz) a napište nám, pokud je něco špatně přeložené, nesrozumitelné, nefunguje a podobně.

## Životní cyklus změn

Změny provedené českým lokalizačním týmem probublávají do oficiální aplikace zhruba následující cestou:

1. Na začátku je commit do tohoto repository.
2. Pošleme pull request do anglického repository, [theodi/open-data-certificate](https://github.com/theodi/open-data-certificate).
3. Po úspěšném vyřízení pull requestu se změny výhledově objeví [na testovacím serveru](http://staging.certificates.theodi.org/cs/).
4. Pokud se nic nerozsype, dorazí změna až na [produkční server](https://certificates.theodi.org/cs/).

Pokud vás zajímá, která verze kódu zrovna visí na kterém serveru, podívejte se na [stránku Releases](https://github.com/theodi/open-data-certificate/releases) v anglickém repository. Tagem `CURRENT` je označený produkční server, tagem `STAGING` je označený testovací server. *Produkční a testovací servery mají úplně oddělené databáze, takže například uživatelský účet nebo certifikát založený na testovacím serveru není vidět na produkčním serveru (a naopak, pochopitelně).*

## Odkazy

* [Chyby, které jsme hlásili ODI](https://github.com/theodi/open-data-certificate/issues/created_by/zoul)
* [Opravené chyby, které čekají na merge](https://github.com/Motejl/open-data-certificate/labels/zbývá%20merge)
* [Aktuální seznam commitů v české lokalizační větvi](https://github.com/theodi/open-data-certificate/compare/staging...Motejl:czech-localization-updates)
* [Všechny datové sady v jurisdikci CZ](https://certificates.theodi.org/cs/datasets?utf8=✓&search=&datahub=&level=&jurisdiction=cz)

## Kontakt

Ve Fondu Otakara Motejla má Certifikát na starosti Michal Tošovský, <michal.tosovsky@motejl.cz>. Většinu českého překladu má na svědomí [Tomáš Znamenáček](https://github.com/zoul). Pište mailem, [založte novou jízdenku na GitHubu](https://github.com/Motejl/open-data-certificate/issues), [chatujte na Gitteru](https://gitter.im/Motejl/open-data-certificate).