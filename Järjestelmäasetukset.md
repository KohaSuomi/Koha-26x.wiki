## Uudet järjestelmäasetukset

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

Suositus:

### ApiKeyLog

Asetuksen kuvaus:  Kerää lokia/Älä kerää lokia API-avainten lisäämisestä, poistamisesta, peruuttamisesta ja aktivoinneista. 

Suositus:

### AutomaticRenewalPeriodBase

Asetuksen kuvaus: Lainoja uusittaessa automaattisesti, uusi eräpäivä määritellään lainan vanhan eräpäivän mukaan / uusintapäivän mukaan (ts. tämä päivä). Manuaalisten uusintojen osalta katso järjestelmäasetusta ManualRenewalPeriodBase.

Suositus: Automaattiset uusinnat eivät ole käytössä, mutta varalta valinnaksi sama kuin ManualRenewalPeriodBase-järjestlemäasetuksessa.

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

### EmailNoticeCSS

Asetuksen kuvaus: Käytä kaikissa sähköposti-ilmoituksissa seuraavia CSS-määrityksiä: 

Suositus: Kimpan päätöksen mukaan

### EmailNoticeStylesheet

Asetuksen kuvaus: Käytä tyylitiedostoa, jonka sijainti on xxx sähköposti-ilmoituksissa. (Anna täydellinen URL-osoite, joka alkaa merkkijonolla http://.) 

Suositus: Ei käyttöön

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

* ManualRenewalPeriodBase
* OPACTableColExpandedByDefault
* 
* PatronAgeRestriction
* PrintNoticeCSS
* PrintNoticeStylesheet
* PrintSlipCSS
* PrintSlipStylesheet
* TitleHoldFeeStrategy
* UseHoldsQueueFilterOptions
* UseLibraryFloatLimits
* autoMemberNumValue
* AdditionalContentLog
* DisplayAddHoldGroups
* DisplayPublishedDate
* ElasticsearchPreventAutoTruncate
* EnableBooking
* FacetSortingLocale
* FilterSearchResultsByLoggedInBranch
  * [Toiminnon kuvaus](https://github.com/KohaSuomi/Koha-26x/wiki/Uutta-versiossa-26.xx#tiedonhaun-hakutuloslistalle-mahdollisuus-suodattaa-n%C3%A4kyville-vain-kirjautumiskirjaston-niteet)
* PreventWithdrawingItemsStatus
* ShowPatronFirstnameIfDifferentThanPreferredname

## Poistuneet järjestelmäasetukset

* BakerTaylorBookstoreURL
* BakerTaylorEnabled
* BakerTaylorPassword
* BakerTaylorUsername
* NoticeCSS
* OPACFineNoRenewals
* OPACFineNoRenewalsBlockAutoRenew
* OPACFineNoRenewalsIncludeCredits
* RenewalPeriodBase
* SlipCSS
* SpineLabelShowPrintOnBibDetails
* IntranetReportsHomeHTML
* OPACHoldingsDefaultSortField

## Uudelleennimetyt järjestelmäasetukset

* ElasticsearchPreventAutoTruncate renamed as ElasticsearchPreventAutoTruncate
* NewsLog renamed as AdditionalContentLog