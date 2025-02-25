Welcome to the Webpalvelut wiki!
# Sähköinen asiointipalvelu
Yritys myy ja markkinoi sähköisiä paikkatietopalveluita. Niitä tuotetaan useilla eri tekniikoilla. Yhteistä niille on se, että asiakas käyttää niitä selaimen avulla. Palveluihin päästään yrityksen web-sivustolta. Palveluita tuottavat palvelimet halutaan suojata suoralta käytöltä. Asiakkaat eivät koskaan pääse niihin internetistä käsin. Liikenne sallitaan ainoastaan edustapalvelimena toimivalle **NGINX**-web-palvelimelle

## NGINX-palvelin
Palvelin luodaan **HyperV**-virtuaalikoneelle, jonka käyttöjärjestelmäna on **Debian 12**.

Virtuaalikoneen asetusten yhteenveto;
```
Name: DebianNGINX
Generation: Generation 2
Memory: 4096 MB
Network: Default Switch
Hard Disk: D:\DebianNGINX\Virtual Hard Disks\DebianNGINX.vhdx (VHDX, dynamically expanding)
Operating System: Will be installed from M:\lnx\Debian\debian-12.9.0-amd64-netinst.iso
```
Koneelle määriteltiin kiinteä IP-osoite`192.168.222.70/24`. Muut asetukset ilmenevät seuraavasta taulukosta:

| Asetus | Arvo |
|---|---|
Reititin | 192.168.222.1
DNS-palvelin 1 | 10.66.0.2
DNS-palvelin 2 | 10.66.0.3
konenimi(host) | webdeb
Verkko (network) | spatial.intra
pääkäyttäjän salasana | Q2werty
ensimmäinen käyttäjä | user
ensimmäisen käyttäjän salasana | Q2werty

Koneen palveluihin lisättiin **SSH**-palvelin. Muutoin asennus tehtiin oletusasetuksin.

Koneen asennuksen jälkeen lisättiin ensimmäinen käyttäjä sudoers-ryhmään:

```shell
su -
adduser user sudo

```
Lisäyksen voi tehdä Debian 12 versiossa useilla eri tavoilla ks. https://itslinuxguide.com/add-users-sudoers-file-debian/

### NGINX-palvelun asennus

Web-palvelu asennetaan seuraavia komentoja käyttämällä
```shell
apt update
apt install nginx
systemctl enable nginx

```
Viimeinen komento tekee web-palvelimesta automaattisesti käynnistyvän. `systemctl`-komennoilla käynnistetään ja sammutetaan palveluita:

* `systemctl status nginx` näyttää palvelimen tilan ja sen käyttäät resurssit
* `systemctl status stop nginx` pysäyttää palvelimen
* `systemctl start nginx` käynnistää palvelimen
* `systemctl restart nginx` käynnistää palvelimen uudelleen. Käytetään päivitysten yhteydessä.

### Webmin-hallinta
Sivujen päivittämistä ja tiedostejen siirtoa helpottamaan asennettiin **Webmin**-sovellus:

```shell
apt install curl
curl -o setup-repos.sh https://raw.githubusercontent.com/webmin/webmin/master/setup-repos.sh
sh setup-repos.sh tai bash setup-repos.sh
apt update
apt install webmin --install-recommends -y
systemctl enable webmin
systemctl start webmin
systemctl status webmin
```
Webmin-palveluun päästään todellisen koneen selaimella osoitteessa http://192.168.222.70:10000. Palveluun voi kirjautua pääkäyttötunnuksella root. Työkalun avulla voidaan suorittaa palvelimen pääkäyttöön liittyvät tehtävät graafisesta käyttöliittymästä käsin. Web-sivujen päivitykseen voidaan käyttää ohjelman Tools-ryhmästä löytyvää File Manager-työkalua. NGINX-palvelimen sivut sijaitsevat hakemistossa var/www/html. Alkuperäisen index.nginx-debian.html-tiedoston voi nimetä uudelleen esim. old.index.nginx-debian.html, jolloin sitä ei enää käsitellä aloitussivuna. Tämän jälkeen kansioon tuodaan uusi aloitussivu index.html ja kansio assets, jossa on mm. sivuston kuvat. Lataus tehdään File-alasvetovalikon toiminnolla Upload. Kansioiden latauksessa on rastitettava valintaruutu Directory Upload

