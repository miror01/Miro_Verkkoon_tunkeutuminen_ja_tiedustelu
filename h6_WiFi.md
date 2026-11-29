## a) WiFiChallenge Lab.

Avasin ensimmäisenä [WiFiChallenge-ympäristön](https://lab.wifichallenge.com/challenges?) ja tutustuin tehtäviin sekä readme:hen. Latasin WiFiChallengen Virtuaalikoneen ja toin sen VirtualBoxiin **File -> Import appliance**-toiminnon kautta ja käynnistin sen. Ekana täytyi vaihtaa näppäimistöasetukset Suomeksi komennolla `setxbkmap fi`, ja sitten aloin tekemään tehtäviä, joihin käytin tarvittaessa myös olemassa olevia ohjeita.

### 00. What is the contents of the file /root/flag.txt on the VM?

Tehtävässä pyydettiin `/root/flag.txt` sisältöä, joten kokeilin ekana komentoa `cat /root/flag.txt`. Lippu paljastui heti, se oli: `flag{2162ae75cdefc5f731dfed4efa8b92743d1fb556}`

<img width="701" height="386" alt="h6_0" src="https://github.com/user-attachments/assets/1390e9f5-0726-436a-af67-6509e12df665" />

### 01. What is the channel that the wifi-global Access Point is currently using?

Ajoin ekana ohjeiden mukaan komennon `sudo airmon-ng start wlan0`. Se käynnistää verkon monitoroinnin, kuten luentomateriaaleissa ohjeistetaankin.

Seuraavaksi skannasin verkot komennolla `sudo airodump-ng wlan0mon --manufacturer --wps --band abg`, josta löysin kohdan `wifi-global`, ja näin että se käyttää kanavaa 44.

<img width="890" height="419" alt="h6_1" src="https://github.com/user-attachments/assets/c2111774-3ca8-4e50-bbcf-45430f8d7250" />

44 toimi lippuna ja tehtävä on suoritettu.

<img width="495" height="755" alt="image" src="https://github.com/user-attachments/assets/6529f33c-e24b-463d-b038-57e24e65f2bb" />

### 02. What is the MAC of the wifi-IT client?

Huomasin aiemmasta kuvasta näkyvästä skannauksesta löytyvän verkon "wifi-IT", ja sen sijaitsevan kanavalla 11, joten ajoin komennon `sudo airodump-ng wlan0mon --manufacturer --wps -c11`. `-c11` tarkentaa haun pelkästään kanavalle 11.

<img width="897" height="392" alt="h6-2" src="https://github.com/user-attachments/assets/3d4ee2a9-19ee-4941-9251-46a8c0612403" />

wifi-IT-verkon tukiaseman MAC-osoitetta vertailemalla alhaalla löytyviin riveihin, löytyi wifi-IT-verkkoon yhteydessä olevan asiakaslaitteen MAC-osoite. Lippu oli siis `10:F9:6F:AC:53:52`.

<img width="497" height="832" alt="image" src="https://github.com/user-attachments/assets/c08f8e49-3731-4e74-a151-f42a12d50b5e" />

### 03. What is the probe of 78:C1:A7:BF:72:46?

Löysin syöttämällä aiemman komennon `sudo airodump-ng wlan0mon --manufacturer --wps --band abg` uudestaan, listasta asiakaslaitteen, jonka MAC-osoite on sama kuin tehtävänannossa. sen "Probe"-tunnus oli `wifi-offices,Jason`. 

<img width="699" height="284" alt="h6_3" src="https://github.com/user-attachments/assets/59a0fdd4-2eaa-446a-aa30-04003d862c8e" />

Lippu oli `wifi-offices`.

<img width="506" height="864" alt="image" src="https://github.com/user-attachments/assets/d931ce03-b7af-4da4-a8b9-ea04682c1b7c" />

Tässä kohtaa alkoi olla myöhä joten siirryin tehtävään B.


## b) Opitut ja yllättävät asiat.

Opin paljon uutta WiFi-liikenteen analysoimisesta. Kyseisen labran tyyliset tehtävät olivat minulle täysin uusia mutta kiinnostavia. Oli yllättävää, miten paljon tietoa voidaan kerätä täysin passiivisesti liittymättä itse verkkoihin, jos verkkokortti asetetaan monitor-tilaan. Pelkällä skannauksella selvittyi tukiasemien osoitteet, niiden käyttämät kanavat, salaustyypit, laitteiden valmistajat, sekä yhdistettyjen asiakaslaitteiden osoitteet. Probes-osiosta selvittyi myös verkkoja, joita asiakaslaitteet on etsineet, ja tarkemmalla kanavahaulla (tehtävissä parametri `-c`) pääsikin vielä tarkemmin tutkimaan niiden liikennettä.

Huomasin myös nopeasti lukemalla läpi muita tehtäviä, joita en ehtinyt nyt tällä kertaa tekemään, paljon brute-force tyylisiä salasanojen murtoja, kuten komento `aircrack-ng`, ja murtaminen vaikutti yllättävän yksinkertaiselta ohjeiden ja walkthrough:n perusteella.

## c) Suhtautumiseni WLAN:in turvallisuuteen.

Suhtautumiseni muuttui ainakin tietoisemmaksi ja varovaisemmaksi. En tiennyt, että tiettyjen asioiden selvittäminen verkoista voi olla noinkin helppoa. En kuitenkaan vielä huolestunut, koska reitittimien käyttämät oletussalasanat ovat monimutkaisia kirjain- sekä numeroyhdistelmiä joita ei sanalista-tyylisillä hyökkäyksillä pystytä selvittämään. Siinäkin tapauksessa, että joku pääsee käsiksi kotiverkkooni, HTTPS-sivustojen käyttämä TLS-salaus on vielä suojana liikkuvan datan sisällölle.

Julkisissa WiFi-verkoissa tosin pitäisin mielessä, että samat suojaukset eivät suojele käyttäjää niin kuin kotiverkoissa. Tietoja, kuten DNS-kyselyitä, voi näkyä muille verkkoa skannaaville käyttäjille ja tämä on hyvä pitää mielessä.

En huolestu kotiverkkoni turvallisuudesta, mutta tiedän ainakin paremmin, mitä tietoa minusta on saatavilla vaikkapa julkisissa WiFi-yhteyksissä. Kannattaa pitää tietoturva ajan tasalla ja varmistaa omien verkkojen turvallisuus.

## Lähteet.

Iso-Anttila, L. WIFI. Kurssin opintojakson esitysmateriaali. Haaga-Helia ammattikorkeakoulu. Luettu: 29.11.2026

WiFiChallenge Lab Challenges. Luettavissa: https://lab.wifichallenge.com/challenges?. Luettu 29.11.2026

Walkthrough WiFiChallenge Lab v2.0. Luettavissa: https://r4ulcl.com/posts/walkthrough-wifichallenge-lab-2.0/#00-what-is-the-contents-of-the-file-rootflagtxt-on-thevm


