# Obby Run

Je bent de enige mens in een stad die door robots wordt gerund. Je rent vanzelf. Tik om te springen, tik nog een keer in de lucht voor een dubbele sprong.

- Drie werelden van vier levels, één route naar boven: het park, de stad en de daken. Daarna alles door elkaar.
- Het seizoen wordt per run geloot, het weer per level. Bij de daily is dat voor iedereen gelijk. Het verandert alleen hoe het eruitziet, niet hoe moeilijk het is.
- Vaste kleurtaal: rood doet pijn, geel helpt, blauw verandert, oranje knipperen is een waarschuwing.
- Elk level: de hoofdhindernis aan begin, midden en eind, met daartussen een nieuwe tegenstander, een keuzeroute en een loting.
- Vaste levelopbouw (`recept`): eigen hindernis en eigen vijand (elk twee keer), een bekende hindernis en vijand, een splitsing en een combinatie.
- Robotfamilie: rode ogen is gevaarlijk, een gele kap betekent dat je erop kunt stuiteren. Combinaties (`cb` per level) zetten twee bekende dingen achter elkaar.
- Robotduiven: niet springen, eronderdoor rennen. Schoorsteenrobot: schrikt van je sprong en spuwt vuur, dus spring laat.
- Ga je fout, dan begin je opnieuw bij de vlag van het level.
- Daily obby: iedereen speelt vandaag dezelfde baan, elke dag een andere.

De hele game zit in `index.html`. Levels staan in `LV`, bouwstukken in `P`, kleuren in `C`, seizoen, weer en tijd in `kijk()`. Vercel zet elke wijziging in deze repo vanzelf online.
