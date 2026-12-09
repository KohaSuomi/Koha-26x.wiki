Tiedot poimittu yhteisön Release noteseista

https://koha-community.org/koha-26-05-00-released/<br />
https://koha-community.org/koha-25-11-00-is-here/
https://koha-community.org/koha-26-05-03-released/

## Tietoa Kohasta -sivu

### Tietoa Kohasta -sivun Perl-moduuli-taulukko DataTable-muotoon

Tietoa Kohasta -sivun Perl-moduulien taulukko on muutettu DataTable-muotoon, joka mahdollistaa tietojen järjestelyn, suodattamisen ja etsimisen.

<img width="906" height="393" alt="kuva" src="https://github.com/user-attachments/assets/74735740-ed5c-40c7-a269-bfff0744ff60" />

[41135](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41135) Convert about page Perl module table to DataTable

### Tietoa Kohasta -sivun Koha-tiimi-sivulle linkkejä

Koha-tiimi-sivulle on lisätty Lahjoittavat yritykset ja yhteisöt -osioon linkkejä sponsoreiden nettisivuille ja toimintamaa.

<img width="920" height="419" alt="kuva" src="https://github.com/user-attachments/assets/566195d8-552a-43bc-a49f-c6a9a2dec67b" />

[41319](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41319) Link content of ‘Contributing companies and institutions’ to bug sponsors


## Hankinta

### Lisäkentät Toimittajille

Toimittajille voi lisätä lisäkenttiä:

<img width="287" height="181" alt="Lisäkentät" src="https://github.com/user-attachments/assets/167e3cb3-631f-4902-9871-42b4379b07ff" />

<img width="709" height="265" alt="Lisäkentän tiedot" src="https://github.com/user-attachments/assets/b6e25f96-c5bd-42c4-8108-2a0b374c9a65" />

<img width="725" height="541" alt="Lisäkenttä toimittajan tiedoissa" src="https://github.com/user-attachments/assets/3f6eed86-ec98-4122-95b0-c1f36a92795e" />

Ylläpito -> Lisäkentät -> Toimittajat

[38262](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38262) Add additional fields to vendors

### EDIFACT-viestien näkymän modernisointi

Meillä käytetään EDIFACT-viestien osiota näyttämään EDItX-sanomat.

EDIFACT-viestien näkymää on parannettu mm. seuraavilla tavoilla:
* Puunäkymä - aukaistava, hierarkkinen EDIFACT-tiedonvaihtorakenteen näyttö segmenttien tägeillä
* Raakanäkymä — Pelkkä teksti -varanäkymä viestin sisällön suoraan tarkasteluun
* Haku — Reaaliaikainen haku säännöllisten lausekkeiden tuella, tulosten määrällä ja edellinen/seuraava-navigoinnilla
* Fokus - Korostaa nykyiseen kontekstiin (tilauskori tai lasku) liittyvät segmentit, kun sanoman tiedotavataan näiltä sivuilta
* JSON-lataus — Uusi ?format=json-päätepiste edimsg.pl-sivulla ja latauspainike ohjelmallista käyttöä ja virheenkorjausta varten; tuettuna uudella to_json()-metodilla Koha::Edifact-sivulla

[40383](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40383) Modernise the EDIFACT Message display modal


### Duplikaattivaroitus, kun luodaan tietueita hankinnan kautta

Hankintaan on lisätty duplikaattivaroitus, kun luodaan tietueita uudesta tyhjästä tietueesta. Jos löydetään tallennettaessa mahdollinen duplikaatti, annetaan normaali duplikaattivaroitus, jossa on vaihtoehtoinen käyttää nykyistä tietuetta, luoda uusi tai perua ja palata tilauskoriin.

[7132](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=7132) Check for duplicates when creating a new record in acquisitions


### Toimittajan yhteyshenkilöt-osio leveämmäksi

Toimittajan tiedoissa yhteyshenkilöt-osio on muutettu leveämmäksi, koska aiemmin taulukko ei mahtunut sille määritettyyn alueeseen sivulla.

<img width="1600" height="393" alt="kuva" src="https://github.com/user-attachments/assets/52a862bd-ba9b-4c25-bf89-55f1a3d53042" />


[40942](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40942) Vendor’s contacts not displayed nicely on the vendor detail view


## Arkkitehtuuri, sisäiset ja putkityöt

### API-avaimien muutosten lokitus

API-avaimien muutoksille on lisätty lokitusmahdollisuus. Sen saa päälle laittamalla päälle ApiKeyLog-järjestelmäasetuksen.

[20638](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=20638) Add audit logging for API key actions

### DataTablesin päivitys versiosta 2.3.4 versioon 2.3.7

DataTablesin JavaScript-kirjasto on päivitetty versiosta 2.3.4 versioon 2.3.7. Tämä sisältää erityisesti version 4.0.6 FixedHeader-liitännäisestä, joka korjaa sivun vieritysongelman kiinnitettyjen otsikoiden osalta.

[42003](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=42003) Upgrade DataTables from 2.3.4 to 2.3.7 (and FixedHeader to 4.0.6)

### FTP- ja SFTP-palvelinten ylläpitoliittymä

Ylläpito-osioon on lisätty FTP- ja SFTP-palvelinten ylläpitoliittymä.

[35761](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35761) Add an administration editor for FTP and SFTP servers

Koha now includes a unified administration interface for managing FTP and SFTP server connections, eliminating the need to duplicate connection details across different parts of the system.This new centralised configuration system allows you to define FTP and SFTP server credentials once and then reference them from multiple features (such as EDI). If a password changes or a vendor upgrades from FTP to SFTP, only a single configuration record needs updating.Key features:

* Unified server management: Configure FTP and SFTP servers under Administration → File transports
* Secure credential storage: Passwords and SSH keys are encrypted in the database
* Connection testing: Test connections directly from the Koha interface to verify credentials and connectivity
* Granular permissions: New manage_file_transports permission controls access to the configuration interface
* Reusable configurations: Server configurations can be referenced by multiple features, reducing duplication

Configuration options:

* Transport type (FTP or SFTP)
* Server hostname and port
* Username and password
* Upload and download directories
* Connection settings (passive mode, debug mode)
* SSH private key (for SFTP)

For administrators:

Access the new file transport management under Administration → File transports. The interface includes a connection testing feature that validates your credentials and checks read/write permissions on the configured directories.

Future extensibility:

This architecture provides a foundation for adding file transport capabilities to other Koha features such as runreport.pl, export_records.pl, and export_borrowers.pl, allowing them to upload outputs directly to remote servers.


### [38201](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38201) VueJS architecture rethink

The idea behind this bug was to introduce a framework for building Vue applications and components that would allow a developer to make use of pre-existing components and logic, rather than having to write everything from scratch. Currently in Koha, we have a lot of bespoke logic for each different form/display page as well as a lot of repeated code. This can make regressions more likely and reduce code consistency. To address this, we have introduced standardised components for rendering form elements (e.g. inputs, selects) and displaying data, as well as a standardised ‘list’ component. This means that each new Vue module can be built very quickly without the need to write out all the HTML structure and logic for creating a form/display page – the developer can simply access the pre-written logic in the framework to do the heavy lifting for them.The FormElement and ShowElement components are at the core of this work, as they render the different input and display options in a standardised manner. These are made use of by ResourceFormSave, ResourceShow and ResourceList which act as generic components that can be used by the developer to handle any Koha data type. To prove this, all the existing Vue modules (ERM, Preservation, Record Resources and Vendors) have been migrated to use it. A new suite of cypress tests has been written to verify the functionality as well as catch regressions and part of this is introducing component testing into Koha for any future Vue work that may need it.Moving forwards, the aim would be that new modules are built using this framework. It is important to note that the framework is not restrictive – it is possible to inject bespoke components directly into FormElement and ShowElement where there are particularly niche requirements. However, the goal is that if the developer feels that there could be a need for that requirement in future for someone else, then the goal should be to expand the framework to support it so that all can benefit. We have documented this through the use of JSDoc in base-resource.js, as well as with an example SkeletonResource.vue to show how it should be used. There are also the live examples in the modules mentioned above.

## Autentikointi

### Superlibrarian-oikeuksilla oleville tunnuksille oikeus ottaa muiden käyttäjien kaksivaiheinen tunnistautuminen pois käytöstä

Superlibrarian-käyttäjäoikeuksilla pystyy resetoimaan / ottamaan pois päältä muiden käyttäjien kaksivaiheisen tunnistautumisen. Tämä voi olla tarpeen esimerkiksi silloin, jos käyttäjä menettää autentikointiin käytettävän laitteen hallinnan.

Tämä onnistuu menemällä käyttäjän tietoihin -> Muita toimintoja -> Hallinnoi kaksivaiheista tunnistautumista

[30724](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=30724) Add ability for administrator to reset a users 2FA

## Kuvailu

### Poistettujen tietueiden palautustyökalu

Yhteisön Kohaan on lisätty tietueiden ja niteiden palautustyökalu, joka tulee korvaamaan meidän oman vastaavaan työkalun.

<img width="1920" height="600" alt="kuva" src="https://github.com/user-attachments/assets/249c49af-a8d4-4172-a7f6-c21a3a9e5cca" />

Palautettaessa tietuetta, näyttää työkalu myös siihen liittyvät niteet, jotka voi halutessaan palauttaa samalla.

<img width="803" height="504" alt="kuva" src="https://github.com/user-attachments/assets/10c81402-299b-4ae7-9024-3ae5c0757048" />

Palautetut tietueet indeksoidaan automaattisesti. Palautustoimenpiteet kirjataan muutoslokille (action_logs)

Työkalu ei huomauta osakohteista tai kytke niitä mitenkään emokohteeseen.

Työkalu löytyy Kuvailu -> Erämuokkaukset -> Palauta poistettuja tietueita

Työkalun käyttämiseen tarvitaan uusi käyttäjäoikeus records_restore, joka on edit_catalogue-oikeuden alioikeus.

[17387](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=17387) Add an undelete feature for items/biblios

### Mahdollisuus määrittää useampi kuvailupohja Fast add eli pikakuvailu-pohjaksi

Tämä muutos mahdollistaa useamman kuvailupohjan määrittämisen Fast add eli pikakuvailupohjaksi. Määritys tehdään kuvailupohjan tiedoissa:

<img width="563" height="227" alt="kuva" src="https://github.com/user-attachments/assets/e6d48b27-bfcf-4ee6-bd8c-9ac25a3ec504" />

Kuvailussa Asetukset-valikossa on oma osionsa pikakuvailupohjille:
<img width="916" height="589" alt="kuva" src="https://github.com/user-attachments/assets/a18a1466-6747-4c63-8d89-544c6113a6eb" />

Pikakuvailupohjalla tehtyjen tietueiden MARC-kuvailupohja-kohdassa näkyy tieto, että kyseessä on pikakuvailupohja:

<img width="760" height="524" alt="kuva" src="https://github.com/user-attachments/assets/bec199af-60df-4328-bae3-cf9478a1aef3" />

[32773](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=32773) Have the ability to have more than 1 Fast Add framework


### Auktorisoidut arvot englanninkielisille RDA-termeille

Auktorisoituihin arvoihin on lisätty uudet auktorisoidun arvon luokat RDA-termeille. Ne ovat kuitenkin englanninkielisiä, joten eivät sovellu suoraan meidän käyttöön.

Kuusi uutta arvoluokkaa ovat:

* RDACARRIER
* RDACARRIER_CODE
* RDACONTENT
* RDACONTENT_CODE
* RDAMEDIA
* RDAMEDIA_CODE

[39418](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39418) Add authorized value lists for MARC21 RDA Carrier, Content, and Media Vocabularies


### MARC-muokkauksen pohjien muokkaussivun osoitteeseen on lisätty kuvailupohjan tunniste

