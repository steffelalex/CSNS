# CSNS · Linux Server

[Szerverek](../) · [Proxmox](../Proxmox/) · [Windows Server](../Windows_Server/)

A Linux-kiszolgáló tervezett feladata a CSNS weboldal kiszolgálása HTTP és HTTPS használatával, valamint az automatizált mentés. A szerverterv a `192.168.1.11/27` címet jelöli ki a budapesti VLAN 10-ben.

## Mit dokumentáljunk?

| Terület | Rögzítendő adat | Sikeres próba |
| --- | --- | --- |
| Hálózat | A VM hálózati csatolója, címe és prefixe | A megfelelő adapteren a tervezett cím látszik. |
| Webkiszolgáló | A ténylegesen használt webszerver, webhelynév és dokumentumgyökér | Egy külön laborbeli kliensről megnyílik a CSNS kezdőlapja. |
| HTTPS | A tesztelt gépnév és a tanúsítvány érvényessége | A kliens az adott névhez tartozó tanúsítványt elfogadja. |
| Mentés | Az ütemezés, a mentés célja és az utolsó futás eredménye | A tesztfájl külön könyvtárba visszaállítható és tartalma megegyezik az eredetivel. |

## Első hálózati próba

Az `ip -br address` parancs röviden felsorolja a Linux hálózati interfészeit és a hozzájuk tartozó címeket. A tervezett beállítások mellett a laborhálózathoz csatlakozó adapter sorában `192.168.1.11/27` jelenik meg. Az adapter neve a VM beállításaitól függ.

**Gyakorlat** — A próba-visszaállításhoz használj egy rövid, személyes adatot nem tartalmazó szövegfájlt. Az eredeti mellé egy külön könyvtárba állítsd vissza, majd hasonlítsd össze a két példányt. A tárolóba csak a próba eredménye kerüljön.
