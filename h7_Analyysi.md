## x) Luntti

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


### Verkkoliitännät

Tarkoittaa verkkoliitäntää jonka kautta liikenne kulkee. Se voi olla virtuaalinen tai fyysinen ja verkkoliitäntöjen nimet kertoo usein verkkoliitännän tyypistä. Kaikissa koneissa on esimerkiksi lo, eli loopback liitäntä, jolla localhost-yhteys muodostetaan.

Muita etuliitteitä ovat muun muassa 
* en, eli Ethernet-yhteys
* wl, joka tarkoittaa WLAN:ia.
* lo, eli loopback

Esimerkkejä tällaisista verkkoliitäntöjen nimistä ovat wlp4s0, ja enp1s0.

Verkkoliitäntöjen tarkasteluun voidaan käyttää komentoja kuten `ip a`


### Wireshark

Wireshark on verkkoliikenteen analysointia ja kaappaamista varten luotu palvelu. Se toimii suodattimien avulla ja tärkeimmät niistä ovat:

```text
ip.addr == 192.168.1.10  # Tietyn IP-osoitteen liikenteen analysointi
tcp                      # TCP-liikenne
udp                      # UDP-liikenne
dns                      # DNS-paketit
http                     # HTTP-liikenne
tls                      # Salattu TLS-liikenne
tcp.port == 443          # Tietyn portin tarkastelu 
arp                      # ARP-paketit
```

### Radiosignaalien tutkiminen

SDR tarkoittaa Software Defined Radio:ta, eli ohjelmistopohjaista radiota. Sitä voidaan käyttää langattomien signaalien vastaanottamiseen, tallentamiseen, ja analysointiin.

Kurssilla olemme käyttäneet tähän sovellusta `rtl_433`, joka toimii komennolla rtl_433 *tiedosto*
