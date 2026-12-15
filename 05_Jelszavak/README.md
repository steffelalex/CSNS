# CSNS – Jelszavak és hozzáférések

Ez a mappa a CSNS vizsgaremek hálózati eszközeihez,
szervereihez és virtualizációs környezetéhez tartozó
hozzáférések nyilvántartására szolgál.

## 1. Cisco Packet Tracer

- Router Console hozzáférések
- Router Enable Secret
- Switch Console hozzáférések
- Switch Enable Secret
- SSH felhasználók
- ASA tűzfal hozzáférések
- Wi-Fi hitelesítési adatok
- PPP CHAP hitelesítés
- IPsec VPN kulcsok

## 2. Windows Server

- Helyi Administrator
- Domain Administrator
- Active Directory felhasználók
- DSRM helyreállítási jelszó
- Távoli asztali hozzáférések (RDP)
- Szolgáltatásfiókok

## 3. Linux Server

- Rendszergazdai hozzáférések
- Sudo jogosultságú felhasználók
- SSH hozzáférések
- Webszerverhez tartozó hozzáférések
- Mentési szolgáltatások

## 4. Proxmox

- Proxmox VE rendszergazdai hozzáférés
- Virtuális gépek kezelése
- Biztonsági mentésekhez tartozó hozzáférések

## Hozzáférések nyilvántartása

| Rendszer | Eszköz | Hozzáférés |
|---|---|---|
| Cisco | Budapest_R1 | Console, Enable, SSH |
| Cisco | Budapest_R2 | Console, Enable, SSH |
| Cisco | Budapest_SW1 | Console, Enable |
| Cisco | Budapest_SW2 | Console, Enable |
| Cisco | Depo_R1 | Console, Enable |
| Cisco | Csomagpont_R1 | Console, Enable |
| Cisco | Budapest_ASA1 | Adminisztráció |
| Windows | Budapest_Server1 | AD, RDP |
| Linux | Budapest_Server2 | SSH, Sudo |
| Proxmox | Virtualizációs környezet | Webes kezelőfelület |

## Biztonsági szabályok

- A tényleges jelszavakat titkosított jelszókezelőben tároljuk.
- Minden csapattag a feladatához szükséges hozzáférést kapja.
- A jelszavakat és titkos kulcsokat nem tesszük közzé.
- Jelszóváltoztatás esetén frissítjük a nyilvántartást.