MARC-muokkauksen pohjan lisäämiseen ja muokkaamiseen on lisätty osoiteriville mukaan myös kuvailupohjan tunniste. Tämä mahdollistaa sen, että käyttäjä voi linkata suoraan kyseiseen pohjaan. Aiemmin tunnistetta ei ollut, eikä yksittäiseen pohjaan voinut linkata suoraan.

<img width="945" height="407" alt="kuva" src="https://github.com/user-attachments/assets/4911fc9e-2445-4a49-b4ee-463e7bc321e9" />

Jostain syystä tämä muutos on jo meillä 25.05-versiossa tuotannossa, vaikka sitä ei ole meille tuotu.

[40031](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40031) Creation of a new MARC modification template should redirect to have the template ID in the URL


### Nidevaratun niteen poistaminen ei varoita varauksesta poistettaessa

Tämä on meillä jo, koska se on meidän tekemä.

[40154](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40154) Deleting an item does not warn about an item level hold


### Säilytä olemassa oleva 001-kentän arvo, kun AutoControlNumber-järjestelmäasetus on päällä

Kun AutoControlNumber-järjestelmäasetus oli päällä ja kuvailtiin käyttäen edistynyttä editoria, korvautui jo olemassa oleva 001-kentän arvo tietueen biblionumberilla. Tämä on nyt korjattu ja 001-kenttään lisätään arvo vain, jos kenttä on tyhjä.

[40584](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40584) When AutoControlNumber is activated, do not show 001 in Advanced Editor

### Pikanäppäin edistyneen editorin kiinteämittaisten kenttien liitännäisille

Edistyneeseen editoriin on lisätty pikanäppäin Control-Shift-H, jolla saa auki kiinteämittaisten kenttien (nimiö, 006, 007 ja 008) editoriliitännäisen kentässä olessa.

[40633](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40633) Add keyboard shortcut to advanced cataloging editor for fixed length field plugins


### Z39.50-hakukohteiden rajaus tietyille kirjastoille mahdolliseksi

Z39.50-hakukohteet on mahdollista rajata käytettäväksi vain tietyistä kirjastoista. Tämä voi olla tarpeen, jos saman Koha-asennuksen eri kirjastoilla on sopimuksia eri hakukohteisiin.

Z39.50-palvelinten ylläpitoon on lisätty kirjastorajaus:

<img width="909" height="991" alt="kuva" src="https://github.com/user-attachments/assets/2c44d04d-f96d-4a32-b7d8-b6eaeb76bb43" />

[40841](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40841) Limit z39.50 targets to specific libraries

### Uusi kuvailupohjan liitännäinen, joka tarkistaa ISSN-numeron oikeellisuuden

Kuvailupohjiin on mahdollista liittää uusi validate_issn.pl-liitännäinen, joka tarkistaa ISSN-numeron oikeellisuuden. Jos kuvailija lisää vääränlaisen ISSN-numeron, selaimeen avautuu ponnahdusikkuna, joka varoittaa ISSN-numeron olevan vääränlainen. Käyttäjä voi ohittaa varoituksen, jonka jälkeen kenttä on korostettu keltaisella, mutta tietueen voi silti tallentaa.

Liitännäinen ei tule automaattisesti käyttöön, vaan se pitää käydä määrittämässä kuvailupohjiin käyttöön 022$a-kenttään.

[41060](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41060) Add a value_builder to check if ISSN is valid

### Uusi kuvailupohjan liitännäinen, joka tarkistaa ISBN-numeron oikeellisuuden

Kuvailupohjiin on mahdollista liittää uusi validate_isbn.pl-liitännäinen, joka tarkistaa ISBN-numeron oikeellisuuden. Jos kuvailija lisää vääränlaisen ISBN-numeron, selaimeen avautuu ponnahdusikkuna, joka varoittaa ISBN-numeron olevan vääränlainen. Käyttäjä voi ohittaa varoituksen, jonka jälkeen kenttä on korostettu keltaisella, mutta tietueen voi silti tallentaa.

Liitännäinen ei tule automaattisesti käyttöön, vaan se pitää käydä määrittämässä kuvailupohjiin käyttöön 020$a-kenttään.

[29980](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=29980) Validate ISBN when cataloguing bibliographic records

### Korosta viimeisin muokattu tai lisätty nide niteiden muokkaussivulla

Tämä korjauksen myötä niteiden muokkaussivun taulukossa korostuu viimeisin muokattu tai lisätty nide, joka helpottaa tunnistamaan niteen, joka juuri lisättiin tai jota muokattiin.

