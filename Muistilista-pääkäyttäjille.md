Muistettava tehdä versionvaihdon yhteydessä.

## Ennen versionvaihtoa

### Ota Finnasta pois päältä kirjautuminen

Ota kirjautuminen pois käytöstä Finnasta ennen h-hetkeä eli versionvaihdon aloitusta xxxx. Se onnistuu Finnan hallintaliittymässä "tunnistautuminen kirjastokortilla" -kohdasta. Rasti pois oman kimpan kohdalta.

Muista myös pyytää Finna-toimistoa estämään kirjautuminen finna.fi-näkymään samalle ajanjaksolle kuin mitä omassa näkymässä on kirjautuminen estetty.

### Nexteiltä tuotantoon kopioitavat tiedot

### Käy läpi IntranetUserCSS- ja IntranetUserJS-järjestelmäasetusten sisältö

IntranetUserCSS- ja IntranetUserJS-järjestelmäasetusten viimeisimmät ja testatut versiot löytyvät erillisiltä sivuilta tästä wikistä. Käy ne läpi ja poista tarvittaessa tarpeettomat ja päivitä muuttuneet rimpsut.

### Tarkista, että tietuenäyttöjen mukautukset toimivat

Tarkista, että tietuenäyttöjen mukautukset toimivat. Ne eivät ole siirtyneet tuotannoista nexteille, joten ne pitää lisätä nexteillä käsin joko tuotannosta kopioimalla tai [Tietunäyttöjen mukautukset](https://koha-suomi.fi/dokumentaatio/tietuenaytot/) -sivulta. Huomaa, että mukautuksia ei pystytä kopioimaan myöskään versionvaihdossa nextiltä tuotantoon koneellisesti eli jos teet niihin muutoksia, muista tehdä aikanaan samat muutokset myös tuotantoon.

## Versionvaihdon jälkeen

### Käy lisäämässä Lokien katselun taulukkoon oletuksena näkyville Erot-sarake

Versiossa 26.05 on lisätty Erot-sarakkeeseen tietoja varausten lisäksi myös asiakastietojen, kuvailutietueiden ja nidetietueiden muokkaukseen. Muuttuneet arvot näkyvät selkeästi taulukkona.

<img width="397" height="140" alt="Erot-sarakkeen sisältöä" src="https://github.com/user-attachments/assets/ff10fc31-518d-4379-b3fa-d96dde3809e0" />

Mene Työkalut -> Lokien katselu

1. Hae jotain lokitietoja esille, jolloin saat näkyville tulostaulukon
2. Valitse taulukon yläpuolelta Määrittele
3. Siirryt taulujen määritykseen oikean taulun kohdalle
4. Ota pois rasti kohdasta _diff_ ja tallenna (voit samalla halutessasi muuttaa muitakin taulun asetuksia ennen tallennusta)
5. Kirjaudu ulos ja mene uudelleen Lokien katselu -työkaluun (uloskirjautuminen tehdään, jotta sessiotiedot poistuvat ja otetaan käyttöön uudet asetukset)
6. Tarkista, että Erot-sarake on näkyvissä
