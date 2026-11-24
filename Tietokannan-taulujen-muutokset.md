## statistics-tauluun uusia arvoja

statistics-tauluun on lisätty tietoja kaukolainoihin liittyen: 
* uusi sarake illrequest_id ja type-sarakkeeseen 
* kaksi uutta arvoa illreq_created (kaukolainapyyntö luotu) ja illreq_comp (kaukolainapyyntö merkitty valmiiksi).

## pseudonymized_borrower_attributes-taulun nimi vaihdettu

Taulu on nimetty uudelleen pseudonymized_metadata_values-tauluksi.

## Uudet taulut

### file_transports

[Liittyy FTP- ja SFTP-palvelinten ylläpitoliittymään](https://github.com/KohaSuomi/Koha-26x/wiki/Uutta-versiossa-26.xx#ftp--ja-sftp-palvelinten-yll%C3%A4pitoliittym%C3%A4)

### hold_groups ja hold_groups_target_holds

Liittyy [varausryhmät-toimintoon](https://github.com/KohaSuomi/Koha-26x/wiki/Uutta-versiossa-26.xx#varausryhm%C3%A4t-tai-rinnakkaisvaraukset).

### iso18626_messages, iso18626_requesting_agencies ja iso18626_requests

Liittyy [Kaukolaina-moduuliin muutokseen](https://github.com/KohaSuomi/Koha-26x/wiki/Uutta-versiossa-26.xx#kaukolainoihin-tuki-my%C3%B6s-antolainaukselle-ja-iso-18626--standardille), jossa on lisätty tuki antolainaukselle ja iso18626-standardille.

### library_float_limits

Liittyy [toimintoon](https://github.com/KohaSuomi/Koha-26x/wiki/Uutta-versiossa-26.xx#mahdollisuus-rajoittaa-nidetyypin-mukaan-kuinka-monta-nidett%C3%A4-voi-kellua-kirjastossa), jossa voi määrittää, kuinka monta nidetyypin nidettä voi kellua tietyssä kirjastossa

### SIP-ylläpito

sip_account_custom_item_fields, sip_account_custom_patron_fields, sip_account_item_fields, sip_account_patron_attributes, sip_account_screen_msg_regexs, sip_account_sort_bin_mappings, sip_account_system_preference_overrides, sip_accounts, sip_institutions, sip_system_preference_overrides

Taulut liittyvät uuteen [SIP2-tunnusten ylläpitomoduuliin](https://github.com/KohaSuomi/Koha-26x/wiki/Uutta-versiossa-26.xx#sip2).

### z3950servers_branches

Liittyy toimintoon, jossa voidaan rajata [Z39.50-hakukohteita](https://github.com/KohaSuomi/Koha-26x/wiki/Uutta-versiossa-26.xx#z3950-hakukohteiden-rajaus-tietyille-kirjastoille-mahdolliseksi) tietyille kirjastoille.