Tämä mahdollisesti tuodaan meille jo ennen versionvaihtoa: [#2252](https://github.com/KohaSuomi/Koha/issues/2252)

[41170](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41170) Highlight previously edited item on add items page

### Mahdollisuus määrittää tuplatietuevaroitukseen lisää näytettäviä tietoja teoksesta

Tietuenäyttöjen mukautukset -työkaluun on lisätty uusi "kohde" _StaffDuplicateCheckPage_, jolla voi määrittää, mitä kuvailutietoja näytetään entisten tietojen lisäksi:

<img width="434" height="300" alt="kuva" src="https://github.com/user-attachments/assets/a73a4d53-ca08-49da-9ee4-8a3bb0140dd1" />

Työkaluun tehdään määritykset aikaisempien mukautusten tyyliin Template Toolkitilla ja sinne voi määrittää biblio-muuttujan (Koha::Biblio) mukaisia tietoja kuten ```[% biblio.author %] ([% biblio.copyrightdate %])```. Myös MARC-tietueen tiedot ovat käytettävissä.

Laajempi esimerkki:

```
<b>Full title:</b> <i>[% biblio.title %][% biblio.subtitle %]</i><br>
<b>Author:</b> [% biblio.author %]<br>
<b>Copyright:</b> [% biblio.copyrightdate %]<br>
<b>Bib created:</b> [% biblio.datecreated %]<br>
<b>Framework:</b> [% biblio.frameworkcode %]<br>
<b>Itemtype:</b> [% biblio.itemtype %]<br>
[%- IF biblio.record.subfield('856','u') %]
<b>URL:</b> [% biblio.record.subfield('856','u') %]
[% END %]
```
<img width="429" height="406" alt="kuva" src="https://github.com/user-attachments/assets/359dd4b9-d979-412a-a4c3-b8269999c071" />


[41902](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41902) Allow configuration of bibliographic information to be shown on new record duplicate check

### biblio-tauluun lisätty opac_suppressed-sarake

biblio-tauluun on lisätty uusi sarake _opac_suppressed_, johon mäpätään Kohan MARC-määrityksissä kenttä 942$n.

[38330](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38330) Make bib-level suppression a biblio table field instead of part of a MARC tag

### 008-kentässä on muutettu MU-aineistotyypin valintoja alasvetovalikoiksi

008-kentässä MU-aineistotyypin "muodostajassa" on muutettu merkkipaikkojen 24-29 sekä 30-31 muokkaus kirjoitettavasta kentästä alasvetovalikoiksi, joissa on tarjolla merkkipaikalla käytettävät arvot.

Lisäksi merkkipaikkojen 18-19 kohdalle on lisätty linkki MARC-koodien listaukseen Library of Congressin sivuille.

<img width="800" height="800" alt="008-kentän muodostaja" src="https://github.com/user-attachments/assets/0a7280c8-3ac5-4546-83a4-b6967c88fa6d" />

[39507](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39507) Make the MARC21 008 plugin more precise for MU

### Osakohteen 773-kentän muodostumiseen lisäyksiä

Kun tietueelle luodaan osakohde, kopiodaan osa emon tiedoista osakohteen 773-kenttään. Tiedot ovat olleet perustasoa ja niitä on nyt lisätty.

Tätä pitää testata nexteillä erilaisilla tietueilla.

[39545](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39545) Construct more complete 773 content when creating a child record

### Z39.50-haun Lisäkentät-sarakkeen tietoihin mahdollista määrittää enemmän tietoja näkyviin

AdditionalFieldsInZ3950ResultSearch ja AdditionalFieldsInZ3950ResultAuthSearch -järjestelmäasetuksiin voi määrittää lisää tietoja näkymään Z39.50-haun tulosten Lisäkentät-sarakkeeseen:

* koko nimiö
* kokonainen kiinteämittainen kenttä näkyviin, esimerkiksi 008
* tietyt merkkipaikat nimiöstä tai kiinteämittaisesta kentästä, esim. 000p1, 008p2
* merkkipaikkaväli nimiöstä tai kiinteämittaisesta kentästä, esim. 000p6-7, 008p35-37

[40017](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40017) Z39.50 search: Allow leader and specific control field positions in Additional fields

### Kehittyneen kuvailueditorin Z39.50-haun tarkkaan hakuun mahdollisuus hakea sanahaulla

Kehittyneessä kuvailueditorissa (Rancor) voi tehdä "kehittyneen" haun Z39.50:lla. Avautuvassa ikkunassa ei aiemmin ollut mahdollista tehdä sanahakua, mutta nyt se mahdollisuus on sinne lisätty:

<img width="1834" height="918" alt="kehittynyt haku" src="https://github.com/user-attachments/assets/5e8587d9-db90-4a49-8e5f-c5ef1990721d" />

[40839](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40839) Advanced cataloging editor z39.50 search should include Keyword in Advanced Search options

### Z39.50-hakujen otsikoita selkeytetty kehittyneessä editorissa

Z39.50-hakujen otsikoita kehittyneessä editorissa on selkeytetty niin, että niistä huomaa selkeämmin olevan juuri Z39.50-hakuja.

[41015](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41015) Z39.50 searching in Advanced Cataloging Editor is not clearly labeled

## Lainaus ja palautus

### Siirto-toiminnossa selkeytetty virheiden esittämistapaa

Aiemmin Siirto-toiminnossa virheilmoitukset näytettiin luettelolistana, mikä teki siitä erikoisen näköisen, kun virheitä oli vain yksi. Nyt jokainen virheilmoitus näytetään omana virheilmoituslaatikkona.

[16131](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=16131) Error messages for library transfers show with bullet points

### Huomautus asiakkaan lainakieltorajan ylittävistä maksuista uusittaessa

Aiemmin oli mahdollista uusia asiakkaan lainat, vaikka hänellä oli maksuja yli lainakieltorajan. Tämä lisää uuden järjestelmäasetuksen AllowFineOverrideRenewing, jolla voi valita, voiko henkilökunta ohittaa lainakiellon aiheuttaman uusintaeston. Jos ohittaminen sallitaan, annetaa huomautus, jossa käyttäjän pitää vahvistaa, että maksujen aiheuttama lainakielto ohitetaan.

Järjestelmäasetuksiin ja API endpointseihin tehdyt muutokset:

* Uudelleennimetyt järjestelmäasetukset ja muutokset APIin:
  * OPACFineNoRenewals -> FineNoRenewal.
  * OPACFineNoRenewalsIncludeCredits -> FineNoRenewalsIncludeCredits.
  * OPACFineNoRenewalsBlockAutoRenew -> FineNoRenewalsBlockAutoRenew.
  * Lisätty tuki REST APIn uusinta-endpointeille AllowFineOverrideRenewing toiminnolle

Sponsored by Koha-Suomi Oy and OpenFifth

[23415](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=23415) Notify patron fines when renewing

### StoreLastBorrower-järjestelmäasetukseen mahdollisuus määrittää, kuinka monen edellisen lainaajan tiedot säilytetään

StoreLastBorrower-järjestelmäasetukseen on lisätty mahdollisuus määrittää, kuinka monen edellisen lainaajan tiedot säilytetään items_last_borrower-taulussa nidettä kohti.

[26993](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=26993) Allow StoreLastBorrower to retain a locally-defined number of previous borrowers


### Mahdollisuus rajoittaa nidetyypin mukaan, kuinka monta nidettä voi kellua kirjastossa

Tämä lisää ominaisuuden, jolla voi määrittää, kuinka monta nidettä voi maksimissaan kellua kirjastossa. Määritys on nidetyyppikohtainen. Toiminto laitetaan päälle UseLibraryFloatLimits-järjestelmäasetuksella ja kelluvien niteiden määrät määritetään ylläpidossa. Jos kelluvien niteiden määrä nidetyypille kirjastossa on täynnä, laitetaan palautuvat niteet kuljetettavaksi kirjastoon, jossa on pienin määrä kyseisen nidetyypin niteitä suhteessa sallittuun määrään.

<img width="1360" height="402" alt="Kelluvien niteiden määritys Ylläpidossa" src="https://github.com/user-attachments/assets/872678b2-e77b-44d2-9b4e-a61377313e38" />

[28530](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=28530) Allow configuration of floating limits by item type

### Uusi käyttäjäoikeus, joka sallii asiakkaan lainahistorian katselun

Kohaan on lisätty uusi view_checkout_history-käyttäjäoikeus, jolla pystyy sallimaan asiakkaan lainahistorian katselun. Tällä hetkellä pääsy määritetään globaalilla järjestelmäasetuksella, joka joko sallii tai estää pääsyn asiakkaiden laina- ja varaushistoriaan. Tämä antaa lisää mahdollisuuksia sallia esimerkiksi kotipalvelua tekeville pääsyn kotipalveluasiakkaan lainahistoriaan, jos näin on sovittu asiakkaan kanssa.

[32682](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=32682) Add permission for viewing patron reading history

### Uusi käyttäjäoikeus, joka sallii asiakkaan varaushistorian katselun

Kohaan on lisätty uusi view_holds_history-käyttäjäoikeus, jolla pystyy sallimaan asiakkaan lainahistorian katselun. Tällä hetkellä pääsy määritetään globaalilla järjestelmäasetuksella, joka joko sallii tai estää pääsyn asiakkaiden laina- ja varaushistoriaan. Tämä antaa lisää mahdollisuuksia sallia esimerkiksi kotipalvelua tekeville pääsyn kotipalveluasiakkaan varaushistoriaan, jos näin on sovittu asiakkaan kanssa.

[40364](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40364) Add permission for viewing patron holds history


### Uusi järjestelmäasetus LostChargesControl

Uudella järjestelmäasetuksella LostChargesControl määritetään, minkä kirjastoyksikkön kadonnen niteen maksusääntöjä käytetään, kun nide merkitään kadonneeksi.

Ilmeisesti tätä hyödynnetään tällä hetkellä vain longoverdue-ajastetussa ajossa (jota ei meillä käytetä).

Vaihtoehdot ovat:
* niteen kirjasto (seuraten HomeOrHolding-järjestelmäasetusta)
* asiakkaan kotikirjasto
* kirjautumiskirjsato (jota longoverdue-ajastettu ajo ei osaa käyttää)

[39802](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39802) Add CircControl equivalent system preference for lost item fees and actions


### Kuljetukset ja siirrot -toiminnon taulukko määriteltäväksi

Kuljetukset ja siirrot -toiminnon nidetaulukko on muutettu määriteltäväksi. Käyttäjät voivat nyt myös valita, mitä sarakkeita on näkyvissä, järjestellä sarakkeita, viedä tiedot ja kopioida jaettavan linkin.

<img width="1600" height="403" alt="kuva" src="https://github.com/user-attachments/assets/f13bf648-a868-47d6-bb92-dd8ededa206c" />

Toiminto löytyy Lainaus ja palautus -> Kuljetukset ja siirrot -> Siirrä

[41134](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41134) Add table settings to transfers

### Varauspoppariin näkyville myös niteen palautuskirjasto ja kotikirjasto

Varauspoppariin on lisätty näkyville myös niteen palautuskirjasto ja kotikirjasto (mikäli se on eri kuin varauksen kuljetuksen kohdekirjasto)

<img width="800" height="506" alt="kuva" src="https://github.com/user-attachments/assets/05fb6e48-ee0c-4aae-8969-7d9c10fa3676" />

[41338](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41338) Hold found dialog does not show item home and check-in libraries


### Niteen viivakoodi näkyviin asiakkaan noudettavissa olevien varausten huomautukseen

Asiakkaan tiedot ja lainaus -sivuille on lisätty noudettavissa olevien varausten huomautuksiin näkyville myös niteen viivakoodi:

<img width="770" height="90" alt="kuva" src="https://github.com/user-attachments/assets/10bfbd4f-e05b-4f7c-97d7-4c1c86fb189a" />

[41539](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41539) Include item barcode in waiting hold message on patron record

### Lainauksen rajoitusten ohitusten lokitus

BorrowersLog-järjestelmäasetukseen on lisätty rajoitusten ohitusten lokitus. Esimerkiksi lainaustapahtuman yhteyteen lisätään lokilla Tiedot-sarakkeeseen lisätieto, mikäli laina on tehty ohittamalla jokin rajoitus:

<img width="1511" height="200" alt="kuva" src="https://github.com/user-attachments/assets/daccaa33-a0c0-4fbb-bf6d-915aa5111de2" />

Pelkkä ohitus-napin painaminen ei tee lokimerkintää, vaan sen jälkeen pitää vielä tehdä jokin toiminto, kuten lainaus tai uusinta.

[9762](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=9762) Log circulation overrides

### CheckPrevCheckout-järjestelmäasetukseen lisätty tuki nidetyypin mukaiselle määritykselle

CheckPrevCheckout-järjestelmäasetukseen on lisätty asiakastyypin lisäksi mahdollisuus tehdä määrityksiä nidetyypin mukaisesti. 

<img width="767" height="250" alt="kuva" src="https://github.com/user-attachments/assets/f0acfc2e-3720-4ad7-9f43-f598bfba6df3" />

* Ellei asiakastyypissä tai nidetyypissä toisin mainita, älä tarkista
* Ellei asiakastyypiss tai nidetyypissä toisin mainita, tarkista

Kun jompi kumpi yllä olevista asetuksista on valittuna, tulee nidetyyppien ylläpitoon näkyville vaihtoehto Tarkista edelliset lainat:

<img width="425" height="61" alt="kuva" src="https://github.com/user-attachments/assets/1a389bfd-2ea0-497b-a695-39d66edd19b0" />

Tämä mahdollistaa esimerkiksi sen, että tiettyjen nidetyyppien lainoista ei huomauteta, kun varataan tai lainataan jo asiakkaalla olleita teoksia.

[20644](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=20644) Per itemtype setting for CheckPrevCheckout

### Kun kadonnut nide palautetaan, näytetään Palautusviestissä, mikä kadonnut-tila niteellä oli

Kun kadonneeksi merkitty  nide palautetaan, näytetään Palautusviestissä, mikä kadonnut-tila niteellä oli. Kimpoilla voi olla monia erinimisiä kadonnut-tiloja/arvoja.

<img width="354" height="137" alt="kuva" src="https://github.com/user-attachments/assets/d4ccf4aa-e80f-4197-8598-4b81708bd069" />

[35669](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35669) Update check in message for a specific authorised value in the LOST authorised values

### Käyttövarauksille pääkytkin

Käyttövaraukset-toiminto voidaan nyt laittaa pois päältä tai päälle uudella EnableBooking-järjestelmäasetuksella. Aiemmin käyttövaraus-vaihtoehdot näkyivät aina.

Jos tähän laittaa "Älä salli", voi [IntranetUserCSS:stä poistaa toimintoon liittyvät piilotukset](https://github.com/KohaSuomi/Koha-26x/wiki/IntranetUserCSS#bookingsk%C3%A4ytt%C3%B6varaukset--piilotukset).

[37661](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37661) Disable/Enable Bookings

### Varaus-poppariin palautuksessa näkyville asiakkaan sms-numero

Varaus-poppariin palautuksessa on lisätty näkyville asiakkaan tietoihin myös sms-numero, jos sellainen on.

Tarkistettava CSS:t, että tieto saadaan turhana piiloon muiden yhteystietojen tapaan.

[39642](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39642) Add SMS number to hold found modals on return.tt

### Myöhässä olevat -raportille class-arvot emailille ja phonelle

Myöhässä olevat -raportille on lisätty class-arvot overdue_emailille ja overdue_phonelle. Tämä mahdollistaa esim. tietojen helpomman piilotuksen raportilta.

[39923](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39923) Add classes to email and phone in overdue report to allow for customization


## Command-line toiminnot

### Anonymisoi (poista) asiakastietoja items_last_borrower-taulusta

Tämä muutos mahdollistaa automaattisen tiedon poistamisen items_last_borrower-taulusta, johon tiedot tallennetaan StoreLastBorrower-järjestelmäasetuksen perusteella. Datan poisto tehdään anonymize_last_borrowers.pl -ajastetulla ajolla, minkä toimintaa säätelee uudet järjestelmäasetukset AnonymizeLastBorrower ja AnonymizeLastBorrowerDays. Kun ajastettu ajo ajetaan, poistetaan items_last_borrower-taulusta vanhemmat arvot kuin mitä AnonymizeLastBorrowerDays-järjestelmäasetuksessa on määritetty.

[23260](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=23260) Anonymize (remove) patron data from items_last_borrower

### Elasticsearchin mäppäysten resetoinnista loki

Elasticsearchin mäppäysten resestoinnista indeksin rakennuksen yhteydessä on lisätty loki.

[40722](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40722) Add logging to reset of elastic mappings files when rebuilding elastic

### Elasticsearchin indeksointiajoon lisätty -where-vaihtoehto

Elasticsearchin koha-elasticsearch -ajoon on lisätty -where-vaihtoehto, joka sallii erilaisten ehtojen lisäämisen ajoon, esimerkiksi yksittäisen biblionumberin uudelleenindeksoinnin.

[40964](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40964) koha-elasticsearch is missing –where option

## Maksut


### Räätälöity Maksun kuvaus viestipohjien avulla

Räätälöityihin viestipohjiin on lisätty uusi vaihtoehto _Maksun kuvaus (räätälöity)_, jolla pystyy lisäämään räätälöidyn tekstin Maksun kuvaus -sarakkeeseen halutuille maksutyypeille.

Tässä esimerkissä on lisätty viestipohja _NEW_CARD_-maksulle

<img width="1255" height="800" alt="kuva" src="https://github.com/user-attachments/assets/b4b079ae-4212-4859-8f82-bcae71694b13" />
* Viestipohjan koodiksi laitetaan maksutyypin koodi
* email/sähköposti-vaihtoehtoon lisätään haluttu maksun kuvaus. Viestipohjassa voi käyttää Template Toolkitia.
* Maksun kuvauksen voi lisätä niillä kielillä, mitkä Koha-asennuksessa on asennettuna.
* Kuvaus muodostuu maksuun sillä kielellä, mikä asiakkaalla on oletuskieleksi valittuna

<img width="557" height="403" alt="kuva" src="https://github.com/user-attachments/assets/e1ddf8c7-f5be-4df9-8037-7683bb5d67e8" />

[40255](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40255) Allow custom debit descriptions


## Varaukset

### Tulevaisuudessa voimaan tulevat varaukset voidaan määrittää estämään uusinnat

Tulevaisuudessa voimaan tulevat varaukset (jotka voidaan sallia  AllowHoldDateInFuture-järjestelmäasetuksella) eivät perinteisesti estä lainojen uusimista. Kohaan on lisätty uusi järjestelmäasetus FutureHoldsBlockRenewals, jolla saa muutettua tämän toiminnan. Jos se laitetaan päälle, tulevaisuudessa voimaan tulevat varaukset estävät lainojen uusimisen, jos varaus ei ole kauempana tulevaisuudessa kuin raja-arvo, jota käytetään ”Hyllyvaraukset”-raportin ConfirmFutureHolds-järjestelmäasetuksessa.

[40435](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40435) Allow CanBookBeRenewed to consider future holds

### Varausryhmät tai "rinnakkaisvaraukset"

Kohaan on lisätty toiminnallisuus, jolla voi tehdä varausryhmiä tai "rinnakkaisvarauksia", joissa mikä tahansa ryhmään kuuluvan tietueen nide täyttää varauksen ja muut ryhmään kuuluvat varaukset poistuvat.

Varausryhmiin liittyy uusi järjestelmäasetus _DisplayAddHoldGroups_ (vaatii myös, että DisplayMultiPlaceHold-järjestelmäasetuksen on päällä, jos varausryhmiä halutaan tehdä tiedonhaun kautta. Tämä sallii tietueiden valitsemisen jälkeen tehdä kaikkiin valittuihin varauksen kerralla).

<img width="741" height="450" alt="kuva" src="https://github.com/user-attachments/assets/17b39973-e5f0-4d5a-9111-ea8208cbc208" />

* Varausta tehdessä valitaan _Käsittele varausryhmänä_

<img width="1677" height="332" alt="kuva" src="https://github.com/user-attachments/assets/4b5ef138-84a8-4561-8937-830081e8f5c6" />

* Olemassa olevissa varauksissa tietueen tiedoissa näkyy Tiedot-sarakkeessa, jos varaus on osa varausryhmää

<img width="781" height="178" alt="kuva" src="https://github.com/user-attachments/assets/79d93208-7daf-4636-9480-b13e798953d1" />

* Asiakkaan tiedoissa Varaukset-välilehdellä näkyy Varausryhmä-sarakkeessa, mihin varausryhmään varaus kuuluu.

<img width="786" height="383" alt="kuva" src="https://github.com/user-attachments/assets/9deaa164-ead4-4769-8ae7-943b1f6e974f" />

* Kun jokin varausryhmään kuuluvan tietueen nide palautetaan, näytetään varauspopparissa, että varaus oli osa varausryhmää.

<img width="1583" height="137" alt="kuva" src="https://github.com/user-attachments/assets/d3b39dcd-b3ac-4285-8766-e8a14d2ef1b8" />

* Kaikki varausryhmään kuuluvat varaukset näkyvät asiakkaan Varaukset-välilehdellä, kunnes varausryhmän varauksen täyttänyt nide lainataan asiakkalle. Tiedoissa näkyy, mikä tietue/nide on täyttänyt varausryhmän.

<img width="818" height="381" alt="kuva" src="https://github.com/user-attachments/assets/0215e94d-2e23-4f45-95b2-4ba9b9140b7c" />

* Varaukset voi ryhmittää myös jälkikäteen asiakkaan Varaukset-välilehdellä valitsemalla halutut ja valitsemalla sen jälkeen _Ryhmitä valitut_.

<img width="893" height="576" alt="kuva" src="https://github.com/user-attachments/assets/fe17d160-200f-423c-af4c-a4f402c713b3" />

* Varausryhmän saa purettua, kun klikkaa Varausryhmä-sarakkeessa ryhmän numeroa. Siitä avautuu poppari, jossa on vaihtoehdot _Pura varausryhmä_ ja _Valitse varausryhmän varaukset_. Jälkimmäistä klikkaamalla poppari sulkeutuu ja asiakkaan varauksista tulee valituksi ryhmään kuuluvat varaukset.

* REST API: Lisätty uusi API-endpoint /api/v1/patrons/{patron_id}/hold_groups

[41957](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41957) Hyperhold/hold group information should show on ‘Hold found’ modal

[41983](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41983) Holds queue should show when holds are part of a group

[15516](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=15516) Allow to place a hold on first available item from a group of titles

[40517](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40517) Allow grouping existing holds

[40529](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40529) Update how hold groups work

[40552](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40552) Allow selecting all holds from a group

[40613](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40613) Allow ungrouping holds

### Varausten siirto tietueesta tai niteestä toiseen

<img width="589" height="414" alt="kuva" src="https://github.com/user-attachments/assets/456db6ac-19bb-48f2-83bf-5ec40df5b950" />

* Valitse siirrettävät varaukset ja klikkaa sen jälkeen _Siirrä valitut_ (käännös vielä kuvassa "kohdista").
* Jos kyseessä on tietuetasoinen varaus, voi sen siirtää toiseen tietueeseen

<img width="806" height="364" alt="kuva" src="https://github.com/user-attachments/assets/070fafe5-360e-40a2-be16-ff4b3972fdcf" />

* Anna sen tietueen biblionumber / tietuenumero, johon varaus(kset) siirretään, klikkaa Haku ja sen jälkeen vielä valitse ehdotettu tietue. Sen jälkeen valitse _Siirrä valitut varaukset_

<img width="719" height="445" alt="kuva" src="https://github.com/user-attachments/assets/b18dc30c-ed71-4b9f-86d4-6ef378cd0630" />

* Saat kuittauksen, että varaus siirrettiin

<img width="1322" height="372" alt="kuva" src="https://github.com/user-attachments/assets/8fb29f20-e145-45e8-b17e-5f6c8c818c8c" />

* Jos kyseessä on nidevaraus, pystyt siirtämään sen vain toiseen niteeseen

<img width="799" height="480" alt="kuva" src="https://github.com/user-attachments/assets/f40fac02-f99d-42ce-897f-e687c3e8a271" />

* Syötä sen niteen viivakoodi, johon nidevaraus siirretään, klikkaa Haku, valitse nide ja sen jälkeen vielä _Siirrä valitut varaukset_.

<img width="774" height="445" alt="kuva" src="https://github.com/user-attachments/assets/33006485-cb55-4684-afff-ead731f21b65" />

* Saat kuittauksen, että varaukset siirrettiin.

Toiminnon käyttämiseen tarvitaan uutta käyttäjäoikeutta _alter_hold_targets_.

[31698](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=31698) Add ability to move a hold to a new bibliographic record/item


### Varausten valitseminen mahdolliseksi asiakkaan tiedoissa Varaukset-välilehdellä

Asiakkaan tiedoissa Varaukset-välilehdellä on mahdollista valita halutut varaukset ja tehdä niille toimintoja.

<img width="1584" height="250" alt="kuva" src="https://github.com/user-attachments/assets/d539abcc-8083-4448-9141-5dd40ba789fb" />

* Kun varauksia on valittu, voi niitä 
  * peruuttaa (poistaa) 
<img width="500" height="259" alt="kuva" src="https://github.com/user-attachments/assets/78822481-9907-4bc8-b31b-15250c3cbf49" />

  * keskeyttää 
<img width="498" height="216" alt="kuva" src="https://github.com/user-attachments/assets/80e3acf7-08ce-4161-a620-53259f620362" />

  * ryhmittää 
<img width="498" height="172" alt="kuva" src="https://github.com/user-attachments/assets/1bddd669-69ad-4363-ad69-c0690a723378" />

[40395](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40395) Allow selecting multiple holds in patron detail page to perform actions on

### Varausten poisto tapahtuu jatkossa REST APIn kautta taustatyönä

Erilaiset varaustaulut asiakkaan tiedoissa, lainoissa ja tietueen varaukset-sivulla käyttää nyt REST APIa varausten poistamiseen. Jos varauksia poistetaan useita kerralla, viedään ne taustatöihin, josta työn etenemisen voi tarvittaessa tarkastaa. 

**Tarkista toimiiko tämä näin**, koska sandboxissa varausten massapoistot eivät menneet taustatöihin.

[40551](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40551) Make patron page holds table use API endpoint for cancellation

The patron holds tables on the patron details page, circulation page, and holds management page (reserve/request.pl) now use a REST API endpoint for cancelling holds, with bulk cancellations processed as background jobs.Previously, hold cancellations from these pages were processed synchronously through traditional page requests. When cancelling multiple holds at once, this could cause delays or timeouts on pages with many holds.Key improvements:

* Background processing: Bulk hold cancellations are now queued as background jobs, preventing page timeouts when cancelling multiple holds
* Consistent interface: Selecting and cancelling holds works the same way across all patron-related holds tables (patron details, circulation, and holds management pages)
* Better performance: The page doesn’t need to wait for all cancellations to complete before refreshing

For staff: When you cancel selected holds, the page may not refresh immediately. The cancellations are being processed in the background. You can check the status of the background job in Administration → Jobs.

Technical details:

This enhancement adds a new /holds/cancellation_bulk API endpoint (Bug 40550) that accepts multiple hold IDs and queues their cancellations as a background job, improving the reliability and user experience when managing large numbers of holds.


## Kaukolainat

### Kaukolainoihin tuki myös antolainaukselle ja ISO 18626 -standardille

Aiemmin Kohan kaukolainamoduulissa oli tuki vain ottolainaukselle, nyt sinne on lisätty tuki myös antolainaukselle ja ISO 18626 -standardille.

<img width="467" height="456" alt="kuva" src="https://github.com/user-attachments/assets/d758c4d0-3bf6-4856-9dda-6b693266a293" />


[37762](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37762) Expand ILL to allow for supplying agency/lending library workflows

### Kaukolainapyynnölle voi asettaa käsittelijän

Kaukolainapyynnölle asetataan automaattisesti käsittelijäksi pyynnön tekevä käyttäjätunnus. Sen voi myös vaihtaa jälkikäteen kaukolainanpyynnön tietoja muokatessa:

<img width="445" height="628" alt="kuva" src="https://github.com/user-attachments/assets/805e1637-08f1-4b4d-a2c6-8d0e7dcc345c" />

[40504](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40504) ILL requests should have ability to assign staff to manage

### Kaukolainan muokkaamisen jälkeen palataan pyynnön tietoihin

Aiemmin kun muokkasi kaukolainan tietoja, päätyi käyttäjä kaukolainojen listaukseen tallennuksen jälkeen. Nyt käyttäjä ohjataan takaisin muokatun pyynnön tietoihin.

[41009](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41009) When editing an ILL request, the user is returned to the list

### Vahvista kaukolainapyyntö -nappulan väriksi keltainen

Vahvista kaukolainapyyntö -nappula on määritetty pyynnön muokkaussivulla ns. päänappulaksi ja sen väriksi on muutettu Kohan muotoilusääntöjen mukaisesti keltainen tausta:

<img width="436" height="487" alt="kuva" src="https://github.com/user-attachments/assets/4d796b2a-329e-4122-aa17-7b7488ef2bae" />


[41536](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41536) ILL “Confirm Request” button fails to stand out as a primary action

### statistics/pseudonymized_transactions-tauluihin lisätty tietoja kaukolainoista

statistics-tauluun on lisätty tietoja kaukolainoihin liittyen: uusi sarake illrequest_id ja type-sarakkeeseen kaksi uutta arvoa illreq_created (kaukolainapyyntö luotu) ja illreq_comp (kaukolainapyyntö merkitty valmiiksi).

Jos pseudonymisointi on päällä, tiedot tallentuu myös pseudonymized_transactions-tauluun.

Tähän liittyen myös pseudonymized_borrower_attributes-taulu on nimetty uudelleen pseudonymized_metadata_values-tauluksi. Meillä tuo taulu näyttää tyhjältä, joten pitää tutkia, mihin tämä liittyy.

[37901](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37901) Add ILL pseudonymization

### Kun merkitään kaukolainapyyntö valmiiksi, tarjotaan ILL_STATUS_ALIAS-arvoja tallennettavaksi pyynnön tietoihin

Kun kaukolainapyyntö merkitään valmiiksi, tarjotaan mahdollisuutta asettaa pyynnölle ILL_STATUS_ALIAS-arvo.

<img width="393" height="181" alt="valintamahdollisuus" src="https://github.com/user-attachments/assets/b42b1de7-58c3-4706-a4c1-9328149bddcd" />

<img width="431" height="303" alt="valikko auki" src="https://github.com/user-attachments/assets/17e0eb59-af93-438e-b410-cd513c90e5fb" />

<img width="782" height="479" alt="tila" src="https://github.com/user-attachments/assets/a5f3abda-d6be-4830-abf5-aa8039e132a2" />

<img width="760" height="465" alt="tila kaukolainapyyntölistalla" src="https://github.com/user-attachments/assets/d2aca23b-a9cc-4720-80bd-1b9a9a32b820" />

[39917](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39917) Display a prompt for status alias when completing a request if ILL_STATUS_ALIAS in use

### Lehti- ja Lehtiartikkeli -tyyppiseen kaukolainapyyntöön lisätty Julkaisija-tieto

Lehti- ja Lehtiartikkeli-tyyppisen kaukolainapyynnön teostietoihin on lisätty Julkaisija-kenttä:

<img width="410" height="315" alt="julkaisija" src="https://github.com/user-attachments/assets/81a18ed5-62a3-4da7-9436-a2ac8f4ef3fd" />

[40012](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40012) Standard form missing publisher for journal articles

### Kaukolainapyynnön kirjastovalinnassa näytetään vain ne kirjastot, jotka on merkitty noutopaikoiksi

Kaukolainapyynnön kirjastovalinnassa näytetään vain ne kirjastot, jotka on merkitty noutopaikaksi kirjaston tiedoissa.

<img width="560" height="541" alt="Noutokirjasto-valinta" src="https://github.com/user-attachments/assets/d144137a-0c58-4f18-b0ce-ad96489ba396" />

<img width="487" height="90" alt="Noutopaikka-asetus" src="https://github.com/user-attachments/assets/56e63f4a-8c43-45c1-b567-02ddb8fab4c2" />

[40075](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40075) ILL Standard form should only show libraries that are pickup_locations

## Listat

### [42267](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=42267) Update lists pages to use grid layout for forms

En huomaa mitään uutta tai muuttunutta. Tarkista vielä nexteillä.

### ListOwnershipUponPatronDeletion-järjestelmäasetukseen lisätty uusi vaihtoehto 

ListOwnershipUponPatronDeletion-järjestelmäasetukseen on lisätty uusi vaihtoehto _muuta julkisten listojen omistaja, poista jaetut_, kun poistetaan asiakasta, joka omistaa julkisia tai jaettuja listoja.

[39145](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39145) Differentiate between deleting or transferring public and shared lists

## MARC-tietueet

### Kentän 857 tiedot näkyville perustiedot-näytölle

Kenttään 857 eli ELEKTRONISEN ARKISTON SIJAINTI JA KÄYTTÖ sisältö on lisätty näkyville perustiedot-näytölle.

<img width="766" height="432" alt="arkistolinkit" src="https://github.com/user-attachments/assets/39474a6b-a0f6-400f-b9f7-461a5acd7873" />

[38096](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38096) Field 857 is not considered for display on XSLT files

### Kielikoodin otsikoksi perustiedot-näytöllä "Laulettu tai puhuttu kieli"

Perustiedot-näytöllä on muutettu kielikoodi-rivin otsikoksi _Laulettu tai puhuttu kieli / Sung or spoken language_.

<img width="774" height="455" alt="laulettu tai puhuttu kieli" src="https://github.com/user-attachments/assets/e6efa9fc-92b6-4169-8750-a4ff58212d96" />

[41000](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41000) Update label on record detail pages for 041$d – “Spoken language” to “Sung or spoken language”

### Varoitus väärän mittaisesta kiinteämittaisesta kentästä mentäessä muokkaamaan tietuetta

Kuvailuun on lisätty varoitus väärän mittaisesta kiinteämittaisesta kentästä, kun mennään muokkaamaan kuvailutietuetta.

<img width="508" height="131" alt="kuva" src="https://github.com/user-attachments/assets/4959bb77-0a5e-422a-99ae-4cdb59d83809" />

Väärän mittaisesta kentästä ei edelleenkään varoiteta tietuetta tallennettaessa, mutta jos käytössä on meidän oma Nalkutin-liitännäinen, se varoittaa väärän mittaisista kentistä.

[40272](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40272) Add an alert for incorrect (MARC21) fixed-length control fields

[40284](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40284) MARC21: Adjust maxlength for 005, 006 and 007

### Hakutuloslistalle on lisätty kansikuvan tietoihin data-attribuutit

Hakutuloslistalle on lisätty kansikuvan tietoihin seuraavat data-attribuutit, vaikka nimekkeellä ei olisikaan kansikuvaa määritettynä.

* data-biblionumber
* data-itemtype
* data-itemtype_description
* data-title
* data-subtitle
* data-author
* data-isbn

Näitä data-attribuutteja voi hyödyntää, kun tekee CSS-säätöjä.

[40482](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40482) bookcover/bookcoverimg class in search results show include more data-attributes for customization

## Ilmoitukset ja kuitit

### Ilmoitusten CSS-määrityksien selkeyttäminen

Tästä on avattu meillä [tiketti #118](https://github.com/KohaSuomi/Koha-26x/issues/118)

[35267](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35267) Clarify CSS options for Notices

### Viestipohjille tuki Template Toolkitille

Seuraaville viestipohjille on lisätty tuki Template Toolkitille:

[36114](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36114) Port default TRANSFERSLIP notice to Template Toolkit syntax

[36127](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36127) Port default HOLDPLACED and HOLD_CHANGED notices to Template Toolkit syntax

## Paketointi

### [40164](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40164) Add Template::Plugin::JSON to handle JSON in Template Toolkit

This patch adds a new Template::Toolkit library to Koha’s dependencies. This library, while not directly used in Koha, can be used in Template::Toolkit-driven templates to access JSON structures (e.g. notices, report templates, etc).

A good example is making report templates that include JSON columns, like background_jobs.data.

## Asiakkaat

### Asiakkaiden yhdistäminen estetty, kun asiakashaussa klikataan "Valitse kaikki"

Asiakashaussa on estetty asiakastietojen yhdistäminen, kun käyttäjä klikkaa "Valitse kaikki" -nappulaa. Tällä estetään vahingossa kaikkien asiakastietojen yhdistäminen. _Yhdistä valitut asiakkaat_ -nappi muuttuu harmaaksi, kun _Valitse kaikki_ -nappia painetaan. Jos asiakastiedot valitaan yksitelleen, onnistuu edelleen useamman asiakastiedon yhdistäminen.

<img width="1021" height="611" alt="Valitse kaikki" src="https://github.com/user-attachments/assets/d473d2b2-bcdc-4a3f-a744-ddebcc889fa5" />

[21555](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=21555) Merging Patrons allows for all patrons to be selected

### Asiakkaita yhdistettäessä voi valita, mitä tietoja säilytetään poistettavasta asiakastiedosta

Asiakkaiden yhdistämiseen on lisätty mahdollisuus valita, mitä tietoja poistettavasta asiakkaasta säilytetään tiedot yhdistettäessä. Tiedot säilyvät, kun käyttäjä laittaa rastin _Kopioi arvo_ -ruutuun.

<img width="1287" height="598" alt="Kopioi arvo" src="https://github.com/user-attachments/assets/6e960bcc-266f-427e-b81c-38eaa3649c58" />

[30303](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=30303) Add ability to select which values to retain when merging patrons

### Asiakkaan Maksut-sivulle on lisätty id-attribuutti

Asiakkaan Maksut-sivulle on lisätty id="account-tabs" -attribuutti välilehtien navigaatioille (Tapahtumat, Maksa maksuja, Luo maksu, Luo credit-maksu). Tämä mahdollistaa sivun helpomman muokkaamisen CSS:llä.

[40794](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40794) Add an id to the div containing payments tabs

### Asiakkaiden yhdistämisestä lokimerkintä

Asiakkaiden yhdistämisestä tulee nyt lokimerkintä, jos BorrowersLog-järjestelmäasetus on päällä.

Poistuvan asiakkaan tietoihin tulee Poista-merkintä

<img width="965" height="352" alt="Poistunut asiakas" src="https://github.com/user-attachments/assets/822bfe21-bda0-4180-9a02-43f15397824b" />

Jäljelle jäävän asiakkaan tietoihin tulee Yhdistä-merkintä

<img width="1338" height="343" alt="Jäljelle jäänyt asiakas" src="https://github.com/user-attachments/assets/343a8a0e-704a-4e40-ba8b-ace1dc5e9f83" />


[22632](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=22632) Add logging of merged patrons


### Asiakkaan tiedoissa välilehtien sisällön laskureihin säätöjä

Asiakkaan Tiedot- ja Lainat-osiossa on osio, jonka eri välilehdillä näkyy esim. lainoja, varauksia, rajoituksia jne. Välilehden otsikon perässä on sulkeissa, kuinka monta lainaa/varausta/rajoitusta välilehdellä on. Laskurin taustavärejä on säädetty ja pääsääntöisesti numeron taustalla on vaaleansininen taustaväri. Rajoituksissa taustavärinä on punainen. Jos käytössä on Reklamaatiot-toiminto (Ilmoittaa palauttaneensa) näytetään kaksi numeroa: keskeneräiset ja valmiit. Laskurin taustaväri muuttuu oranssiksi, kun saavutetaan ClaimReturnedWarningThreshold-järjestelmäasetuksessa asetettu määrä reklamoituja lainoja.

<img width="829" height="164" alt="Välilehtien laskurit" src="https://github.com/user-attachments/assets/9fdee133-242d-4630-83d8-93570f6b2997" />


[26258](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=26258) Circulation tabs inconsistent with counters

### KESKEN Asiakastyyppiä muutettaessa voimassaoloajan muuttuminen 

[32581](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=32581) Update dateexpiry on categorycode change

[43005](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=43005) Regression: Changing category from details page section doesn’t trigger expiration update

UpdateExpiryDateOnCategoryChange
UpdateMessagingPrefsOnCategoryChange 

Tarkista, onko UpdateMessagingPrefsOnCategoryChange -asetusta meillä. Ei ehkä ole.

This fixes a regression where editing a patron’s record from the “Library use” section didn’t show the pop-up window if the patron category is changed (prompting to reset expiration date and messaging preferences to the patron category defaults).(Note: changing the patron category when editing a complete patron record was not affected, it was only not appearing when editing a patron record from the “Library use” section.)

### Asiakkaan tiedoissa näytetään asiakkaan viimeisin havaintoajankohta

Jos TrackLastPatronActivityTriggers-järjestelmäasetuksessa on valittuna vaihtoehtoja (esim. kirjautuessa, lainatessa, palautettaessa, uusittaessa jne), näytetään asiakkaan tiedoissa Viimeksi nähty -arvo.

<img width="326" height="467" alt="kuva" src="https://github.com/user-attachments/assets/54fee22f-dc26-43da-8461-4cab90068304" />

[33647](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=33647) Display borrowers.lastseen in patron record

### API noudattamaan PatronDuplicateMatchingAddFields-järjestelmäasetuksen määrityksiä

PatronDuplicateMatchingAddFields-järjestelmäasetuksella määritetään, mitkä borrowers-taulun kentät tarkistetaan, kun tutkitaan, onko lisättävä asiakas jo ennestään tietokannassa. Nyt myös API noudattaa tätä järjestelmäasetusta.

[40082](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40082) PatronDuplicateMatchingAddFields isn’t respected in the OPAC or the API

### Uusi ShowPatronFirstnameIfDifferentThanPreferredname-järjestelmäasetus

Uudella ShowPatronFirstnameIfDifferentThanPreferredname-järjestelmäasetuksella voi määrittää, näytetäänkö asiakkaan etunimi kutsumanimen lisäksi asiakkaita haettassa, kun se on eri kuin kutsumanimi. Etunimi näkyy hakasulkeissa nimen perässä hakutuloslistalla.

Tämä voi helpottaa asiakkaan tunnistamista silloin, kun asiakkaan kutsumanimi ei vastaa henkilötodistuksessa näkyvää nimeä.

<img width="591" height="347" alt="kuva" src="https://github.com/user-attachments/assets/4ac45b34-ba2a-4252-afa9-f4072b06be8f" />

[40245](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40245) Support option to display firstname in patron search results when different than preferred_name


### TARKISTA - Asiakkaalle lisättyjen viestien järjestelyä

Tää näyttäisi olevan jo nyt näin.

[40367](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40367) Improve display of messages on patron account

This adjusts the way patron messages are displayed on a patron account, grouping messages together and labeling them based on whether they are internal staff notes or OPAC messages.


## REST API

### borrowers.primary_contact_method myös osaksi REST APIa

Kun aikanaan borrowers-tauluun lisättiin primary_contact_method-sarake, sitä ei lisätty osaksi REST APIa. Nyt sekin on tehty.

[28701](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=28701) primary_contact_method not part of the REST API spec

### Lisätty API-rajapintareitti tilauskorien luomiseen

Lisätty API-rajapintareitti, jolla voi luoda tilauskoreja.

[29668](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=29668) Add API route to create a basket

### Lisätty API-endpoint, jolla voi hakea tiedon Koha-versiosta

REST APIin on lisätty endpoint, jonka avulla voi hakea tiedon käytössä olevasta Koha-versiosta. Se palauttaa täydellisen tiedon versiosta, esim. ‘25.06.00.029’ ja sen osat: pääversion numero, alaversion numero, julkaisunumeron, ylläpitoversion numero ja kehitysversion numero (jos olemassa). Tällä valmistellaan tulevaa /status-endpointia, jolla haetaan tiedot Tietoa Kohasta -sivulle.

[41107](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41107) Create an API endpoint to get Koha version

### REST API-rajapintreitti järjestelmäasetusten listaamiseen

[41994](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41994) REST API route to list system preferences

### REST-endpoint GET /libraries/{library_id}/closed_dates

[42206](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=42206) Add REST endpoint GET /libraries/{library_id}/closed_dates

### Endpointit yksittäisten debit- ja credit-maksurivien hakemiseen

[38931](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38931) Add endpoints for individual credits and debits

### days_late-arvon upotus tilauskorin tietojen hakutuloksiin

[39816](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39816) Allow embedding days_late in baskets


### Julkinen REST-endpoint Lisäsisällöille (additional_contents)

TARKISTA: Koskeeko tämä oikeasti vain uutisia ja html-muokkauksia, vaikka muitakin additional_contenteja on olemassa

Uusi julkinen REST API -endoint lisäsisältöjen noutamiseen ilman autentikointia. Lisäsisältöjä ovat Uutiset, HTML-muokkaukset, Sivut, Tietuenäyttöjen mukautukset, OPACUserJS ja OPACUserCSS. Ulkopuoliset sovellukset ja verkkosivut voivat hakea endpointin kautta näytettäväksi Uutisia ja lisäsisältöjä.
 
Endpointin tiedot:
– Path: /api/v1/public/additional_contents
– Method: GET
– Authentication: None required (public endpoint)
– Query parameters:
– Standard search and filter parameters for finding specific content
– lang: Filter by language code to retrieve content in a specific language
– embed: Use translated_contents to include all available translationsKey features:

* Julkinen pääsy: Ei vaadi tunnistautumista, joten se soveltuu kirjaston uutisten esittämiseen ulkoisilla verkkosivustoilla.
* Monikielisyystuki: Hae sisältöä tietyillä kielillä tai nouda kaikki käännökset kerralla käyttämällä `translated_contents`-upotusta.
* Joustava suodatus: Hae ja suodata lisäsisältöä API:n vakioparametrien avulla.
* Sisältötyypit: Käytä sekä uutisia että HTML-mukautuksia saman rajapintapisteen (endpoint) kautta.


Esimerkkejä käyttötapauksista:
– Kirjaston uutisten näyttäminen ulkoisella verkkosivustolla
– OPAC-tiedotteiden integroiminen kirjastoportaaliin
– Sellaisten mobiilisovellusten kehittäminen, jotka näyttävät kirjaston tiedotteita
– Kirjastotietojen räätälöityjen näkymien luominen

[39900](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39900) Add public REST endpoint for additional_contents

### Maksimipituuksia lisätty

[40176](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40176) Add maxLength to the item definition

[40177](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40177) Add maxLength to the library definition

[40178](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40178) Add maxLength to the patron definition

[40179](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40179) Add maxLength to the patron’s category definition

[40434](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40434) Add maxLength to the vendor definition

### [40542](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40542) Add cancellation_reason to holds strings embed

### /holds/cancellation_bulk endpoint

Uusi /holds/cancellation_bulk endpoint, jonka välityksellä voi poistaa kerralla ison määrän varauksia. Varaukset viedään taustatöihin.

– Method: POST
– Path: /api/v1/holds/cancellation_bulk
– Parameters:
– hold_ids (required): Array of hold IDs to cancel
– cancellation_reason (optional): Reason for cancellation
– Response: Returns a background job ID for tracking the cancellation progress

Vaadittavat käyttäjäoikeudet:
– reserveforothers – Place and modify holds for patrons

[40550](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40550) Add /holds/cancellation_bulk endpoint


## Raportit

### Raporttien suoritusajalle voi määrittää maksimiajan

Tämä lisää mahdollisuuden asettaa SQL-raporttikyselyille enimmäissuoritusajan sekunneissa. Tätä rajaa pidempään kestävät raportit keskeytetään automaattisesti. Asetus määritetään koha-conf.xml-tiedostossa asettamalla parametri report_sql_max_statement_time_seconds. Oletusarvoisesti toiminto on pois päältä.

[39164](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39164) Add max_statement_time to SQL report queries

### Raportin ajaminen vahingossa useampaan kertaan estetty

Aja raportti ja Päivitä ja aja SQL -nappuloita voi painaa vain kertaalleen. Nappulat muuttuvat epäaktiivisiksi ja niissä pyörii "spinneri", kunnes raportti on valmistunut. Tämä estää raportin ajamisen vahingossa useamman kerran ja järjestelmän ylikuormittamisen. 

This improvement uses a new reusable throttled button component that automatically re-enables after a configurable timeout and correctly handles browser back-forward cache navigation. The component wraps icons in semantic containers for accessibility (aria-busy) and is designed to be reused across other parts of the staff interface.

[40896](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40896) Run report button should be disabled after click

[41918](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41918) Prevent users from running the same report multiple times concurrently

### Lisätty määritys, kuinka montaa raporttia käyttäjä voi ajaa yhtäaikaisesti

koha-conf.xml-tiedostoon on lisätty uusi asetus total_running_reports_per_user_limit, jolla voi määrittää kuinka montaaa raporttia käyttäjä voi ajaa yhtäaikaisesti.

[41919](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41919) Limit number of current reports a single user can run simultaneously

### Tallennetun raportin tulosten muuntaminen DataTables-muotoon mahdolliseksi

Tallennettuihin raportteihin on lisätty ominaisuus, jolla raportin tulokset saa muutettua DataTables-muotoon, jolloin käyttäjä pystyy esim. järjestelemään tuloksia sarakkeen mukaan, hakemaan tuloksista, säätämään sarakkeita näkyville ja pois näkyviltä tai valita näytettävien rivien määrän ilman, että raportti ajetaan uudestaan. Myös muut Kohan normaalit taulukkotoiminnot ovat käytettävissä. Kopioi jaettava linkki -napin osoitteen kun antaa kaverille, niin hän saa saman raportin tulokset sellaisena kuin itse säädit ne näkyville.

Perinteinen näkymä
<img width="1513" height="456" alt="perinteinen" src="https://github.com/user-attachments/assets/1d88ac55-0695-4bd3-90d3-986a8c4c2759" />

Tulokset DataTables-muodossa
<img width="1576" height="484" alt="datatables" src="https://github.com/user-attachments/assets/8882405b-ed09-46be-8098-764716c38a76" />

[42190](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=42190) Add datatables to reports

### Uusi käyttäjäoikeus, jolla sallitaan käyttäjän poistavan vain omia raporttejaan

Uusi käyttäjäoikeus _delete_own_reports_, jolla voidaan rajoittaa käyttäjän poisto-oikeuden vain hänen omiin raportteihin.

Vanha delete_reports-käyttäjäoikeus on jaettu kahdeksi oikeudeksi: delete_own_reports ja delete_all_reports

[42406](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=42406) Create permission to allow user to delete only their own reports

### Tallennettujen raporttien huomautus-kenttään sallitaan valittujen html-tägien käyttö

Tallennettujen raporttien huomautus-kenttään sallitaan valittujen html-tägien käyttö. 

Tekoälyn mukaan HTML-koodiin jätetään yleensä vain muotoiluun ja perusrakenteeseen liittyvät vaarattomat elementit:
* Tekstin muotoilu: ```<b>, <i>, <strong>, <em>, <p>, <br>, <h1>–<h6>```
* Listat: ```<ul>, <ol>, <li>```
* Linkit ja kuvat:``` <a> (usein vain href-attribuutilla) ja <img>(usein vain src- ja alt-attribuuteilla), jos ne viittaavat turvallisiin osoitteisiin.```

[23978](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=23978) Notes field in saved reports should allow for (scrubbed) HTML

## SIP2

### SIP2-tunnusten ylläpito virkailijaliittymään

Virkailijaliittymään on lisätty uusi toiminnallisuus, jolla voi määrittää SIP-palvelimelle määritettävät SIP2-tunnukset, instituutiot ja järjestelmäasetusten ohitukset. Tehdyt muutokset tulevat voimaan samantien ilman SIP-palvelimen uudelleenkäynnistämistä.

Server params and listeners are intentionally not included in this work and must still be configured in the SIPConfig.xml file.

[37893](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37893) Migrate some SIP configuration into the staff interface


### Mahdollisuus lähettää asiakkaan kotikirjasto AO-kentässä

SIP2-tilien määrityksessä on mahdollista määrittää, lähetetäänkö AO-kentässä asiakkaan kotikirjastotieto.

[41311](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41311) Add ability for SIP to send patron home library ( branchcode ) in AO field


## Haku

### Uusi järjestelmäasetus ElasticsearchEnableZebraQueue

TARKISTA: Mitä tähän asetukseen kannattaa meillä laittaa?

[21820](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=21820) Zebraqueue should not be added to when only Elasticsearch is used

We added a new syspref “ElasticsearchEnableZebraQueue”. If disabled, no data will be written to the zebraqueue table, because usually when using Elasicsearch you don’t need to also run Zebra.

But if your workflows require changed biblio/auths to show up in the zebraqueue table, set the syspref to “enable”. When upgrading, the old behavior will be kept, i.e. the syspref is set to “enable”. New installations will default to “disable”.

### Elasticsearchin mäppäykset mahdollista viedä YAML-tiedostoksi

Hakukoneen asetuksissa (Elasticsearch) on mahdollista viedä mäppäykset YAML-tiedostoksi. Se onnistuu Hakukentät-, Nimeketietueet- ja Auktoriteeti-välilehtien alareunasta Nollaa määritykset -napin vierestä:

<img width="672" height="422" alt="mäppäysten vienti" src="https://github.com/user-attachments/assets/f9699c67-b257-4afa-a86e-a12c8566ef01" />

[22639](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=22639) Ability to export Elasticsearch mappings and facets settings


### title-indeksiin lisää kenttiä

title-indeksiin on lisätty lisää kenttiä mukaan: 440$a, 600$t, 800$t, 810$t, 830$n$p

Nämä ei tule automaattisesti meille mukaan. Osa näistä (440$a, 830$n$p) on jo title-series-indeksissä. 600$t, 800$t, 810$t ovat name-and-title -indeksissä.

[36849](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36849) Add more tags to Elasticsearch mapping for title, title as phrase

### Uusia kenttiä note-indeksiin

Note-indeksiin on lisätty uusia kenttiä: 501$a, 503$a, 504$a, 508$a, 511$a, 521$a, 538$a, ja 547$a

Nämä eivät tule automaattisesti meille mukana indeksiin.

[36853](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36853) Enhance Elasticsearch Notes/Comments MARC21 index mappings

### subject-indeksiin mukaan 630$a

subject-indeksiin on lisätty kenttä 630$a. Meiltä tämä jo löytyykin.

[37099](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37099) Add uniform title fields to the title and subject Elasticsearch index mappings

### Auktoriteettien yhdistäminen tai päivittäminen aiheuttaa jatkossa yhden indeksoinnin taustatyön

Aiemmin auktoriteettien yhdistäminen tai päivittäminen aiheutti yhden taustatyön per nimeke, mutta nyt se aiheuttaa yhden taustatyön, joka sisältää kaikki yhdistämisessä/muokkauksessa mukana olleet tietueet.

[40577](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40577) Bulk update Elasticsearch index for bibliographic records after authority change

## Kausijulkaisut

### Kausijulkaisujen vastaanotto -sivulle lisätty Luo seuraava -nappi

Kausijulkaisujen vastaanotto -sivulle on lisätty Luo seuraava -nappi. Se on vastaava kuin mitä aiemmin on lisätty Numerohistoria-sivulle.

<img width="1191" height="340" alt="kuva" src="https://github.com/user-attachments/assets/9fd3911c-e9d4-4e95-829d-f6c69805daec" />

[38009](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38009) Add a generate next button in serials receive page

### Kausijulkaisutilauksen tietoihin uusi valinta sille, laitetaanko seuraavalle vastaanotettavalle numerolle valmiksi rasti

Kausijulkaisutilauksen tietoihin on lisätty uusi valinta sille, laitetaanko seuraavalle vastaanotettavalle numerolle valmiiksi rasti Numerohistoria-sivun taulukossa.

Kausijulkaisutiilausta muokatessa tai lisätessä on ensimmäisellä sivulla alimmaisena uusi vaihtoehto _Esivalitse numerot kokoelmat-taulukossa_:

<img width="1276" height="1017" alt="esivalitse" src="https://github.com/user-attachments/assets/04b1b87f-9027-4b88-8fb9-4beab1e2b072" />

Jos ylläolevaan asetukseen laittaa valinnan, tulee Numerohistoria-sivulla automaattisesti valinta seuraavalle vastaanotettavalle numerolle Muokkaa-sarakkeeseen:

<img width="1586" height="542" alt="kuva" src="https://github.com/user-attachments/assets/d23a9466-9dfe-46fb-ae52-53ed019faa6d" />

Valinta ei tule automaattisesti päälle nykyisiin kausijulkaisutilauksiin.

[38061](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38061) Serials collection table improvements


### Kun muokkaa kausijulkausutilaukseen liittyvää nidettä ehdotetaan tallennuksen yhteydessä myös kausijulkaisunumeron muokkaamista

Kun muokkaa kausijulkausutilaukseen liittyvää nidettä ehdotetaan tallennuksen yhteydessä myös kausijulkaisunumeron muokkaamista.

<img width="547" height="244" alt="kausijulkaisutilaukseen liittyvä numero" src="https://github.com/user-attachments/assets/c8d94c14-66cb-4d49-af99-256073757fbc" />

Jos valitsee, että muokataan myös kausijulkaisunumeroa, siirtyy Koha kyseiseen kausijulkaisutilaukseen vastaanottosivulle, jossa voi valita sen jälkeen _Muokkaa nidettä_.

<img width="1277" height="226" alt="kausijulkaisunumeron muokkaaminen" src="https://github.com/user-attachments/assets/be568e78-0a12-4943-9981-97301e17e978" />

[37116](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37116) Add the option to edit linked serials when editing items

### Uusi järjestelmäasetus DisplayPublishedDate, jolla voi määrittää näytetäänkö Kokoelmat-taulukossa niteen vastaanottopäivä vai ei

Uudella DisplayPublishedDate-järjestelmäasetuksella voi määrittää, näytetäänkö Perustiedot-sivulla Kokoelmat-taulukossa kausijulkaisuniteen vastaanottopäivä vai ei.

Asetus ei päällä:

<img width="1021" height="374" alt="päivämäärät ei näkyvillä" src="https://github.com/user-attachments/assets/1e9ab642-bcce-4524-a0e7-59661f92a5f2" />

Asetus päällä: 

<img width="1028" height="411" alt="päivämäärät näkyvillä" src="https://github.com/user-attachments/assets/9a087fe7-59cb-4171-ad78-9f8332ff0e66" />


[40070](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40070) Make appending published date to serial enumeration optional on detail pages

## Virkailijaliittymä

### Kirjautumissivulla voi saada jo kirjoitetun salasanan näkyville

Kirjautumissivulle on lisätty valinta "Näytä salasana", jonka valitsemalla salasana-kenttään kirjoitettu salasana näytetään palluroiden sijaan selkokielisenä tekstinä. Toiminnolla voi tarkistaa, tuliko salasana kirjoitettua oikein.

<img width="331" height="497" alt="Näytä salasana -valinta" src="https://github.com/user-attachments/assets/2c78c03e-ce66-4028-a42a-4f0747c86c5f" />

[24949](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=24949) Provide password visibility toggle / icon to unmask password on staff login screen


### Lokien katselu -työkalussa Erot-sarakkeen tiedot nätimmin näytille

Lokien katselu -työkalussa on Erot-sarakkeen sisältö laitettu nätimmin näkyville.

Niteen tietoja muutettu:

<img width="615" height="155" alt="niteen muuttuneet tiedot" src="https://github.com/user-attachments/assets/c9da6cd8-342e-402a-95f3-634b1730da32" />

Varauksen tietoja muutettu:

<img width="496" height="210" alt="varauksen muuttuneet tiedot" src="https://github.com/user-attachments/assets/a271353b-76ad-40b9-a69a-fd5c867923e3" />

[36698](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36698) Display ‘diff’ nicely in action logs

### Inventaario-työkalun tulostaulukkoon Kausijulkaisun numerointi -sarake

Inventaario-työkalun tulostaulukkoon on lisätty näkyville Kausijulkaisun numerointi -sarake:

<img width="583" height="435" alt="kausijulkaisun numerointi" src="https://github.com/user-attachments/assets/4aa8aea4-81a8-4ff4-9118-9c871440d3e6" />

[38946](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38946) Add serial enumeration to inventory table

### DataTables päivitetty versiosta 2.1.8 versioon 2.3.4

DataTables eli toiminto, joka luo erilaisia taulukoita Kohan eri näkymissä on päivitetty uudempaan versioon. Mukana on erilaisia parannuksia ja virheenkorjauksia, mutta taulukot pitäisi toimia suunnilleen samalla tavalla kuin aiemminkin.

[40816](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40816) Upgrade DataTables from 2.1.8 to 2.3.4

### Viesti asiakkaalle -toimintoon mahdollisuus lähettää asiakkaalle myös tekstiviesti (SMS)

Viesti asiakkaalle -toimintoon on lisätty mahdollisuus lähettää asiakkaalle myös tekstiviesti (SMS).

<img width="815" height="484" alt="Jätä viesti" src="https://github.com/user-attachments/assets/be70f795-1e42-4b4f-81f9-08e444f86fd9" />

Viestiä lähetettäessä voi käyttää valmiita ennakkoon määritettyjä viestejä tai kirjoittaa itse viestin sisältö.

Ennakkoon määritettyjä viestejä voi lisätä Työkalut -> Ilmoitukset ja kuitit -> Uusi ilmoitus -> Asiakkaat (räätälöity viesti) ja kirjoittamalla haluttu teksti Tekstiviesti-viestityypin alle.

<img width="1266" height="875" alt="Räätälöity viesti" src="https://github.com/user-attachments/assets/939dc8dc-f135-4d82-bf6d-b06ff75e807c" />

[40933](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40933) Add SMS support under Add message feature

### Kokoelma-tieto Vastaanotettavat kuljetukset -raportille

Vastaanotettavat kuljetukset -raportille on lisätty näkyville niteen kokoelma-tieto.

<img width="1600" height="293" alt="Kokoelmatieto" src="https://github.com/user-attachments/assets/e2aff91c-d27b-41c1-909a-597b95e5f15c" />

[41206](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41206) Add collection to transfers to receive


### Korissa ja listassa ISO2709-latausmuoto nimetty uudelleen muotoon MARC

Korissa ja listassa on mahdollista ladata teosten tiedot eri muodoissa. Aiemmin siellä oli yhtenä vaihtoehtona _ISO2709_, joka on nyt nimetty uudelleen muotoon _MARC_.

<img width="800" height="596" alt="Latausmuodot" src="https://github.com/user-attachments/assets/02045a6a-941f-4968-8c17-59816db1db88" />

[41885](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41885) Rename iso2709 to MARC for the staff interface download options for the cart and lists (to match the OPAC)

### Nidehakuun osioille id:t helpompaa CSS-muokkausta varten

Nidehaussa on lisätty eri osioille id:t, jotta sivua on helpompi muokata CSS:llä.

* Kirjasto ja hyllypaikka: librarylocation
* Nidetiedot: access_and_condition
* Viivakoodi-haku: barcodesearch
* Signum ja lainaus: callnumber_checkouts

[36518](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36518) Add unique IDs to the fieldsets of the item search form to facilitate customization

### Tiedonhaun hakutuloslistalle mahdollisuus suodattaa näkyville vain kirjautumiskirjaston niteet

Uudella järjestelmäasetuksella FilterSearchResultsByLoggedInBranch voi lisätä tiedonhaun hakutuloslistan yläpuolelle napin "Näytä vain kirjautumiskirjaston niteet", jolla saa suodatettua näkyvistä muiden kuin kirjautumiskirjaston niteet. Jos kirjautumiskirjastossa ei ole tietueessa niteitä, kerrotaan tulokseksi "0 oman kirjaston nidettä". Tietue ei siis katoa kokonaan hakutuloslistalta.

Hakutuloslista ennen kuin painetaan "Näytä vain kirjautumiskirjaston niteet" -nappia

<img width="1573" height="500" alt="kaikki niteet" src="https://github.com/user-attachments/assets/e338a532-0146-4055-883b-958ed60acfe8" />

Hakutuloslista sen jälkeen, kun on painettu "Näytä vain kirjautumiskirjaston niteet" -nappia

<img width="1581" height="400" alt="kirjautumiskirjaston niteet" src="https://github.com/user-attachments/assets/26b90a6f-9f8b-49d8-9c32-647e36b2bd4c" />

Muiden kirjastojen niteet saa takaisin näkyville klikkaamalla samaa nappia uudelleen. Nyt sen nimi on "Näytä kaikkien kirjastojen niteet".

Tieto napin painalluksesta tallennetaan selaimen localStorageen eli valinta pysyy tallessa kunnes käyttäjä kirjautuu ulos Kohasta.

[37883](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37883) Add a filter for staff search results to filter by library

### Nidehakuun lisätty valinta "Unohda edellisen haun nidevalinnat"

Nidehakuun on lisätty valinta "Unohda edellisen haun nidevalinnat", jonka ollessa valittuna seuraavassa haussa unohdetaan edellisen haun aika tehdyt nidevalinnat hakutulostaulukossa. Aiemmin niteet jäivät muistiin ja ne saattoivat päätyä useamman kerran niteiden erämuokkaukseen, vaikka ne eivät olleet enää osa uudempaa hakutulosta. Tästä saattoi aiheutua aiheettomia muutoksia niteisiin erämuokkauksessa.

<img width="500" height="313" alt="Unohda nidevalinnat" src="https://github.com/user-attachments/assets/cd684700-7d30-40e1-82fd-3398c1562ce3" />

[38438](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38438) Make Add persistent selections and batch operations to item search optional

### Nidemuokkauksen pohjien työkalupalkin ulkonäköä parannettu

Niteen lisäyksessä pystyy käyttämään nidemuokkauksen pohjia. Nyt nidepohjien työkalupalkin ulkonäköä on parannettu.

<img width="1577" height="200" alt="nidemuokkauksen pohjien työkalupalkki" src="https://github.com/user-attachments/assets/217131b1-b5dc-4423-9f17-c896ecaaf3ab" />

[38942](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38942) Item template toolbar is not like other toolbars

### Asiakastietojen yhteenvedossa ylipitkät tiedot eivät enää tulvi ulos laatikosta

Jos asiakkaalla on ylipitkiä tietoja, jotka näytetään asiakkaan tiedoissa asiakastietojen yhteenvetolaatikossa vasemmalla, on ne aiemmin tulvineet laatikon reunan yli.

<img width="799" height="290" alt="ylivuotava varaustunnus" src="https://github.com/user-attachments/assets/7289f33a-6a71-484c-a6ec-c9c12bb9137f" />

Tämä on nyt korjattu ja ylipitkät tiedot katkaistaan laatikon reunaan

<img width="785" height="232" alt="laatikon reunaan katkeava varaustunnus" src="https://github.com/user-attachments/assets/74365ce1-43e1-4313-b811-acef232d733f" />


[40288](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40288) patron details in patron sidebar overflow the sidebar


## Ylläpito

### Riville korostus klikatessa laina- ja maksusäännöissä

Kun laina- ja maksusäännöissä klikkaa sääntötaulukon riviä, tulee se korostetuksi. Useamman rivin pystyy korostamaan yhtä aikaa. Korostus poistuu, kun riviä klikkaa uudelleen.

<img width="825" height="596" alt="kuva" src="https://github.com/user-attachments/assets/f92cc15d-3946-4c1b-849b-8e1de3132b39" />


[40757](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40757) Highlight circulation rules on click


### Uuden kirjaston luontiin lisätty vihje välimerkkien käytön ongelmista kirjastotunnuksessa

Kun lisätään uutta kirjastoyksikköä, on kirjaston tunnuksen yhteyteen lisätty vihje, joka varoittelee, ettei välimerkit ole sallittuja ja ne voi aiheuttaa ongelmia haussa.

<img width="610" height="115" alt="välimerkit kirjastotunnuksessa" src="https://github.com/user-attachments/assets/dfe4c6f9-75b6-42e2-af75-be50a1840608" />


[28495](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=28495) Add hint about whitespace usage upon library creation


### Suoria linkkejä kuvailupohjissa

MARC-kuvailupohjien ylläpidossa on lisätty kuvailupohjien etusivulle suora linkki oletuskuvailupohjan katseluun ja suora linkki nidekenttään, kun ollaan katsomassa jotain kuvailupohjaa.

Katso oletuskuvailupohjaa -linkki MARC-kuvailupohjien etusivulla

<img width="654" height="361" alt="kuva" src="https://github.com/user-attachments/assets/947ba46f-7621-46c5-aac3-543e22c1470e" />

Näytä nidekenttä (952) -linkki kun ollaan katsomassa kuvailupohjan tietoja

<img width="794" height="406" alt="kuva" src="https://github.com/user-attachments/assets/0a05baab-0588-4f03-b2dd-63bfdf1389ed" />

[39824](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39824) Add a direct link to default framework in MARC bibliographic frameworks page

[39825](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39825) Add a direct link to items tag in MARC bibliographic framework page


### [39897](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39897) Make EDI accounts a configurable DataTable

Tämä ei toimi, tein yhteisöön tiketin:  [Bug 44004](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=44004) Bug 39897 - Make EDI accounts a configurable DataTable - not working

This enhancement converts the EDI accounts table from a standard table to a DataTable – so you can now sort, filter, configure the columns, export the data, and so on (Koha administration > Acquisition parameters > EDI accounts).

### Kohan MARC-määritykset-sivulla kehotetaan ajamaan myös batchRebuildItemsTables.pl muutosten jälkeen

Kohan MARC-määritykset-sivulla kehotetaan ajamaan myös batchRebuildItemsTables.pl-skripti, jos määrityksiin tehdään muutoksia. Aiemmin kehotettiin ajamaan vain batchRebuildBiblioTables.pl-skripti.

[40343](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40343) Koha to MARC mapping should suggest to run batchRebuildItemsTables.pl


## Sivupohjat

### Kuvailu-osion haussa näytetään hakutulosten yhteydessä käytetyt hakutermit

Samaan tapaan kuin nyt tarkassa tiedonhaussa, näytetään myös kuvailu-osion haussa tulosten yläpuolella haussa käytetyt termit. 

<img width="1091" height="483" alt="hakutermi" src="https://github.com/user-attachments/assets/3202840b-9859-4301-98d6-6a1d4646104d" />

Hakutermi näytetään myös sivun murupolussa ja selaimen välilehden nimessä.

[37773](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37773) Show search term in cataloging search results


### Ulkonäkösäätöjä eri paikoissa

Erilaisten lomakkeiden ulkonäköä on säädetty näissä paikoissa:
* Kirjastoryhmät
* Maksutyypit, credit-tyypit, kassat, tiskit
* Valuutat ja vaihtokurssit
* Budjetit
* Sopimukset
* Tilit
* EDI-tilit
* Kirjasto-EANit
* Auktoriteettityypit, tagit ja osakentät
* Nidehakukentät
* OAI-ryhmät
* OAI-tietovarannot
* SMS-palveluntarjoajat
* SMTP-palvelimet


[39780](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39780) Update library groups form to use grid layout

[40113](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40113) Update accounting admin pages to use grid layout for forms

[41823](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41823) Update acquisitions admin pages to use grid layout for forms

[41827](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41827) Update authority types pages to use grid layout for forms

[Bug 42118](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=42118) - Update various admin pages to use grid layout for forms - Part 2

### Asiakkaan muokkaussivulle kenttien otsikoille tunnisteet

Asiakkaan muokkaussivulle on lisätty kenttien otsikoille tunnisteet. Tämä helpottaa erilaiset jquery-muutosten kohdistamisen tiettyihin otsikoihin.

[41638](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41638) Patron record field labels lack distinct id in HTML

### Kausijulkaisujen Reklamaatiot-sivun taulukko määriteltäväksi

Kausijulkaisujen Reklamaatiot-sivun taulukko on muutettu määriteltäväksi (DataTables-muotoon) ja siinä on nyt tutut toiminnot Sarakkeet, Vie, Kopioi jaettava linkki, Määrittele ja hakukenttä.

<img width="1000" height="444" alt="reklamaatiot" src="https://github.com/user-attachments/assets/5d85437a-351b-4e94-a6f8-71458071d053" />

[16721](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=16721) Add table configuration to serial claims table

### Virhesivuilla käytettävä sähköpostiosoite noudattamaan ReplytoDefault-järjestelmäasetusta

Erilaisilla virkailijaliittymän ja Kohan verkkokirjaston virhesivuilla näytetään/käytetään sähköpostiosoite jatkossa ReplytoDefault-järjestelmäasetuksen mukaisesti.

[28146](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=28146) E-mail address used on error pages should respect ReplytoDefault

## Työkalut

### MARC-muokkauksen pohjien vienti ja tuonti mahdolliseksi

MARC-muokkauksen pohjia voi nyt viedä ja tuoda. Toimintoa voi käyttää joko jakamaan hyväksi havaittu muokkauspohja muille tai vain ottaa muokkauspohjat talteen.

Viennissä voi viedä joko kaikki kerralla tai valita yksittäisen muokkauspohjan vietäväksi.

<img width="540" height="750" alt="kuva" src="https://github.com/user-attachments/assets/630f79f8-4f6b-471d-b53d-eb87aaf975cc" />

Tuonnissa valitaan koneelta tuotava muokkauspohja

<img width="544" height="225" alt="kuva" src="https://github.com/user-attachments/assets/cb13b052-1223-44b2-932e-998e7af8a8d2" />

[16994](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=16994) Import and export MARC modification templates


### Lokien katselussa Erot-sarakkeeseen tiedot asiakkaan, tietueiden ja niteiden sekä auktoriteettien muokkauksista

Lokien katselu -työkalussa näkyy jatkossa Erot-sarakkeessa (Diff) tieto myös, kun on muokattu asiakasta, kuvailutietuetta, nidettä tai auktoriteettia.

Erot-sarakkeessa näkyy selkeästi mitä tietoa muutettiin sekä mikä sen arvo oli ennen ja jälkeen muutoksen.

<img width="397" height="140" alt="kuva" src="https://github.com/user-attachments/assets/7ac895a2-e66b-4f00-b491-e5b21a769742" />

[40136](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40136) Record diff in action logs when modifying a patron
[42032](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=42032) Add diff support to AUTHORITIES action logs
[40135](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40135) Record diff in action logs when modifying a bibliographic record

### Eräpäiväkalenteri-työkalussa ei toiminut Näytä menneet kiinniolopäivät -valinta

Eräpäiväkalenterissa ei toiminut Yksittäinen kiinniolopäivä -osiossa valinta Näytä menneet kiinniolopäivät -valinta. Nyt se toimii. 

<img width="772" height="170" alt="näytä menneet kiinniolopäivät" src="https://github.com/user-attachments/assets/022c70e8-c7d1-4f2e-acb1-8eb86a0193da" />

[40905](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40905) Past unique holidays not shown when enabling Show past checkbox

### Inventaario-työkalun tuloksissa hyllypaikka omaksi sarakkeekseen

Inventaario-työkalussa on siirretty hyllypaikka omaksi sarakkeekseen. Aiemmin se oli osana Kirjasto-saraketta.

<img width="997" height="483" alt="kuva" src="https://github.com/user-attachments/assets/2bd76637-76f8-4cb3-8bc8-f343784dfe16" />

[41126](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41126) Move shelving location into a separate column in inventory


### IntranetReportsHomeHTML-järjestelmäasetus HTML-muokkaukseksi

IntranetReportsHomeHTML-järjestelmäasetus on muutettu HTML-muokkaukseksi. Tämä mahdollistaa mm. eri kieliversioiden tekemisen Raportit-sivulle lisätyille omille teksteille.

<img width="1052" height="601" alt="MARC-virheraportit" src="https://github.com/user-attachments/assets/416f66ac-6adf-4a4e-8019-1002bb10b9c9" />

<img width="1596" height="300" alt="HTML-muokkaukset" src="https://github.com/user-attachments/assets/26081ff0-5041-482f-ba80-3281eb05830f" />



[34561](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=34561) Move IntranetReportsHomeHTML to HTML customizations


## Verkkopalvelut

### OAI-PMH noudattamaan OpacSuppression-järjestelmäasetusta

[37713](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37713) OAI-PMH – Honour OpacSuppression syspref

## Bugikorjauksia

### Korjattu: Maksun huomautuksen muokkaaminen päivitti accountlines.date-kentän arvon

[41761](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41761) Updating accountlines note sets accountlines.date to current date (26.05.00,25.11.04)
