# CSNS · IPv4-címzés és VLSM

[Packet Tracer](../) · [Topológia](../Topologia/) · [Ellenőrző parancsok](../Konfiguraciok/)

A részletes IP-címtábla és a VLSM-számítások helye. A munkafüzet neve `CSNS_IPCIM.xlsx`. A következő kivonat a dokumentált hálózati próbák és a szerverterv címeit foglalja össze.

| Hálózatrész | Hálózat | Maszk | Használható gépcímek | Átjáró |
| --- | --- | --- | --- | --- |
| Budapest · VLAN 20 | `192.168.0.0/25` | 255.255.255.128 | 192.168.0.1–126 | 192.168.0.1 |
| Vidéki depó · VLAN 10 | `192.168.0.128/26` | 255.255.255.192 | 192.168.0.129–190 | 192.168.0.129 |
| Budapest · VLAN 30 | `192.168.0.192/26` | 255.255.255.192 | 192.168.0.193–254 | 192.168.0.193 |
| Budapest · VLAN 10 | `192.168.1.0/27` | 255.255.255.224 | 192.168.1.1–30 | 192.168.1.1 |
| Budapest · VLAN 99 | `192.168.1.96/28` | 255.255.255.240 | 192.168.1.97–110 | 192.168.1.97 |
| Csomagpont | `192.168.2.0/27` | 255.255.255.224 | 192.168.2.1–30 | 192.168.2.1 |

A budapesti átjárók a HSRP virtuális címei. A gépcímek oszlopa az átjárókat és a statikus címeket is tartalmazza. A DHCP ettől szűkebb tartományt oszthat ki.

## Példa a csomagpont alhálózatára

A `/27` prefix 32 címet jelent. A `192.168.2.0` a hálózati cím, a `192.168.2.31` a szórási cím. A laborban az első kilenc gépcímet kizártuk a DHCP-kiosztásból, így az első kiosztható cím `192.168.2.10`.

**Gyakorlat** — Keresd meg a táblázatban a `192.168.0.197` címet tartalmazó alhálózatot. A hozzá tartozó átjáró a budapesti Wi-Fi-router WAN-oldalán is ellenőrizhető.
