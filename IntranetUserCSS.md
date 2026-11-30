Kaikki CSS-rimpsut käyty läpi 30.11.2026. Tässä dokumentissa on listattuna vain muuttuneet ja tarpeettomat rimpsut.

Listaus kaikista olemassa olevista CSS-rimpsuista löytyy [IntranetUserCSS-kirjastosta](https://koha-suomi.fi/dokumentaatio/intranetusercss/).

### Muutosloki

Pvm|Muutos
--|--
30.11.2026|Kaikki rimpsut käyty läpi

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

### Arvojen piilotus ennakkoilmoitus-valikosta

Valikosta ei enää tarvitse piilottaa arvoa 0, koska se on poistettu valikosta kokonaan.

```
/* Asiakkaan viestiasetukset, ennakkoilmoituksen viive-vaihtoehdoista arvot 8-30 piiloon */
body#pat_memberentrygen.pat [name="2-DAYS"] :is([value='8'], [value='9'], [value='10'],
 [value='11'], [value='12'], [value='13'], [value='14'], [value='15'], [value='16'], [value='17'], [value='18'], [value='19'], [value='20'],
 [value='21'], [value='22'], [value='23'], [value='24'], [value='25'], [value='26'], [value='27'], [value='28'], [value='29'], [value='30']) { display:none; }
```
### Piilota asiakkaan viestiasetuksista noutomuistutuksen viive -vaihtoehdoista arvot 6-30

Rimpsussa ei tarvita enää arvon 0 piilotusta, se on poistunut valikosta kokonaan.

```
/* Asiakkaan viestiasetukset, varauksen noutomuistuksen viive-vaihtoehdoista arvot 0 ja 6-30 piiloon */
body#pat_memberentrygen.pat [name="10-DAYS"] :is([value='6'], [value='7'], [value='8'], [value='9'], [value='10'],
 [value='11'], [value='12'], [value='13'], [value='14'], [value='15'], [value='16'], [value='17'], [value='18'], [value='19'], [value='20'],
 [value='21'], [value='22'], [value='23'], [value='24'], [value='25'], [value='26'], [value='27'], [value='28'], [value='29'], [value='30']) { display:none; }
```

### Piilota asiakkaan viestiasetuksista noutomuistutuksen viive -vaihtoehdoista arvot 6-30

0-arvoa ei tarvitse piilottaa.

```
/* Asiakkaan viestiasetukset, varauksen noutomuistuksen viive-vaihtoehdoista arvot 0 ja 6-30 piiloon */
body#pat_memberentrygen.pat [name="10-DAYS"] :is([value='6'], [value='7'], [value='8'], [value='9'], [value='10'],
 [value='11'], [value='12'], [value='13'], [value='14'], [value='15'], [value='16'], [value='17'], [value='18'], [value='19'], [value='20'],
 [value='21'], [value='22'], [value='23'], [value='24'], [value='25'], [value='26'], [value='27'], [value='28'], [value='29'], [value='30']) { display:none; }
```
### Piilota asiakashaun tuloksista "Kaikki"-vaihtoehto

Täällä pyritään estämään se, että virkailija ei vahingossa hae asiakashaun tuloksissa tietokannan kaikkia asiakastietoja listalle, jolloin kaikille listalla oleville tehdään muutoslokiin merkintä asiakastietojen katselusta.

```
/* Piilota asiakashaun tuloksista "Kaikki"-vaihtoehto*/
[id="dt-length-0"] option[value="-1"] { display: none; }
```

### Piilota Overdues/Myöhässä olevat -osio Lainaus ja palautus -sivulta

Tällä saa pilotettua koko Myöhässä olevat- osion Lainaus ja palautus -sivulta, jos halutaan kaikki piiloon.

```
/* Piilota Overdues/Myöhässä olevat -otsikko Lainaus ja palautus -sivulta */
body#circ_circulation-home.circ div.overdues { display: none; }
```

### Piilota Varausjono-linkki Lainaus ja palautus -sivulta ja vasemman reunan valikosta

```
/* Piilota Varausjono-linkki Lainaus ja palautus -sivulla */
a.circ-button.holds-queue { display: none;}

/* Piilota Varausjono-linkki Lainaus ja palautus -sivupalkista, jos valikko on käytössä */
div.circ-nav-menu a[href*="/cgi-bin/koha/circ/view_holdsqueue.pl"] {display: none;}
```

### Piilota asiakkaan tiedot varaus-popupeista

Varausten automaattinen kiinnijääminen on päällä. 

```
/* Piilota varausruudusta asiakkaan yhteystiedot, kun käytössä automaattinen varauksen kiinni jääminen */ 
body#circ_returns.circ li.patron-phone { display: none; } /* Varaus palautuskirjastossa, puhelinnumero piiloon */
body#circ_returns.circ a#boremail { display: none; } /* Varaus palautuskirjastossa, sähköpostiosoite piiloon */
body#circ_returns.circ li.patron-email { display: none; }  /* Kuljetettava muualle, sähköpostiosoite piiloon */
body#circ_returns.circ li.patronaddress1 { display: none; } /* Osoite piiloon */
body#circ_returns.circ li.patroncity { display: none; } /* Osoite piiloon */
```

Varausten automaattinen kiinnijääminen ei ole päällä

```
/* Piilota varauksen popparista asiakkaan yhteystiedot, kun varausten automaattinen kiinni jääminen ei ole päällä. */
body#circ_returns.circ.modal-open li.patron-phone { display: none; } /* Varaus palautuskirjastossa, puhelinnumero piiloon */
body#circ_returns.circ.modal-open li.patron-email { display: none; } /* Varaus palautuskirjastossa, sähköpostiosoite piiloon */
body#circ_returns.circ.modal-open ul li:nth-child(5) { display: none; }  /* Varaus palautuskirjastossa, sms-numero piiloon */
body#circ_returns.circ.modal-open li.patronaddress1 { display: none; } /* Osoite piiloon */
body#circ_returns.circ.modal-open li.patroncity { display: none; } /* Osoite piiloon */
```

### Piilota Luo credit-maksu -välilehti asiakkaan maksuista 

Rimpsua yksinkertaistettu.

```
/* Piilota Luo credit-maksu -välilehti asiakkaan maksuista */
li.nav-item.manualcredit { display: none; }
```

### Piilota varauksen teko -sivulta asiakkaiden selaaminen sukunimen mukaan

Pieni muutos rimpsuun.

```
/* Piilota varauksen teko -sivulta asiakkaiden selaaminen sukunimen mukaan */
body#circ_request.reserve div.browse { display: none; }
```
### Varauksen keskeytyksen korostus punaiseksi

Kun varaus on keskeytetty, muuttuu tällä säädöllä teksti keskeytetty-teksti punaiseksi ja keskeytys on helpompi havaita.

catalog-sana muuttunut reserve-sanaksi.

```
/* Varausten keskeytyksen korostus punaikseksi tietueen varaukset-sivulla */ 
#circ_request.reserve button[data-suspended="true"] + label { color:red; font-weight:bold !important;}
```

### Lisää varauksenteko-sivulle huomautus valita noutokirjasto niteen kohdalta, jos tehdään nidevaraus

Catalog-sana muuttunut reserve-sanaksi ja muutettu tekstin paikkaa.

```
/* Lisää varauksenteko-sivulle huomautus valita noutokirjasto niteen kohdalta, jos tehdään nidevaraus. */
body#circ_request.reserve fieldset.enable_request_specific:before {
content: " Valitse noutokirjasto niteen kohdalta, jos teet nidevarauksen.";
color:red;
}
```

### OpenDocument-vaihtoehdon piilotus Lataa-valikosta raporttien tuloksissa

Valikon kohteille oli lisätty tunnisteet, joten muutettu rimpsu käyttämään tunnistetta sen sijaan, että piilotetaan kolmas rivi.

```
/* OpenDocument-vaihtoehdon piilotus Lataa-valikosta raporttien tuloksissa */
body#rep_guided_reports_start.rep a#ods.dropdown-item {display: none;}
```

### Levennä otsikkokenttiä

body#circ_request.catalog muuttunut muotoon body#circ_request.reserve

```
/* Levennä otsikkokenttiä */
fieldset.rows label { width: 15rem; } /* Leventää otsikolle varattua aluetta */
div.row div.hint { margin-left: 16rem; } /* Siirtää kenttien lisätieto-vinkit samaan kohtaan kuin mihin ylempänä kentät on siirretty. Huomaa, että isompi luku on tarpeen */
body#catalog_advsearch.catalog div.row div.hint { margin-left: initial; } /* Palauttaa Tarkassa haussa Katso myös -vinkin vasempaan reunaan */
body#admin_admin-home.admin div.hint { margin-left: initial; } /* Palauttaa Ylläpito-sivulla Määrittele nämä asetukset -vihjeen alkuperäiseen paikkaan */
body#circ_request.reserve div.hint { margin-left: initial; } /* Palauttaa varauksen teossa Syötä kirjastokortin numero -vihjeen alkuperäiseen paikkaan */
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

### 0-vaihtoehdon piilottaminen viestiasetukset-taulusta ennakkoilmoituksen kohdalta

/* Piilota ennakkoilmoituksen valinnasta 0 päivän keston. Käy lisäksi valitsemassa asiakastyyppien ylläpidossa asiakastyyppien viestiasetuksiin jotain muuta kuin 0 oletukseksi. Valinta tehtävä kaikille asiakastyypeille erikseen. */
/*body#pat_memberentrygen.pat fieldset#memberentry_messaging_prefs.rows option[value='0'] { display:none; }

### Piilota Huomautus toimenpiteistä

Piilota perustiedot-näytöltä huomautus toimenpiteestä eli MARC-kentän 583-tieto.

Ei enää tarpeen versiossa 26.05, koska tieto on siirtynyt näkymään Huomautukset-välilehdelle.

/* Piilota Toimenpide-huomautus 583-kenttä perustiedot-näytöltä */
span.results_summary.actionnote { display: none; }

### Piilota Esikatsele SQL -vaihtoehto valikosta Tallennetuissa raporteissa

Ei enää tarpeen, koska modaalissa näkyy vain ne nappulat, joihin käyttäjällä on oikeus.

Piilotetaan tallennetuista raporteista raportin kohdalla olevasta valikosta Esikatsele SQL -vaihtoehto, koska modaalissa olevat napit eivät kaikki noudata käyttäjäoikeuksia. Liittyy [tikettiin #1346](https://github.com/KohaSuomi/Koha/issues/1346).

/* Piilota Esikatsele SQL -vaihtoehto valikosta Tallennetuissa raporteissa */
body#rep_guided_reports_start.rep a.preview_sql { display: none; }
