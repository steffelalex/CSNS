[README.md](https://github.com/user-attachments/files/36380681/README.md)
# CSNS – Csomag Szállító Network Service

A CSNS egy három telephelyen működő csomagszállító vállalat informatikai rendszerét modellező vizsgaremek. A budapesti központ, a vidéki depó és a csomagpont hálózatát Cisco Packet Tracerben építettük fel. Az ügyfeleknek szánt weboldalon egy küldemény útját lehet végigkövetni a feladástól az átvételig.

## A weboldal kipróbálása

Nyisd meg az `index.html` fájlt egy böngészőben, majd kattints a kereső alatti mintaszámok egyikére.

| Csomagszám | Mit mutat a nyomkövetés? |
| --- | --- |
| `CSNS-2026-0001` | A csomag úton van a vidéki depóba. |
| `CSNS-2026-0002` | A címzett átvette a csomagot. |
| `CSNS-2026-0003` | A csomag az automatában várja az átvételt. |

A demóban kiszámíthatod a szállítási díjat, kereshetsz átadópontot, és kipróbálhatod a csomagautomatát. A **Depók üzemállapota** oldalon a telephelyek állapota látható. A weboldalt HTML, CSS és JavaScript használatával készítettük, és mintaadatokkal töltöttük fel.

## A hálózat felépítése

A csomagpont kétféle útvonalat használ. A központi szerverekkel titkosított IPsec-kapcsolaton kommunikál, a külső forgalmat pedig közvetlenül a szimulált internetszolgáltatóhoz (ISP) továbbítja.

```mermaid
flowchart TD
    ISP["Szimulált ISP"] --- ASA["Budapest · ASA tűzfal"]
    ASA --- R1["Budapest R1"]
    ASA --- R2["Budapest R2"]
    R1 --- R2
    R2 --- DEPO["Vidéki depó"]
    R2 ---|IPsec VPN| PONT["Csomagpont"]
    ISP ---|Külső forgalom| PONT
```

| Feladat | Megoldás |
| --- | --- |
| A helyi hálózatok elkülönítése | A központban a 10-es, 20-as, 30-as és 99-es VLAN-t használjuk. A switchek között 802.1Q trunk továbbítja a VLAN-ok forgalmát. |
| Telephelyek összekötése | Az útvonalakat a routerek OSPF-fel osztják meg. A soros kapcsolatokon PPP és CHAP gondoskodik a kapcsolat felépítéséről és a hitelesítésről. |
| Címzés és névfeloldás | A kliensek DHCP-vel kapják meg a hálózati beállításokat. A belső neveket a központi DNS-szerver oldja fel. |
| Tartalék kapcsolatok | A HSRP biztosítja a tartalék átjárót. A budapesti switchek két fizikai kapcsolatát LACP-vel egy EtherChannelbe fogtuk össze. |
| Hozzáférés szabályozása | Az ASA tűzfal és a hozzáférési listák (ACL-ek) szűrik a forgalmat. A budapesti routerek SSHv2-n csak a menedzsmenthálózatból érhetők el. |
| Külső elérés | A kliensek kimenő forgalmához PAT-ot, a webszerver külső eléréséhez statikus NAT-ot állítottunk be. |

## Mit ellenőriztünk a szimulációban?

- **Átjáróváltás.** Amikor lekapcsoltuk a Budapest R1 helyi hálózati interfészét, az R2 mind a négy HSRP-csoportban átvette az aktív szerepet. A próbában 28 pingből 27-re érkezett válasz.
- **Kapcsolatkiesés.** A két switch közötti egyik port letiltása után az EtherChannel a másik porton továbbította a forgalmat. A kliens mindkét központi szervert elérte.
- **Titkosított adatforgalom.** A csomagponti gépről mindkét központi szerver válaszolt a pingre. Az IPsec-számlálók mindkét irányban jelezték a forgalmat.

### A VPN ellenőrzése Packet Tracerben

1. Nyisd meg a projekt `.pkt` fájlját. A `Budapest_R2` routeren a `show crypto ipsec sa` paranccsal olvasd le az `encaps` és `decaps` számlálókat.
2. A `Csomagpont_PC1` gépen a **Desktop → Command Prompt** ablakban futtasd a `ping 192.168.1.10` parancsot. Ezzel forgalmat indítasz a központi DNS-szerver felé.
3. A routeren ismételd meg a `show crypto ipsec sa` parancsot. Ha a kérés és a válasz is az alagúton haladt át, mindkét számláló nő. A ping önmagában csak az elérhetőséget igazolja.

## Készítők

**Miskolci SZC Kandó Kálmán Informatikai Technikum · 13.C**  
Informatikai rendszer- és alkalmazás-üzemeltető technikus

- Steffel Alexander Daniel – csapatvezető
- Csontos Dominik
- Nagy Richárd
