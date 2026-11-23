## Uudet järjestelmäasetukset

### AdditionalContentLog

Asetuksen kuvaus: Kerää lokia / Älä kerää lokia HTML-muokkauksiin, uutisiin, sivuihin ja muihin sisältöihin tehdyistä muutoksista, jotka on tehty Lisäsisältö-työkalulla.

Oli aiemmin nimeltään NewsLog.

Suositus: Sama kuin aiemmin oli NewsLog-asetuksessa

### AllNoticeCSS

Asetuksen kuvaus: Käytä seuraavia CSS-määrityksiä kaikissa ilmoituksissa riippumatta viestitavasta: 

Suositus: Kimpan päätöksen mukaisesti

### AllNoticeStylesheet

Asetuksen kuvaus: Käytä tyylitiedostoa, jonka sijainti on xxx kaikissa ilmoituksissa. (Anna täydellinen URL-osoite, joka alkaa merkkijonolla http://.)

Suositus: Ei käytetä

### AllowFineOverrideRenewing

Asetuksen kuvaus: Salli/Älä salli virkailijan manuaalisesti ohittaa ja lainata asiakkaalle, jolla on enemmän maksuja kuin mitä FineNoRenewals-järjestelmäasetuksessa on määritelty.

Suositus: Kimpan päätöksen mukaisesti

### AllowHoldCheckoutOverride

Asetuksen kuvaus: Salli/Älä salli virkailijan ohittaa ja lainata niteitä, joissa on varaus toiselle asiakkaalle. Jos tätä ei sallita, varatun tai noudettavissa olevan varauksen lainaus estetään eikä virkailijalle tule ohituksen mahdollisuutta. 

Suositus: Kimpan päätöksen mukaisesti

### AnonymizeLastBorrower ja AnonymizeLastBorrowerDays

Asetuksen kuvaus: Anonymisoi/Älä anonymisoi niteen viimeisin lainaaja x vuorokauden jälkeen.

Vaatii toimiakseen anonymize_last_borrowers.pl ja batch_anonymize.pl ajastetut ajot.

Suositus: ?

### ApiKeyLog

Asetuksen kuvaus: Kerää lokia/Älä kerää lokia API-avainten lisäämisestä, poistamisesta, peruuttamisesta ja aktivoinneista. 

Suositus: Päälle

### AutomaticRenewalPeriodBase

Asetuksen kuvaus: Lainoja uusittaessa automaattisesti, uusi eräpäivä määritellään lainan vanhan eräpäivän mukaan / uusintapäivän mukaan (ts. tämä päivä). Manuaalisten uusintojen osalta katso järjestelmäasetusta ManualRenewalPeriodBase.

Suositus: Automaattiset uusinnat eivät ole käytössä, mutta varalta valinnaksi sama kuin ManualRenewalPeriodBase-järjestelmäasetuksessa.

### autoMemberNumValue

Asetuksen kuvaus: Seuraava automaattisesti generoitu kortin numero on vähintään xxxx VAROITUS: Koha hallinnoi tätä arvoa automaattisesti eikä sitä yleensä saa muuttaa. Koha luo aina seuraavan kortin numeron sen mukaan, kumpi on suurempi: tämä laskuri tai suurin tällä hetkellä käytössä oleva numero. Tämän seurauksena laskurin alentamisella on vaikutusta vasta sitten, kun täytetystä numerosta vastaava asiakas on poistettu tai korttinumeroa on korjattu. Pienennä sitä vain, jos laskuri on täynnä vahingossa syötetyn viivakoodin vuoksi tai suuren testikortti määrän vuoksi ja olet varma, että asettamasi arvo ei koskaan vastaa nykyisen tai poistetun asiakkaan kirjastokortin numeroa. Sen asettaminen liian alhaiseksi luo riskin, että käytetään uudelleen aiemmin käytetyn kortin numero, joka voi antaa uuden asiakkaalle tahattoman pääsyn kolmannen osapuolen palveluihin, jotka liittyvät alkuperäiseen kirjastokortin numeron haltijaan. 

Liittyy asetukseen autoMemberNum, jolla voi määrittää luodaanko automaattisesti asiakaalle kirjastokortin numeroarvo cardnumber-kenttään.

Suositus: Älä koske

### DisplayAddHoldGroups

Asetuksen kuvaus: Salli / Älä salli tehdä useamman tietueen varausryhmiä, jotka voivat täyttyä yhden ryhmään kuuluvan tietueen niteellä 

Tämä on pääkytkin varausryhmille / rinnakkausvarauksille.

[Toiminnon kuvaus](https://github.com/KohaSuomi/Koha-26x/wiki/Uutta-versiossa-26.xx#varausryhm%C3%A4t-tai-rinnakkaisvaraukset)

Finna ei tue toimintoa. Jos se halutaan sinne, pitää siitä tehdä kehitysehdotus Finna-toimistoon.

Suositus: Kimpan päätöksen mukaan

### DisplayPublishedDate

Asetuksen kuvaus: Näytä / Älä näytä kausijulkaisunumeron (nide) julkaisupäivä verkkokirjastossa ja perustiedot-näytöllä virkailijaliittymässä. 

[Toiminnon kuvaus](https://github.com/KohaSuomi/Koha-26x/wiki/Uutta-versiossa-26.xx#uusi-j%C3%A4rjestelm%C3%A4asetus-displaypublisheddate-jolla-voi-m%C3%A4%C3%A4ritt%C3%A4%C3%A4-n%C3%A4ytet%C3%A4%C3%A4nk%C3%B6-kokoelmat-taulukossa-niteen-vastaanottop%C3%A4iv%C3%A4-vai-ei)

Suositus: Kimpan päätöksen mukaan

### EdifactLSL

Asetuksen kuvaus: Määritä alisijainnin koodi (GIR:LSL) niteissä älä huomioi/kokoelma/hyllypaikka kenttään.

Suositus: älä huomioi
 
### ElasticsearchBoostFieldMatchAmount

Asetuksen kuvaus:  Salli/Älä salli toisen 'vastaavuus'-kentän lisääminen Elasticsearchin kyselyyn osuvuuden tehostamiseksi arvolla x

Asetus koskee tuota "arvolla x" -osiota.

Suositus: Testattava, ei vielä suositusta

### ElasticsearchEnableZebraQueue

Asetuksen kuvaus: Salli/Älä salli kohteiden lisääminen Zebran indeksointijonoon sen jälkeen, kun ne on indeksoitu Elasticsearchillä. Tämä asetus kannattanee olla 'Älä salli', ellei haluta Kohan toimivan Z39.50- tai SRU-palvelimena. 

Suositus: [ei vielä tietoa](https://github.com/KohaSuomi/Koha-26x/wiki/Uutta-versiossa-26.xx#uusi-j%C3%A4rjestelm%C3%A4asetus-elasticsearchenablezebraqueue)


### ElasticsearchEscapeCharacters ja OpacElasticsearchEscapeCharacters

Asetusten kuvaus: 
Seuraavat merkit ohitetaan aina virkailijaliittymän hauissa (Elasticsearchillä):
Seuraavat merkit ohitetaan aina verkkokirjastohauissa (Elasticsearchillä):

Suositus: Testattava

### ElasticsearchPreventAutoTruncate

Asetuksen kuvaus: Lista hakukentistä (indekseistä) (erotettuna | tai , -merkeillä), joita ei saa katkaista automaattisesti Elasticsearchissä vaikka QueryAutoTruncate olisi päällä:

Oli aiemmin nimeltään ESPreventAutoTruncate.

Suositus: Samat arvot kuin ESPreventAutoTruncate oli aiemmin

### EmailNoticeCSS

Asetuksen kuvaus: Käytä kaikissa sähköposti-ilmoituksissa seuraavia CSS-määrityksiä: 

Suositus: Kimpan päätöksen mukaan

### EmailNoticeStylesheet

Asetuksen kuvaus: Käytä tyylitiedostoa, jonka sijainti on xxx sähköposti-ilmoituksissa. (Anna täydellinen URL-osoite, joka alkaa merkkijonolla http://.) 

Suositus: Ei käyttöön

### EnableBooking

Asetuksen kuvaus: Salli / Älä salli käyttövarausten tekeminen

Pääkytkin käyttövarauksille.

Kun asetus on pois päältä, piilotetaan käyttöliittymästä kaikki käyttövarauksiin liittyvät valinnat ja välilehdet. Jos asetukseen laittaa Älä salli, voi [IntranetUserCSS-asetuksesta poistaa toimintoon liittyvät piilotukset](https://github.com/KohaSuomi/Koha-26x/wiki/IntranetUserCSS#bookingsk%C3%A4ytt%C3%B6varaukset--piilotukset).

Suositus: Kimpan päätöksen mukaan

### FilterSearchResultsByLoggedInBranch

Asetuksen kuvaus: Näytä / Älä näytä Paikka-sarakkeen yläpuolella nappula, jolla voi suodattaa näkyville, kuinka monta nidettä nimekkeellä on kirjautumiskirjastossa.

[Toiminnon kuvaus](https://github.com/KohaSuomi/Koha-26x/wiki/Uutta-versiossa-26.xx#tiedonhaun-hakutuloslistalle-mahdollisuus-suodattaa-n%C3%A4kyville-vain-kirjautumiskirjaston-niteet)

Suositus: Kimpan päätöksen mukaan

### FineNoRenewals

Asetuksen kuvaus: Salli asiakkaan tai henkilökunnan uusia lainat, jos asiakkaalla on vähemmän kuin x EUR maksamattomia maksuja (jätä kenttä tyhjäksi, jos rajoitus ei ole käytössä). 

Korvaa asetuksen OPACFineNoRenewals

Suositus: Sama kuin aiemmin OPACFineNoRenewals-järjestelmäasetuksessa

### FineNoRenewalsBlockAutoRenew

Asetuksen kuvaus: Jos asiakkaalla on maksuja enemmän kuin FineNoRenewals-asetuksessa määritetään, estä/salli automaattinen lainojen uusinta.

Korvaa asetuksen  OPACFineNoRenewalsBlockAutoRenew 

Suositus: Sama kuin aiemmin OPACFineNoRenewalsBlockAutoRenew-järjestelmäasetuksessa

### FineNoRenewalsBlockSelfCheckRenew

Asetuksen kuvaus: Jos asiakkaalla on maksuja enemmän kuin FineNoRenewals-asetuksessa määritetään, salli/estä lainojen uusinta itsepalvelulainauksessa.

Suositus: Kimpan päätöksen mukaan

### FineNoRenewalsIncludeCredits

Asetuksen kuvaus: Sisällytä/Älä sisällytä voimassa olevat credit-maksut, kun sovelletaan FineNoRenewals-järjestelmäasetusta asiakkaille.

Suositus: Sisällytä

### FutureHoldsBlockRenewals

Asetuksen kuvaus: Salli/Älä salli viivästettyjen varausten (kuten edellä määritetty) estää uusinnat.

Liittyy asetukseen ConfirmFutureHolds

Suositus: Kimpan päätöksen mukaan / Älä salli estää

### LostChargesControl

Asetuksen kuvaus: Käytä seuraavaa kadonneeksi määritettyjen niteiden maksusääntöä: niteen kotikirjasto / asiakkaan kotikirjasto / kirjautuneen käyttäjän kotkirjasto

Suositus: Kimpan päätöksen mukaan

### ManualRenewalPeriodBase

Asetuksen kuvaus: Lainoja manuaalisesti uusittaessa uusi eräpäivä määritellään uusintapäivän mukaan (ts. tämä päivä) / lainan vanhan eräpäivän mukaan. Automaattisten uusintojan osalta katso AutomaticRenewalPeriodBase-asetus

Korvaa asetuksen RenewalPeriodBase

Suositus: Sama kuin RenewalPeriodBase-asetuksessa aiemmin (uusintapäivän mukaan)

### OPACTableColExpandedByDefault

Asetuksen kuvaus: Laajenna/Älä laajenna taulukot oletuksena verkkokirjastossa, kun selaimen näkymää suurennetaan tai verkkokirjastoa käytetään mobiilinäkymässä. 

Koskee Kohan OPACia ja testien mukaan toimii siellä huonosti.

Suositus: Älä laajenna

### PatronAgeRestriction

Asetuksen kuvaus: Asiakkaan yläikäraja rekisteröimisessä:
Huomioi: Jos tyhjä, asiakkaan rekisteröitymistä ei rajoiteta iän mukaan.

Tällä asetuksella voi asettaa kaikille asiakkaille yhteisen yläikärajan. Asiakastyypille määritetty yläikäraja menee tämän ohi. Tämän ajatuksena ilmeisesti on estää esim. 125 vuotta vanhojen asiakkaiden tallentamisen asiakasrekisteriin.

Esimerkissä yläikärajaksi määritetty 30 vuotta:

<img width="423" height="98" alt="kuva" src="https://github.com/user-attachments/assets/3955dbac-00f4-42c8-8eba-1fcf6313ec7f" />

Suositus: Kimpan päätöksen mukaan

### PreventWithdrawingItemsStatus

Asetuksen kuvaus: Estä niteen merkitseminen pois kierrosta -tilaan, kun niteellä on seuraavat tilat: Select all / Kuljetettavana / Lainassa

Suositus: Kimpan päätöksen mukaan

### PrintNoticeCSS

Asetuksen kuvaus: Käytä tulostettavissa ilmoituksissa seuraavia CSS-määrityksiä:

Suositus: Kimpan päätöksen mukaan

### PrintNoticeStylesheet

Asetuksen kuvaus: Käytä tyylitiedostoa, jonka sijainti on xxx tulostettavissa ilmoituksissa. (Anna täydellinen URL-osoite, joka alkaa merkkijonolla http://.) 

Suositus: Ei käyttöön

### PrintSlipCSS

Asetuksen kuvaus: Käytä kaikissa tulostettavissa kuiteissa seuraavia CSS-määrityksiä: 

Suositus: Kimpan päätöksen mukaan

### PrintSlipStylesheet

Asetuksen kuvaus: Käytä tyylitiedostoa, joka sijaitsee osoitteessa xxx tulostettavissa kuiteissa. (Anna täydellinen URL-osoite, joka alkaa merkkijonolla http://.) 

Suositus: Ei käyttöön

### ShowPatronFirstnameIfDifferentThanPreferredname

Asetuksen kuvaus: Näytä / Älä näytä asiakkaan etunimi hakutuloksissa, jos hänen kutsumanimi on eri.

[Toiminnon kuvaus](https://github.com/KohaSuomi/Koha-26x/wiki/Uutta-versiossa-26.xx#uusi-showpatronfirstnameifdifferentthanpreferredname-j%C3%A4rjestelm%C3%A4asetus)

Suositus: Kimpan päätöksen mukaan

### TitleHoldFeeStrategy

Asetuksen kuvaus: Kun tehdään tietuetasoinen varaus ja sen eri niteet voivat aiheuttaa erisuuruisen varausmaksun, valitse maksun suuruudeksi korkein mahdollinen maksu / alhaisin mahdollinen maksu / yleisin maksu.

Suositus: Kimpan päätöksen mukaan

### UseHoldsQueueFilterOptions

Asetuksen kuvaus: Käytä / Älä käytä Jos valittuna "Käytä" varausjono antaa ensin mahdollisuuden suodattaa tuloksia. Jos valittuna "Älä käytä", varausjono näyttää heti koko jonon kirjautuneelle kirjastolle ja tuloksia voidaan suodattaa jälkikäteen.

Jos valittuna on Käytä, näytetään Varausjono-raportin aukaistessa ensin suodatusvaihtoehdot. Vasta OK-napin painalluksella saa esiin valitun suodatuksen mukaiset varaukset.

<img width="1485" height="317" alt="kuva" src="https://github.com/user-attachments/assets/3980f417-9ce1-4d1b-85bd-efd939886548" />

Jos valittuna on Älä käytä, näytetään heti tulokset kirjatumiskirjastolle ja vasemman reunan hakulaatikon kautta tuloksia voi suodattaa.

<img width="1010" height="427" alt="kuva" src="https://github.com/user-attachments/assets/fd828448-7346-4b87-9058-bccadc9dbb35" />

Suositus: Kimpan päätöksen mukaan


### UseLibraryFloatLimits

Asetuksen kuvaus: Käytä / Älä käytä kelluvan kokoelman kokorajoja määrittääksesi, pitääkö nide siirtää toiseen kirjastoon palautettaessa.

Toiminto aktivoi uuden Kirjaston kelluvan kokoelman kokorajat -toiminnon Ylläpidossa. Toiminnossa voi määrittää, kuinka monta nidettä per nidetyyppi kirjastossa voi kellua. Eli kyseessä on jonkintyyppinen tasapainotustyökalu. Jos palautuskirjastossa on saavutettu maksimimäärä niteitä, joita siellä saa kellua, saa virkailija pyynnön siirtää nide sellaiseen kirjastoon, jossa on vähiten niteitä suhteessa nidetyypin sallittuun määrään.

<img width="1504" height="426" alt="kuva" src="https://github.com/user-attachments/assets/ef2c0441-add3-442c-9605-7493f9c8c2df" />

Suositus: Kimpan päätöksen mukaan

## Poistuneet järjestelmäasetukset

* BakerTaylorBookstoreURL
* BakerTaylorEnabled
* BakerTaylorPassword
* BakerTaylorUsername
* NoticeCSS 
  - korvattu AllNoticeCSS, EmailNoticeCSS, PrintNoticeCSS -asetuksilla
* OPACFineNoRenewals 
  - korvattu FineNoRenewals-asetuksella
* OPACFineNoRenewalsBlockAutoRenew 
  - korvattu FineNoRenewalsBlockAutoRenew-asetuksella
* OPACFineNoRenewalsIncludeCredits 
  - korvattu FineNoRenewalsIncludeCredits-asetuksella
* RenewalPeriodBase 
  - korvattu ManualRenewalPeriodBase-asetuksella
* SlipCSS 
  - korvattu PrintSlipCSS-asetuksella
* SpineLabelShowPrintOnBibDetails 
  - asetus ei ole enää tarpeen, koska kokoelmat-taulukon sarakkeiden näkyvyys on määritettävissä taulujen asetuksissa.
* IntranetReportsHomeHTML 
  - muutettu HTML-muokkaukseksi
* OPACHoldingsDefaultSortField 
  - määritys siirtynyt taulujen asetuksiin

## Uudelleennimetyt järjestelmäasetukset

* ESPreventAutoTruncate nimetty uudelleen muotoon ElasticsearchPreventAutoTruncate
* NewsLog nimetty uudelleen muotoon AdditionalContentLog