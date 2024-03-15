Welcome to the Kyberturva wiki!
Vmvare NAT-verkossa on valmiina TCP/IP-verkko ydinpalvelut. Koulun koneissa verkko on seuraavanlainen.
![Vmvare verkko drawio](https://github.com/HeikkiMaki/Kyberturva/assets/162703233/bb171b38-c730-40b7-a03d-2f8fd00bfeb4)
 
 
## DNS-palvelimet
DNS-palvemien tehtävä on kertoa, mistä IP-osoitteesta palvelin löytyy. Esimerkiski jos käyttäjä kirjoittaa selaimen osoiteriville **www.raseko.fi**, selain ottaa yhteyden tietokoneen asetuksiin määriteltyyn DNS-palvelimeen ja kysyy siltä, mikä IP-osoite [www.raseko.fi-koneelle](https://www.raseko.fi-koneelle/) on. Jos oman koneen asetuksissa määritelty DNS-palvelin ei tiedä vastausta, se välittää kysymyksen eteenpäin seuraavalle DNS-palvelimelle. Oletuksena DNS-palvelimena on VMwaren DNS-palvelin. Se välittää kysymyksen edelleen luokan DNS-palvelimille. Jos ne eivät osaa vastata kysymys menee Rasekon Internet-operaattorin DNS-palvelimelle.
 
Kun rakennetaan Windows-toimialue (domain) ensin asennetaan hakemistopalvelin (Active Directory), jonka asennuksen yhteydessä luodaan toimialueen DNS-palvelin. Kaikissa toimialueissa liitettävissä koneissa ensisijaisena DNS-palvelimena pitää olla tämän palvelimen IP-osoite. Esimerkiksi `192.168.196.10` . Jotta AD:n DNS-palvelin löytäisi luokan DNS-palvelimet, sen asetuksiin on määriteltävä **forward**-palvelimiksi luokan DNS-palvelimet `10.66.0.2` ja `10.66.0.3` . Forwarder-palvelimeksi voi tarvittaessa myös määritellä VMWaren DNS-palvelimen `192.168.196.2` , koska siitä on forward-määritys luokan palvelimiin.
 
## DHCP-palvelin
VMWaren Nat-verkossa on DHCP-palvelin (Dynamic Host Configuration Protocol). Sen tehtävänä on antaa koneille niiden tarvitsemat IP-asetukset.
 
* IP-osoite
* Verkkopeite
* Reitittimen (default gateway) IP-osoite
* DNS-palvelimen IP-osoite
 
Valitettavasti VMWaren DHCP ei osaa antaa AD-palvelimeen intergroidun DNS-palvelimen IP-osoitetta. Siksi toimialueeseen liitettävien tietokoneiden on käytettävä kiinteitä IP-asetuksia, Esimerkin **CyberWs1**-koneen asetuksiksi määritellään:
 
* IP-osoite: 192.168.196.30 (jokin käyttämätön osoite jonka viimeinen numero on alle 128)
* Verkkobittien määrä: 24
* Reitittimen osoite: `192.168.196.2` (VMWaren Gateway)
* Ensisijainen DNS-palvelin: `192.168.196.10` (AD-koneen IP-osoite)
 
## Reititin
Reitittimen tehtävä on mahdollistaa verkkojen välinen tietoliikenne. VMWare Gateway `192.168.196.2` yhdistää virtuaalinen verkon `192.168.196.0/24` luokan verkkoon. Luokan verkossa oleva reititin taas muodostaa yhteyden Internet-operaattorin verkkoon ja operaattorin muut reittimet lopulta internetiin.
 
## NAT-prosessi
Reittimeen on intergroitu NAT-palvelu (Network Address Translation), joka muuttaa VMWare-verkon käyttämät IP-osoittee oikeian koneen käyttämäksi IP-osoitteeksi.
