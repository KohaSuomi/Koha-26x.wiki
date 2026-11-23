## Uudet käyttäjäoikeudet

[Tiketissä #137](https://github.com/KohaSuomi/Koha-26x/issues/137) on tutkittu, miten käyttäjäoikeudet asetetaan päivityksessä.

### manage_file_transports

Sallii käyttäjälle pääsyn Ylläpito-sivulla Tiedostonsiirrot-sivulle, jossa voi hallinnoida keskitetysti FTP- ja SFTP-palvelinyhteyksiä, jolloin tietoja ei tarvitse syöttää useaan kertaan järjestelmän eri osiin. Keskitetyn konfiguraation avulla palvelinten kirjautumistiedot voidaan määrittää kertalleen, minkä jälkeen niitä voidaan hyödyntää useissa Kohan eri toiminnoissa, kuten EDIFACT-tilauksissa.

Oikeutta ei aseteta automaattisesti kenellekään.

### view_checkout_history

Sallii käyttäjälle asiakkaiden lainahistorian katselun. [Toiminnon esittely](https://github.com/KohaSuomi/Koha-26x/wiki/Uutta-versiossa-26.xx#uusi-k%C3%A4ytt%C3%A4j%C3%A4oikeus-joka-sallii-asiakkaan-lainahistorian-katselun)

Jos käytössä on intranetreadinghistory-järjestelmäasetus, lisätään oikeus niille käyttäjille, joilla on edit_borrowers-käyttäjäoikeus. Meillä ei ole kimpoissa käytössä kyseinen järjestelmäasetus, joten oikeus ei tule automaattisesti käyttöön kenellekään.

### view_holds_history

Sallii käyttäjälle asiakkaiden varaushistorian katselun. [Toiminnon esittely](https://github.com/KohaSuomi/Koha-26x/wiki/Uutta-versiossa-26.xx#uusi-k%C3%A4ytt%C3%A4j%C3%A4oikeus-joka-sallii-asiakkaan-varaushistorian-katselun)

Jos käytössä on IntranetReadingHistoryHolds-järjestelmäasetus, lisätään oikeus niille käyttäjille, joilla on edit_borrowers-käyttäjäoikeus. Meillä ei ole kimpoissa käytössä kyseinen järjestelmäasetus, joten oikeus ei tule automaattisesti käyttöön kenellekään.

### alter_hold_targets

Sallii käyttäjän siirtää varauksia tietueelta toiseen. [Toiminnon esittely](https://github.com/KohaSuomi/Koha-26x/wiki/Uutta-versiossa-26.xx#varausten-siirto-tietueesta-tai-niteest%C3%A4-toiseen)

Oikeutta ei aseteta automaattisesti kenellekään.

### records_restore

Sallii käyttäjän käyttää poistettujen tietueiden ja niteiden palautustyökalua. [Toiminnon esittely](https://github.com/KohaSuomi/Koha-26x/wiki/Uutta-versiossa-26.xx#poistettujen-tietueiden-palautusty%C3%B6kalu)

Oikeutta ei aseteta automaattisesti kenellekään.

## Muuttuneet käyttäjäoikeudet

### send_messages_to_borrowers 

Oikeus on jaettu kahdeksi:
* send_messages_to_borrowers_email - sallii sähköpostiviestien lähettämisen asiakkaille Viesti asiakkaalle -toiminnolla.
  * Asetetaan automaattisesti kaikille, joilla on ollut send_messages_to_borrowers-oikeus
* send_messages_to_borrowers_sms - sallii tekstiviestien lähettämisen asiakkaille Viesti asiakkaalle -toiminnolla.
  * Oikeutta ei aseteta automaattisesti kenellekään.

### delete_reports

Oikeus on jaettu kahdeksi:
* delete_all_reports - sallii käyttäjän poistaa minkä tahansa raportin
  * Asetetaan automaattisesti kaikille, joilla on ollut delete_reports-oikeus
* delete_own_reports - sallii käyttäjän poistaa itse lisäämänsä raportin
  * Oikeutta ei aseteta automaattisesti kenellekään.