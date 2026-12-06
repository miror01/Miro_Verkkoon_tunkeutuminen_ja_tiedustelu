## x) Luntti.

### Perusteet verkoista

TCP/IP-mallissa on neljä kerrosta, ne ovat:
* Application layer / Sovelluskerros: HTTPS, DNS, SSH
* Transport layer / Kuljetuskerros: TCP, UDP
* Internet layer / Verkkokerros: IP, ICMP
* Link layer / Linkkikerros: ARP


TCP-yhteys muodostetaan yleensä kolmessa vaiheessa:

* SYN – asiakas pyytää yhteyttä.
* SYN-ACK – palvelin vastaa pyyntöön.
* ACK – asiakas vahvistaa yhteyden.


### Verkkoliitännät.

Tarkoittaa verkkoliitäntää jonka kautta liikenne kulkee. Se voi olla virtuaalinen tai fyysinen ja verkkoliitäntöjen nimet kertoo usein verkkoliitännän tyypistä. Kaikissa koneissa on esimerkiksi lo, eli loopback liitäntä, jolla localhost-yhteys muodostetaan.

Muita etuliitteitä ovat muun muassa 
* en, eli Ethernet-yhteys
* wl, joka tarkoittaa WLAN:ia.
* lo, eli loopback

Esimerkkejä tällaisista verkkoliitäntöjen nimistä ovat wlp4s0, ja enp1s0.

Verkkoliitäntöjen tarkasteluun voidaan käyttää komentoja kuten `ip a`. `ip r` näyttää reititystaulun sekä oletusyhdyskäytävän.

Muita hyödyllisiä komentoja:
* ping (osoite): Testaa verkkoyhteyttää osoitteeseen
* hostname -I: Näyttää koneen ip-osoitteet
* ip neigh: Näyttää lähiverkon laitteiden IP- sekä MAC-osoitteita


### Wireshark.

Wireshark on verkkoliikenteen analysointia ja kaappaamista varten luotu pakettianalysaattori. Se toimii suodattimien avulla ja tärkeimmät niistä ovat:

```text
ip.addr == 192.168.1.10  # Tietyn IP-osoitteen liikenteen analysointi
tcp                      # TCP-liikenne
udp                      # UDP-liikenne
dns                      # DNS-paketit
http                     # HTTP-liikenne
tls                      # Salattu TLS-liikenne
tcp.port == 443          # Tietyn portin tarkastelu 
arp                      # ARP-paketit
icmp                     # ICMP-liikenne kuten ping
tls.handshake.extensions_server_name  # TLS-yhteyden palvelinnimi
```

Se asennetaan ja käynnistetään komennoilla `sudo apt install wireshark`, ja käynnistetään komennolla `wireshark`.

### Radiosignaalien tutkiminen

SDR tarkoittaa Software Defined Radio:ta, eli ohjelmistopohjaista radiota. Sitä voidaan käyttää langattomien signaalien vastaanottamiseen, tallentamiseen, ja analysointiin.

Kurssilla olemme käyttäneet tähän sovellusta `rtl_433`, joka toimii komennolla `rtl_433 -r tiedosto.cs8`.

Tärkeintä radiosignaalien tutkimisessa on muun muassa:
* Taajuus, eli kuinka monta kertaa signaali värähtelee sekunnissa
* Modulaatio, eli tapa jolla tietoa siirretään signaaleissa



### RFID ja NFC.

NFC on langaton tiedonsiirtotekniikka lyhyelle kantamalle. Sitä käytetään muun muassa lähimaksuissa ja se käyttää tiedosniirtoon APDU-viestejä.

APDU, eli **Application Protocol Data Unit**, on viestiformaatti, joka tarkoittaa komentoja ja vastauksia, joita muun muassa älypuhelimet ja kortit käyttävät kommunikoidakseen keskenään.

NFC-tekniikan kommunikaatiossa on aina kaksi puolta, aloitteentekijä ja kohde, vaikkapa puhelin ja kortti. Tekniikka perustuu yksinkertaiseen pyyntöön/komentoon ja vastaukseen, jota voi verrata esimerkiksi HTTP-protokollan pyyntö/vastaus-formaattiin. Puhelin lähettää vaikkapa kortille APDU-komennon, jonka kortti käsittelee, ja palauttaa puhelimelle sitten APDU-vastauksen.

Komentojen rakenne perustuu kenttiin. Neljä ensimmäistä kenttää listasta, eli CLA, INS, P1, ja P2 muodostaa headerin, joka on pakollinen jokaiseen APDU-komentoon. Loput kolme eli Lc, Data, ja Le taas muodostavat bodyn, ja ovat valinnaisia, riippuen komennosta.

| Kenttä | Käyttötarkoitus |
|---|---|
| CLA | Kertoo komentoluokan |
| INS | Kertoo suoritettavan komennon |
| P1 | Komennon ensimmäinen parametri |
| P2 | Komennon toinen parametri |
| Lc | Kertoo lähetettävän datan pituuden |
| Data | Lähetettävä tieto |
| Le | Kertoo kuinka paljon vastausdataa odotetaan |


## a) Analysoi signaali.

Etsin ja latasin rtl_433 github repositoriosta BurnhardBBQ-radiosignaalitallenteen nimeltä `g001_433.92M_250k.cu8`. Siirryin Kalissa Downloads-hakemistoon ja avasin signaalin analysoinnin komennolla `rtl_433 g001_433.92M_250k.cu8`.

<img width="761" height="407" alt="h7" src="https://github.com/user-attachments/assets/9270e767-b7b9-4f62-a00c-1a6b64840786" />


## Lähteet.

Verkkoon tunkeutuminen ja tiedustelu- kurssimateriaalit.

rtl_433 tests. https://github.com/merbanan/rtl_433_tests/tree/master/tests.



