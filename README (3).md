# CSNS · Hálózati topológia

[Packet Tracer](../) · [IP-címzés](../IP_Cimzes/) · [Ellenőrző parancsok](../Konfiguraciok/)

Ide kerülnek a Cisco Packet Tracerben megnyitható `.pkt` fájlok, a topológia áttekintő képe és a korábbi projektarchívumok, például a `CSNS-Project-12-07.zip`. A december 7-i archívum korábbi a december 8–10-i próbáknál. Új teszt előtt ellenőrizd a kiválasztott projektverziót.

## Budapesti központ

A dokumentált szimulációban két Cisco ISR4321 router, két Cisco 2960 switch, egy ASA tűzfal, két szerver és egy vezeték nélküli router szerepel a központban. Az ASA a külső kapcsolatot szűri. A két router HSRP-vel biztosít közös alapértelmezett átjárót a központi VLAN-oknak.

## Soros kapcsolatok

| Budapest_R2 interfésze | Helyi IPv4-cím | Távoli router | Távoli IPv4-cím |
| --- | --- | --- | --- |
| `S0/1/1` | `10.0.0.2/30` | Budapest_R1 | `10.0.0.1/30` |
| `S0/1/0` | `10.0.0.5/30` | Depo_R1 | `10.0.0.6/30` |
| `S0/2/1` | `10.0.0.9/30` | Csomagpont_R1 | `10.0.0.10/30` |

## Gyors ellenőrzés

A `Budapest_R2` router CLI-jében a `show ip interface brief` parancs megmutatja a portok címét, valamint a fizikai és a kapcsolati réteg állapotát. Működő összeköttetésnél a táblázatban szereplő soros portok mellett egyaránt `up` értéket várunk a **Status** és a **Protocol** oszlopban.

**Gyakorlat** — Keresd meg a `10.0.0.5` című interfészt, majd a topológián kövesd a kábelt a vidéki depó routeréig.
