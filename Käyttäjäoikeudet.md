## Uudet käyttäjäoikeudet

### manage_file_transports

Sallii käyttäjälle pääsyn Ylläpito-sivulla Tiedostonsiirrot-sivulle, jossa voi hallinnoida keskitetysti FTP- ja SFTP-palvelinyhteyksiä, jolloin tietoja ei tarvitse syöttää useaan kertaan järjestelmän eri osiin. Keskitetyn konfiguraation avulla palvelinten kirjautumistiedot voidaan määrittää kertalleen, minkä jälkeen niitä voidaan hyödyntää useissa Kohan eri toiminnoissa, kuten EDIFACT-tilauksissa.

### view_checkout_history

Sallii käyttäjälle asiakkaiden lainahistorian katselun. [Toiminnon esittely](https://github.com/KohaSuomi/Koha-26x/wiki/Uutta-versiossa-26.xx#uusi-k%C3%A4ytt%C3%A4j%C3%A4oikeus-joka-sallii-asiakkaan-lainahistorian-katselun)

### view_holds_history

Sallii käyttäjälle asiakkaiden varaushistorian katselun. [Toiminnon esittely](https://github.com/KohaSuomi/Koha-26x/wiki/Uutta-versiossa-26.xx#uusi-k%C3%A4ytt%C3%A4j%C3%A4oikeus-joka-sallii-asiakkaan-varaushistorian-katselun)

### alter_hold_targets

Sallii käyttäjän siirtää varauksia tietueelta toiseen. [Toiminnon esittely](https://github.com/KohaSuomi/Koha-26x/wiki/Uutta-versiossa-26.xx#varausten-siirto-tietueesta-tai-niteest%C3%A4-toiseen)

### records_restore

Sallii käyttäjän käyttää poistettujen tietueiden ja niteiden palautustyökalua. [Toiminnon esittely](https://github.com/KohaSuomi/Koha-26x/wiki/Uutta-versiossa-26.xx#poistettujen-tietueiden-palautusty%C3%B6kalu)

## Muuttuneet käyttäjäoikeudet

### send_messages_to_borrowers 

Oikeus on jaettu kahdeksi:
* send_messages_to_borrowers_email - sallii sähköpostiviestien lähettämisen asiakkaille Viesti asiakkaalle -toiminnolla.
* send_messages_to_borrowers_sms - sallii tekstiviestien lähettämisen asiakkaille Viesti asiakkaalle -toiminnolla.

### delete_reports

Oikeus on jaettu kahdeksi:
* delete_all_reports - sallii käyttäjän poistaa minkä tahansa raportin
* delete_own_reports - sallii käyttäjän poistaa itse lisäämänsä raportin


