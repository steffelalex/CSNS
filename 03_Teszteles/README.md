# CSNS – Tesztelés és hibakeresés

Ez a mappa tartalmazza a CSNS vizsgaremek hálózati
és szerveroldali tesztjeit, az ellenőrzések eredményeit,
a képernyőképeket és a hibakeresési dokumentációkat.

## Hálózati tesztek

- IPv4 és IPv6 címzés ellenőrzése
- Telephelyek közötti kommunikáció
- Ping és Traceroute tesztek
- VLAN és Trunk ellenőrzése
- DHCP és DNS működése
- OSPF útválasztás
- NAT és PAT címfordítás
- IPsec VPN kapcsolat
- HSRP redundancia
- EtherChannel és STP működése
- Vezeték nélküli hálózat ellenőrzése

## Biztonsági tesztek

- Cisco ASA tűzfal
- ACL hozzáférési szabályok
- Port Security
- SSH távoli hozzáférés
- Jogosulatlan hozzáférések tiltása

## Szerveroldali tesztek

- Active Directory működése
- Tartományba léptetés
- Felhasználói jogosultságok
- Csoportházirendek (GPO)
- Fájl- és nyomtatómegosztás
- Webszerver elérhetősége
- Biztonsági mentés és visszaállítás

## Dokumentált teszteredmények

| Teszt | Eredmény |
|---|---|
| OSPF szomszédság | Sikeres |
| IPsec VPN | Sikeres |
| NAT és PAT | Sikeres |
| VLAN és Trunk | Sikeres |
| EtherChannel | Sikeres |
| SSH hozzáférés | Sikeres |
| HSRP LAN-kiesési próba | Sikeres |
| Port Security | Konfiguráció igazolva |

## Mappaszerkezet

| Mappa | Tartalom |
|---|---|
| Halozati_Tesztek | Cisco Packet Tracer tesztek |
| Szerver_Tesztek | Windows és Linux szervertesztek |
| Tesztkepek | Tesztelési képernyőképek |
| Jegyzokonyvek | Tesztelési dokumentációk |
| Hibakereses | Felmerült hibák és megoldásaik |

## Tesztelési módszertan

Minden teszt során rögzítjük az alábbi adatokat:

- Teszt megnevezése
- Teszt célja
- Alkalmazott parancsok
- Elvárt eredmény
- Tényleges eredmény
- Képernyőképes bizonyíték
- Esetleges hibák és javítások
