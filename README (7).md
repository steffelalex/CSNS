# CSNS · Windows Server

[Szerverek](../) · [Proxmox](../Proxmox/) · [IP-címzési terv](../../02_Packet_Tracer/IP_Cimzes/)

A Windows-kiszolgáló feladata a központi felhasználókezelés, a belső névfeloldás és a kliensgépek hálózati beállításainak kiosztása. A szerepkörök beállításairól készült képek, köztük a `Windows Szerver.png` ide kerülhetnek kitakarás után.

## Tervezett beállítások

| Beállítás | Érték |
| --- | --- |
| Proxmox VM | `CSNS-WIN` · VMID `101` |
| Szervercím | `192.168.1.10/27` |
| Alhálózati maszk | `255.255.255.224` |
| Tervezett átjáró | `192.168.1.1`, ha az adott laborban elérhető |
| AD-tartomány | `csns.local` |
| VLAN 20 tervezett DHCP-tartománya | `192.168.0.10` és `192.168.0.122` között |
| VLAN 20 kliensbeállításai | Átjáró `192.168.0.1`, DNS `192.168.1.10` |

A VLAN 20 külön alhálózat. Ha a Windows Server osztja ki a kliensek címeit, a laborban ellenőrizni kell a DHCP-kérések továbbítását a szerver felé. A teszt előtt egyeztessétek, melyik eszköz szolgálja ki a tartományt.

## PowerShell-ellenőrzés

A következő lekérdezések a Windows Serveren futtathatók. A harmadikhoz az Active Directory PowerShell-modul és egy elérhető tartományvezérlő szükséges.

| Parancs | Mit ellenőrzünk? | Várt eredmény a kész laborban |
| --- | --- | --- |
| `Get-NetIPConfiguration` | A hálózati adapter címét és DNS-beállítását | A szerver adapterén a terv szerinti `192.168.1.10` cím látszik. |
| `Get-WindowsFeature AD-Domain-Services,DNS,DHCP` | Mely szerepkörök vannak telepítve? | A már telepített szerepkörök sorában `Installed` látható. |
| `Get-ADDomain` | Melyik AD-tartomány érhető el? | A `DNSRoot` értéke a tervezett tartományban `csns.local`. |

**Gyakorlat** — Válassz ki egy telepített szerepkört. A telepítés állapota mellé jegyezz fel egy működési próbát is, például a tartomány lekérdezésének eredményét. A képen takard ki a személyes adatokat és az esetleg látható hitelesítő adatokat.