![image](https://github.com/user-attachments/assets/5985c129-bd3b-45a3-9741-99ae8830ede8)

# Ylläpitäjän tiedostojen siirto
Ylläpitäjä ei yleensä ole IT-ammattilainen, jolloin Webmin saattaa olla liian monimutkainen sovellus. Sivujen siirota varten asennettiin SFTP-palvelin.

Suojattu (FTP-siirto File Transfer Protocol) SFTP edellyttää SSH-palvelun asentamisen. Se on asennettu koneeseen perusasennuksen yhteydessä. Jos asennus puuttuu, katso https://www.linuxtechi.com/setup-sftp-server-on-debian/ . Asennuksen voi varmistaa komennolla `systemctl status sshd`

** FTP-ryhmä ja käyttäjätunnus
FTP-palvelimen käyttöoikeiksien määrittely helpottuu, kun ne annetaan ryhmälle. Ryhmän voi luoda esim. seuraavasti: `groupadd contentcreators`.

Seuraavaksi luodaan käyttäjätunnus ja liitetään se tähän ryhmään. Tyypillisesti käyttäjä ainoastaan siirtää tiedostoja omalta työasemaltaan palvelimelle, jolloin hänelle luodaan tunnus, jolla ei voi kirjautua suoraan palvelimelle:

`useradd -m -G contentcreators -s /usr/sbin/nologin creator1`. Seuraavaksi määritellään salasana ko. käyttäjälle komennolla `passwd creator1` ja annetaan salasanaksi Q2werty.

Seuraavaksi muokataan asetustiedosto komennolla `nano /etc/ssh/sshd_config`. Tiedostoon tehdään seuraavat lisäykset:

```shell
# Allow client to pass locale environment variables
AcceptEnv LANG LC_*

# override default of no subsystems
# Subsystem     sftp    /usr/lib/openssh/sftp-server
Subsystem sftp internal-sftp
# Example of overriding settings on a per-user basis
#Match User anoncvs
#       X11Forwarding no
#       AllowTcpForwarding no
#       PermitTTY no
#       ForceCommand cvs server
# Add group contentcreators to settings
Match Group contentcreators

# Restrict commands to stp only
ForceCommand internal-sftp
```

# PostgreSQL
Web-palvelimen taustapalveluiden tuottamiseen tarvitaan tietokantapalvelin. **PostSQL** ja sen **PostGIS**-laajennus ovat useimpien paikkatietoja tarjoavien sovellusten taustalla.PostSQL-palvelimen voi asentaa Webmin-hallintasovelluksen avulla. Ainoastaan pääkäyttäjän salasana pitää määritellä erikseen joko komentoriviltä tai Usermin-työkalulla.

Palvelimen asennus käynnistetään avaamalla `Un-used Modules` ja valitsemalla sieltä PostgreSQL Server. Asennuksen jälkeen lisätään vielä mahdolliset puuttuvat `Perl`-moduulit, jos asennus ilmoittaa niiden puuttuvan.  Ilmoitus on painike, joka suorittaa niiden asennuksen.

Tämän jälkeen annetaan pääkäyttötunnukselle `postgres` salasanaksi esim. `Q2werty` ja tallennetaan käyttäjätiedot. Ulkopuoliset yhteydet sallitaan `Allowed Host`-painikkeella lisäämällä verkko 172.24.96.10/24 sallittujen koneiden listaan. Kaikki käyttätäjät pääsevät näistä osoitteista kaikkiin tietokantoihin ja salasanat kirjoitetaan MD5-algoritmilla (Message Digest version5). Tämä luo rivin `host all all 172.24.96.10/24 md5 `tiedostoon` `pg_hba.conf`