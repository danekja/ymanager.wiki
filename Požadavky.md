## Systémové požadavky

* Přihlášení uživatele
  * Systém umožní uživateli se do aplikace přihlásit.

* Schválení uživatele
  * Systém umožní schválit nového uživatele do aplikace, který se registroval.

* Odhlášení uživatele
  * Systém umožní odhlášení uživatele z aplikace.

* Změna oprávnění
  * Systém umožní změnu úrovně oprávnění pro uživatele.

* Výběr/zrušení pracovního volna
  * Systém umožní vybrat/zrušit datum pracovního volna

* Schválení/zamítnutí pracovního volna
  * Systém umožní zaměstnavateli provést schválení/zamítnutí pracovního volna zaměstnanci

* Nastavení výchozí hodnoty pracovní neschopnosti
  * Systém umožní zaměstnavateli nastavení výchozí hodnoty počtu dnů pracovní neschopnosti pro všechny uživatele.

* Nastavení výchozí hodnoty pracovní neschopnosti pro uživatele
  * Systém umožní uživateli nastavení výchozí hodnoty počtu dnů pracovního volna.

* Nastavení hodnoty přesčasů uživatele
  * Systém umožní zaměstnavateli nastavení počet hodin přesčasů uživatele.

* Upozornění na vypršení platnosti volna
  * Systém umožní upozornit uživatele na blížící se vypršení pracovního volna.

* Nastavení datumu pro upozornění uživatele
  * Systém umožní uživateli nastavení datumu, který upozorní uživatele o blížícím se vypršení platnosti volných dnů.

* Historie změny výchozí hodnoty pracovního volna
  * Systém umožní ukládat změny výchozí hodnoty pracovního volna uživatele.

* Změna lokalizace
  * Systém umožní změnu lokalizace na angličtinu nebo češtinu.

* Import XLS souboru
  * Systém umožní zaměstnavateli import XLS souboru se zaevidovanými dny pracovního volna.

* Export do PDF souboru
  * Systém umožní zaměstnavateli generovat evidované volné dny zaměstnanců do souboru PDF.    

## Mimofunkční požadavky

* Aplikace bude obsahovat testy:
  * jednotkové
  * funkcionální

* Nasazení aplikace přes automatické nástroje

## Technické požadavky

* Webová aplikace ve frameworku AngularJS
* Serverová aplikace v jazyce Java využitím frameworku Spring
* Přihlašování přes Google OAuth
* Data ukládána do databázového systému MariaDB
* Verzovací systém Git
* Zdrojové kódy ukládány na portál github.com
* Aplikace poběží v kontejneru využitím Dockeru