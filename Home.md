# Certifikát otevřených dat: poznámky k české lokalizaci

Celý „certifikát“ v obecném smyslu jsou tři věci: (1) webová aplikace, (2) formulář, který se v téhle aplikaci zobrazí, a (3) vygenerovaný certifikát. Tohle rozdělení lokalizaci trochu komplikuje, protože texty nejsou vždy pohromadě a bývá těžké zjistit, kde a v jakém kontextu se který řetězec zobrazí. Například ve zdrojových souborech formuláře (tedy té druhé z výše vyjmenovaných částí) jsou řetězce jak pro interaktivní formulář, který uživatelé vyplňují, tak řetězce pro výsledný vygenerovaný certifikát. Tyto řetězce jsou občas úplně stejné, občas se liší třeba jen velikostí písmen, občas se drobně liší formulací. Je potřeba si uvědomovat, do které části aplikace který řetězec patří.

## Proces lokalizace

Původní proces lokalizace víceméně počítal s ruční úpravou zdrojových XML souborů formuláře. Jelikož to nebylo ideální pro technicky méně zdatné překladatele, vznikl v anglickém týmu mix různých spreadsheetů a skriptů, které měly lokalizaci usnadnit. V posledních několika měsících se lokalizace pomalu přesouvá do externího nástroje [Transifex](http://www.transifex.com), kde by měla být výrazně pohodlnější. Než se ale nový proces usadí, dá se říct, že žádný pevný proces neexistuje a nejjistější autoritativní zdroj informací nabízí zdrojové soubory přímo v repository.

## Kde co najít

* Výsledná aplikace běží na webu [certificates.theodi.org](https://certificates.theodi.org).
* Zdroje aplikace i formuláře jsou na [GitHubu ODI](https://github.com/theodi/open-data-certificate).
* Právní část formuláře je v souboru [`certificate.CZ.xml`](prototype/jurisdictions/certificate.CZ.xml), zbytek v souboru [`certificate.cz.xml`](prototype/translations/certificate.cz.xml).

## Poznámky k české lokalizaci

### Licencování

Pro české právní prostředí bylo potřeba přepsat otázky ohledně autorských a databázových práv, viz diskuzi a diagram v [#4](https://github.com/zoul/open-data-certificate/issues/4). Licence obecně vyžadují při lokalizaci větší péči, protože se nejde jednoduše odvolat na jejich anglické verze – viz [projekt české lokalizace Creative Commons](http://www.creativecommons.cz).