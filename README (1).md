# CSNS · Hálózati konfigurációk

[Packet Tracer](../) · [Topológia](../Topologia/) · [IP-címzés](../IP_Cimzes/)

Az eszközök CLI-exportjainak helye. Az összesített konfiguráció fájlneve `02_TELJES_CLI.txt`. Megosztás előtt az exportokban és a képernyőképeken is ellenőrizd a jelszavakat, jelszólenyomatokat és VPN-kulcsokat. Csak megtisztított másolatot tegyél a tárolóba.

## A budapesti hálózat ellenőrzése

A parancsok a dokumentált laborban lekérdezik az állapotot. A várt eredmények a működő, teljesen helyreállított topológiára vonatkoznak.

| Eszköz | Parancs | Mit mutat? | Várt eredmény |
| --- | --- | --- | --- |
| Budapest_SW1 | `show vlan brief` | A VLAN-ok állapotát | A 10, 20, 30 és 99 azonosítójú VLAN aktív. |
| Budapest_SW1 | `show etherchannel summary` | A két switch közötti köteg állapotát | `Po1(SU)`, a két tagport `Fa0/5(P)` és `Fa0/15(P)`. |
| Budapest_R2 | `show ip ospf neighbor` | Az OSPF-szomszédok állapotát | A budapesti R1 és a depó felé `FULL` állapot látszik. |
| Budapest_R2 | `show ip route` | Az útválasztási táblát | A depó `192.168.0.128/26` hálózatához a következő ugrás `10.0.0.6`. |

## VPN-próba a csomagpontról

1. A `Budapest_R2` routeren a `show crypto ipsec sa` paranccsal jegyezd fel a csomagpont felé tartó alagút `encaps` és `decaps` számlálóit. Ezek a becsomagolt és a visszafejtéskor kicsomagolt csomagokat mérik.
2. A `Csomagpont_PC1` gépen nyisd meg a **Desktop → Command Prompt** ablakot. A `ping 192.168.1.10` parancs a központi DNS-szerver IP-címének elérhetőségét vizsgálja.
3. Ismételd meg a routeren az első lekérdezést. Ha a kérés és a válasz is az alagúton halad, mindkét számláló emelkedik.

**Értékelés** — A sikeres ping az IP-szintű elérhetőséget igazolja. A két számláló változása mutatja az alagút forgalmát. A DNS-névfeloldáshoz külön névlekérdezés szükséges.
