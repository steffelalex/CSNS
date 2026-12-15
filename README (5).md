# CSNS · Proxmox

[Szerverek](../) · [Windows Server](../Windows_Server/) · [Linux Server](../Linux_Server/)

A Proxmox a CSNS szerverlabor virtuális gépeit futtatja. Ebben a mappában a gépek erőforrásait, hálózati kapcsolatait és a mentési próbák eredményeit dokumentáljuk.

## A Windows VM azonosítása

A szervertervben a Windows virtuális gép neve `CSNS-WIN`, azonosítója `101`. A vendégrendszer saját gépnevét külön érdemes feljegyezni, mert eltérhet a Proxmoxban megjelenő névtől.

## A hálózat ellenőrzése

1. A VM **Hardware → Network Device** nézetében olvasd le a hálózati csatolóhoz rendelt bridge nevét és a VLAN Tag mező értékét.
2. A gazdagép hálózati nézetében ellenőrizd, hogy a bridge a megfelelő laborhálózathoz kapcsolódik-e. A VLAN 10 eléréséhez a teljes hálózati útvonalat kell figyelembe venni. Az üres VLAN Tag mező önmagában nem jelent hibát.
3. A vendégrendszerben ellenőrizd az IPv4-címet a [Windows](../Windows_Server/) vagy a [Linux](../Linux_Server/) útmutató alapján.

## Mit érdemes megőrizni a vizsgához?

- A VM összefoglaló képe az azonosítóval, processzormagokkal, memóriával és lemezmérettel.
- A hálózati csatoló beállításai és a hozzájuk tartozó vendégrendszer IP-címe.
- A legutóbbi sikeres mentés dátuma és egy elkülönített visszaállítási próba eredménye.

A virtuális lemezeket és a teljes mentéseket a kijelölt mentési tárhelyen tároljátok.

**Gyakorlat** — Keresd meg a Windows VM hálózati csatolóját, és írd fel, melyik bridge-hez tartozik. Az első ellenőrzéshez elegendő leolvasni a beállításokat.
