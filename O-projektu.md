# O projektu
Jedná se o serverovou aplikaci s webovým uživatelským rozhraním. Cílem je usnadnit aktivity v rámci zaměstnanecké agendy – primárně správa sick-days (počet dní, kdy může zaměstnanec zůstat doma např. s nachlazením aniž by musel k lékaři pro neschopenku) a zpracování xsl dokumentů s docházkou do podoby vhodné pro účetnictví.

## Primární pohledy dle role uživatele
* **zaměstnanec** - vidí svá data, může vybrat sickday
* **zaměstnavatel** - vidí a edituje v podstatě vše

## Mimo-funkční požadavky
* projekt bude vyvíjen zde jako opensource
* kvalitní testy (minimálně jednotkové a funkcionální)
* napojení na CI/CD server včetně konfigurace (pravděpodobně Travis)
* dockerfile umožňující snadné spuštění v dockeru
* dokumentace architektury a splnění běžných požadavků na kvalitu implementace (dodržení best-practices, oop návrhu, okomentování kódu apod.)

## Požadované technologie pro vývoj
* Backend: Java, Spring Boot, MariaDB. Žádné ORM.
* Frontend: Angular
* Testy: JUnit, Robot Framework (UI), Postman (WS-api)