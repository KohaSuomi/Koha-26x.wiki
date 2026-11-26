## Tehdään seuraavat muutokset ennen versionvaihtoa

* Redusoidaan nextit tuotannosta
* Tarkistetaan onko moduulien toiminnallisuutta siirretty käyttämään Vue:a. Luodaan tarvittaessa näille avaukset Apachen-asetuksiin.
  * Ainakin lisättävä `RewriteRule ^/cgi-bin/koha/sip2/.*$ /cgi-bin/koha/sip2/sip2.pl [PT]`, jotta sip-tunnusten hallinta ei heitä 404-erroria sivun päivittämisen yhteydessä
  * Lisättävä myös Kaukolaina-moduulin ja ERM-moduulin vastaavat asetukset samoista syistä.
  * **26.11.2026 Ylläolevat asetukset lisätty next-ympäristöjen Apachen asetuksiin.**

### koha-conf.xml

koha-conf.xml-tiedostoon on lisätty ainakin seuraavat uudet asetukset:
* `max_statement_time`, jolla voi määrittää, kuinka kauan yksittäinen raportti voi ajautua ja se keskeytetään automaattisesti, jos aika täyttyy
* `total_running_reports_per_user_limit`, jolla voi määrittää kuinka montaa raporttia käyttäjä voi ajaa yhtäaikaisesti.

Tiketti [Raporttien uudet koha-conf muuttujat #122](https://github.com/KohaSuomi/Koha-26x/issues/122)

### Perl-moduulit

Päivitetään seuraavat Perl-moduulit:
- GD::Barcode::QRcode
- PDF::Reuse
- PDF::Reuse::Barcode

Tiketti [Perl-moduulien päivitys #123](https://github.com/KohaSuomi/Koha-26x/issues/123)

## Versionvaihdon aloitus

### Cronit

* pysäytetään viestiliikenne su-iltana
* ajetaan ODUE:t, PREDUEDGST ja DUEDGST viestijonoon valmiiksi maanantaina -> lähetys sitten kun viestiliikenne taas käynnistetään
* [Kimppojen asiakasviestien käynnistäminen-tiketit ](https://github.com/KohaSuomi/Koha-26x/issues?q=is%3Aissue+is%3Aopen+asiakasviestinn%C3%A4n)
* ajetaan maksut
* muistetaan tarkistaa että pluginien ym. cronjobit on linkitettu oikein cronjobs-hakemistoon

## Tehdään seuraavat muutokset versionvaihdon yhteydessä

* Sarake sub_location nimetään uudestaan sublocationiksi. Vaihto tehdään automaattisesti kantojen päivityksen yhteydessä. Raportit, Tarratulostustyökalu ja asetukset korjataan automaattisesti kantojen päivityksen yhteydessä (kts. tiketti [Raportit, Tarratulostustyökalu ja asetukset: items.sub_location sarakkeen muuttaminen](https://github.com/KohaSuomi/Koha-26x/issues/124)).

## Tehdään seuraavat muutokset versionvaihdon jälkeen

## Seurattava ja tarkkailtava heti versionvaihdon jälkeen

* taustatyöjonon pysyminen ajantasalla
* taustatöiden onnistuminen:
  * Jos ongelmia ilmenee, syy voi todennäköisesti olla skeemaan tulleissa muutoksissa (esim. sublocation-muutos).
    * Tähän auttaa elmer daemonin täydellinen uudelleenkäynnistys (stop, start).

## Työjärjestys

* Työjärjestys on kirjattu ylös [tänne](https://github.com/KohaSuomi/koha-suomi-utility/blob/master/docs/principio.md#versiop%C3%A4ivitykset).

## Nexteiltä kopioitavat tiedot

* next-kannoista kopioidaan tuotantoon:
  * järjestelmäasetukset
  * intranetJS-liitännäisten asetukset/määritykset