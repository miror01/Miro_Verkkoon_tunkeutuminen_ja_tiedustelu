## x) Luntti

### Perusteet verkoista

TCP/IP-mallissa on neljä kerrosta, ne ovat:
* Application layer / Sovelluskerros: HTTPS, DNS, SSH
* Transport layer / Kuljetuskerros: TCP, UDP
* Internet layer / Verkkokerros: IP, ICMP
* Link layer / Linkkikerros: ARP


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
