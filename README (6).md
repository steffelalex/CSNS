# CSNS · Szerverek

A budapesti szerverhálózat két fő feladatot lát el a CSNS tervében. A Windows Server a munkatársak bejelentkezését, a névfeloldást és a kliensgépek címkiosztását kezeli. A Linux-kiszolgálóra a weboldal kiszolgálását és az automatizált mentéseket terveztük. A virtuális gépek környezetét a Proxmox biztosítja.

## A szerverkörnyezet felépítése

| Mappa | Tervezett szerep | Hálózati adat |
| --- | --- | --- |
| [Windows Server](./Windows_Server/) | Active Directory, DNS, DHCP, csoportházirendek és megosztások | `192.168.1.10/27` |
| [Linux Server](./Linux_Server/) | HTTP/HTTPS, automatizált mentés és próba-visszaállítás | `192.168.1.11/27` |
| [Proxmox](./Proxmox/) | Virtuális gépek, hálózati csatolók és VM-mentések | A Windows VM tervbeli azonosítója `101` |

A szerverek tervezett hálózata a budapesti **VLAN 10**, a tartomány neve `csns.local`. A részletes [IP-címzési terv](../02_Packet_Tracer/IP_Cimzes/) az alhálózatokat és a hozzájuk tartozó átjárókat is tartalmazza.

## Mi ellenőrizhető a két laborban?

A [Packet Tracerben](../02_Packet_Tracer/) a szimulált végpontok közötti útvonalakat és a hálózati eszközök működését vizsgáljuk. A Proxmoxban futó virtuális gépek szolgáltatásait külön kell ellenőrizni. Az azonos IP-címek önmagukban nem kapcsolják össze a két környezetet.

### Javasolt ellenőrzési sorrend

1. **Proxmox** — Ellenőrizd a VM hálózati csatolóját és a laborhálózathoz tartozó bridge-et.
2. **Windows Server** — Hasonlítsd össze a tényleges IP-beállításokat a tervvel, majd ellenőrizd a tartományt és a DNS-t.
3. **Linux Server** — Próbáld ki a weboldalt egy laborbeli kliensről, majd ellenőrizd egy tesztfájl visszaállítását.

A táblázat a tervezett kiosztást mutatja. Egy szolgáltatás működését dátummal ellátott próba és a hozzá tartozó eredmény igazolja.

**Megosztás** — A szerverdokumentációban a szerepköröket, az ellenőrzések lépéseit és a kitakart képernyőképeket tároljuk. A hozzáférési adatokat külön jelszókezelőben tároljátok.
