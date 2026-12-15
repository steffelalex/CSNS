# CSNS · Cisco Packet Tracer

A CSNS hálózata három telephelyet köt össze. A budapesti központban működnek a közös szolgáltatások, amelyeket a vidéki depó és a csomagpont munkatársai is elérnek. Az internetszolgáltatót a szimulációban egy külön ISP-router képviseli.

## A hálózat dokumentációja

| Mappa | Tartalom |
| --- | --- |
| [Topológia](./Topologia/) | Telephelyek, soros kapcsolatok és a Packet Tracer-projekt helye |
| [Konfigurációk](./Konfiguraciok/) | Eszközönkénti ellenőrző parancsok, várt eredmények és CLI-exportok helye |
| [IP-címzés](./IP_Cimzes/) | Alhálózatok, VLAN-ok, átjárók és a VLSM-táblázat helye |

## Hogyan jut el a forgalom a céljához?

A csomagponti gép ugyanarról a hálózati kártyáról két különböző útvonalat használ. A központi szerverekhez tartó forgalom a két router közötti IPsec-alagúton halad. A külső forgalmat a csomagpont routere címfordítás után közvetlenül az ISP felé küldi.

```mermaid
flowchart TD
    PC["Csomagponti PC"] --> R["Csomagpont_R1"]
    R -->|IPsec VPN| B["Budapest_R2"]
    R -->|PAT| ISP["Szimulált ISP"]
    B --> S["Központi szerverek"]
    D["Vidéki depó"] -->|Soros kapcsolat| B
```

Az ábra a fő forgalmi útvonalakat mutatja. A [topológiában](./Topologia/) a budapesti routerek és a soros interfészek is azonosíthatók.

## Mit igazoltak a hálózati próbák?

A 2026. december 8–10-i tesztjegyzőkönyv három eredménye következik.

| Próba | Megfigyelés |
| --- | --- |
| Kapcsolat a központtal | A csomagponti gépről mindkét központi szerver 4-ből 4 pingre válaszolt. Az IPsec-számlálók mindkét irányban forgalmat jeleztek. |
| Egy switchkapcsolat kiesése | Az egyik fizikai port letiltása után a másik port továbbította a forgalmat. A két switch közötti EtherChannel aktív maradt. |
| Átjáróváltás | Az R1 helyi hálózati interfészének kiesésekor az R2 mind a négy HSRP-csoportban átvette az aktív szerepet. A 28 pingből 27-re érkezett válasz. |

**Első próba a laborban** — A [VPN ellenőrzésével](./Konfiguraciok/) megkülönböztethető a szerver egyszerű elérhetősége az IPsec-alagúton átmenő forgalomtól.

A virtuális gépekhez külön [szerverdokumentáció](../04_Szerverek/) tartozik.
