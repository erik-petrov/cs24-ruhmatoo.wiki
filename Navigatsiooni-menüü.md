# Navigatsiooni menüü
## Eesmärk ja seletus
Navigatsiooni menüü asub iga lehe tipus ja sisaldab hetkel linke igale lehele. Kuid võib tekkida vajadus sinna lisada ekstra asju.

## Kuidas kasutada lehel
Kui menüüle sooritad muudatusi mingil lehel, ole ka kindel need tuua ümber ka teistele lehtedele. Kuna me selle projektiga ei otsustanud kasutada raamestiku ja meil on suhteliselt vähe lehti siis on lihtsam kopeerida need elemendid ümber iga kord. Selle jaoks, et menüü töötaks on vaja järgnevaid asju:

```
<!-- Järgnev element peab olema paigutatud <body> elementi algusesse -->
<nav class="navigatsiooniMenu">
        <ul>
            <li><a href=kodu.html>Kodu</a></li>
            <li><a href=tutorial.html>Tutorialid</a></li>
            <li><a href=modid.html>Modid</a></li>
        </ul
</nav>
```

```
<!-- Need kaks link elementi peab kaasama <head> elementi, et stiiliseerimine ja font töötaksid -->
<link rel="stylesheet" type="text/css" href="global_resources/globalStyles.css">
<link href="https://fonts.cdnfonts.com/css/minecraft-4" rel="stylesheet">
```