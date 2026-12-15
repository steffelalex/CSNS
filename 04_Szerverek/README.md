# CSNS – Szerverinfrastruktúra

Ez a mappa tartalmazza a CSNS vizsgaremek szervereinek
telepítési, konfigurációs és üzemeltetési dokumentációját.

## Virtualizáció – Proxmox VE

- Virtuális gépek létrehozása és kezelése
- Virtuális hálózatok konfigurálása
- Erőforrások kezelése
- Biztonsági mentések és visszaállítás

## Windows Server

Tervezett szolgáltatások:

- Active Directory Domain Services (AD DS)
- DNS Server
- DHCP Server
- Group Policy (GPO)
- Felhasználók és csoportok kezelése
- Fájl- és nyomtatómegosztás
- Internet Information Services (IIS)
- IP Address Management (IPAM)

## Linux Server

Tervezett szolgáltatások:

- Webszerver (HTTP/HTTPS)
- SSH távoli hozzáférés
- Felhasználók és jogosultságok kezelése
- Automatizált biztonsági mentések
- Bash szkriptek és automatizálás

## Tervezett szervercímzés

| Szerver | IP-cím | VLAN |
|---|---|---|
| Budapest_Server1 – Windows | 192.168.1.10/27 | 10 |
| Budapest_Server2 – Linux | 192.168.1.11/27 | 10 |

- Alapértelmezett átjáró: 192.168.1.1
- DNS-szerver: 192.168.1.10
- Tartomány: csns.local

## Mappaszerkezet

| Mappa | Tartalom |
|---|---|
| Windows_Server | Windows Server konfigurációk |
| Linux_Server | Linux konfigurációk és szkriptek |
| Proxmox | Virtualizációs beállítások |

## Biztonság

A hozzáférési adatokat, jelszavakat és privát
kulcsokat külön, biztonságos helyen tároljuk.
