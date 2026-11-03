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
