## 2.11 Kehitysympäristö

Käytän CasinoGuide-projektin paikallisessa kehityksessä Docker Composea.
Next.js-sovellus, PostgreSQL-tietokanta ja Mailpit pyörivät omissa konteissaan.

Sovellus on osoitteessa http://127.0.0.1:3002. Käytän PostgreSQL:ää
sovelluksen tietokantana ja Mailpitia testisähköpostien tarkasteluun
osoitteessa http://127.0.0.1:8025.

Docker Composella voin käynnistää palvelut yhdessä ilman, että asennan
PostgreSQL:n ja Mailpitin erikseen koneelleni.
