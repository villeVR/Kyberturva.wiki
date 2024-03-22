Welcome to the Kyberturva wiki!
VMware NAT-verkossa on valmiina TCP/IP-verkko ydinpalvelut. Koulun koneissa verkko on seuraavanlainen.
VMware NAT network contains TCP/IP core services. Classroom computers has a following structure:
![Vmvare verkko](https://github.com/villeVR/Kyberturva/assets/163511341/3ab55683-966e-48e7-a091-a22c98e61901)

 
## DNS-palvelimet
DNS-palvemien tehtävä on kertoa, mistä IP-osoitteesta palvelin löytyy. Esimerkiski jos käyttäjä kirjoittaa selaimen osoiteriville **www.raseko.fi**, selain ottaa yhteyden tietokoneen asetuksiin määriteltyyn DNS-palvelimeen ja kysyy siltä, mikä IP-osoite [www.raseko.fi-koneelle](https://www.raseko.fi-koneelle/) on. Jos oman koneen asetuksissa määritelty DNS-palvelin ei tiedä vastausta, se välittää kysymyksen eteenpäin seuraavalle DNS-palvelimelle. Oletuksena DNS-palvelimena on VMwaren DNS-palvelin. Se välittää kysymyksen edelleen luokan DNS-palvelimille. Jos ne eivät osaa vastata kysymys menee Rasekon Internet-operaattorin DNS-palvelimelle.

## DNS Servers
The main purpose of the DNS Server is to tell what's computers IP-address when a user knows its name. Eg. if user enters **www.raseko.fi** to his browser address bar, his computer contacts a DNS Server. The address of the DNS Server can be found in computers network settings. If users own organizational DNS Server can't give the answer, the question will be forwarded to a next level DNS Server. In our case the first DNS will be VMWare's internal DNS Server. If it can't resolve the IP, it will forward question to class rooms DNS servers. If those servers can't find the address it will be forwarded to Raseko's Internet Providers DNS Servers.
 
Kun rakennetaan Windows-toimialue (domain) ensin asennetaan hakemistopalvelin (Active Directory), jonka asennuksen yhteydessä luodaan toimialueen DNS-palvelin. Kaikissa toimialueissa liitettävissä koneissa ensisijaisena DNS-palvelimena pitää olla tämän palvelimen IP-osoite. Esimerkiksi `192.168.196.10` . Jotta AD:n DNS-palvelin löytäisi luokan DNS-palvelimet, sen asetuksiin on määriteltävä **forward**-palvelimiksi luokan DNS-palvelimet `10.66.0.2` ja `10.66.0.3` . Forwarder-palvelimeksi voi tarvittaessa myös määritellä VMWaren DNS-palvelimen `192.168.196.2` , koska siitä on forward-määritys luokan palvelimiin.

When you create a Windows Domain, you'll install Directory Servers first. Installation consists a Domain Controller and a Domain Name Server where Domain information like computer and user accounts can be found. After installation you must add class room DNS Servers `10.66.0.2` and `10.66.0.3` as forwarders to the configuration of AD integrated DNS Servers. You can also use VMWares DNS Server as a forwarder if you don't know the real forwarder address. 
 
## DHCP-palvelin
VMwaren Nat-verkossa on DHCP-palvelin (Dynamic Host Configuration Protocol). Sen tehtävänä on antaa koneille niiden tarvitsemat IP-asetukset.

The purpose of DHCP Server is to provide IP settings to computers in the local area network (LAN)
 
* IP-osoite (IP Address)
* Verkkopeite (Network mask)
* Reitittimen (default gateway) IP-osoite (Next hop routers IP address)
* DNS-palvelimen IP-osoite (IP address of organization's DNS Servers)
 
Valitettavasti VMwaren DHCP ei osaa antaa AD-palvelimeen intergroidun DNS-palvelimen IP-osoitetta. Siksi toimialueeseen liitettävien tietokoneiden on käytettävä kiinteitä IP-asetuksia, Esimerkin **CyberWs1**-koneen asetuksiksi määritellään:

:warning: VMWare doesn't give AD integrated DNS address, but its own DNS address. When using VMWare disable VMWare's DHCP and build your own DHC. In our case we will install it to 2nd AD computer. In testing environments you can use manual IP settings in all computers as follows. 
 
* IP-osoite: 192.168.196.30 (jokin käyttämätön osoite jonka viimeinen numero on alle 128)
* Verkkobittien määrä: 24 (Number of network bits)
* Reitittimen osoite: `192.168.196.2` (VMWaren Gateway)
* Ensisijainen DNS-palvelin (Preferred DNS): `192.168.196.10` (AD1)
 
## Reititin
Reitittimen tehtävä on mahdollistaa verkkojen välinen tietoliikenne. VMWare Gateway `192.168.196.2` yhdistää virtuaalinen verkon `192.168.196.0/24` luokan verkkoon. Luokan verkossa oleva reititin taas muodostaa yhteyden Internet-operaattorin verkkoon ja operaattorin muut reittimet lopulta internetiin.

Router operates between networks. VMWare's Gateway `192.168.196.2` connects the virtual network to class rooms physical network. Router in class rooms network connects to operator network and other routers ultimately to the internet. 
 
## NAT-prosessi
Reittimeen on intergroitu NAT-palvelu (Network Address Translation), joka muuttaa VMWare-verkon käyttämät IP-osoittee oikeian koneen käyttämäksi IP-osoitteeksi.

NAT (Network Address Translation) process converts private IP addresses used in VMWare's internal network to addresses used in the physical network. To be precise the NAT in VMWare is NAPT process (Network Address and Port Translation) or sometimes simply called PAT (Port Address Translation) which translates virtual machines IP addresses to real computer (ie. VMWare Host) IP address and varying the port number so that many VMWare quests can use the same IP when connecting to the internet.
