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
 
* ElasticsearchBoostFieldMatchAmount


* ElasticsearchEnableZebraQueue
  * [MITÄ TÄHÄN KANNATTAA VALITA?](https://github.com/KohaSuomi/Koha-26x/wiki/Uutta-versiossa-26.xx#uusi-j%C3%A4rjestelm%C3%A4asetus-elasticsearchenablezebraqueue)
* ElasticsearchEscapeCharacters
* EmailNoticeCSS
* EmailNoticeStylesheet
* FineNoRenewals
* FineNoRenewalsBlockAutoRenew
* FineNoRenewalsBlockSelfCheckRenew
* FineNoRenewalsIncludeCredits
* FutureHoldsBlockRenewals
* LostChargesControl
* ManualRenewalPeriodBase
* OPACTableColExpandedByDefault
* OpacElasticsearchEscapeCharacters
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