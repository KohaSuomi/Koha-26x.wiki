## Muuttuneet rimpsut

### Kansikuvan koko ja kansikuvatekstin piilotus

```
/* Säädä perustiedot-sivulla kansikuva tietyn kokoiseksi ja piilota kansikuvateksti. Muuta leveysprosentti tarvittaessa toiseksi */
body#catalog_detail.catalog .bookcoverimg img { max-width: 90%; width: 80%;}
body#catalog_detail.catalog .bookcoverimg div.hint {display:none;}
```

```
/* Säädä hakutuloslistan kansikuva tietyn kokoiseksi ja piilota kansikuvateksti. Muuta leveysprosentti tarvittaessa toiseksi. */ 
body#catalog_results.catalog img { max-width: 90%; }
body#catalog_results.catalog div.no-image {display: none;}
body#catalog_results.catalog td.bookcoverimg div.hint {display:none;}
```

## Ei enää tarpeen

### Säädä viesti asiakkaalle -viestin värejä

/* Säädä Viesti asiakkaalle -viestin väriä */
#messages.circmessage span { color:#009900; font-weight: bold;}
#messages.circmessage span.circ-hlt { color:initial; }

### Bookings/Käyttövaraukset -piilotukset

Nämä ovat tarpeettomia, mikäli uuteen EnableBooking-järjestelmäasetukseen valitaan Älä salli. Asetus laittaa koko käyttövaraustoiminnon pois päältä ja piilottaa lainauksesta Käyttövaraukset-välilehden, Kerättävät käyttövaraukset -painikkeen Lainaus ja palautus -sivulla sekä piilottaa Niteet-sivulta Käyttövarattavissa-kohdan.

/* Piilota Bookings/Käyttövaraukset -välilehti lainauksessa/tiedot-sivulla */
a#bookings-tab { display: none; }

/* Piilota Kerättävät käyttövaraukset-painike lainaus ja palautus-sivulta */
body#circ_circulation-home .circ-button.bookings-to-collect { display: none; }

/* Piilota Ennakkovarattavissa -kohta Niteet-sivulla */
body#catalog_moredetail div.page-section:not(:first-child) div.listgroup:nth-child(3) li:nth-child(2) { display: none; }