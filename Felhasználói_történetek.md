<table>
<tr><th colspan="2">As a</th><th>Mayor</th></tr>
<tr><th colspan="2">I want to</th><th>start a game.</th></tr>

<tr><td rowspan="3">1.</td><td><b>Given</b></td><td>Click on "New game" option.</td></tr>
<tr><td><b>When</b></td><td>Enter an unused city name, then click start.</td></tr>
<tr><td><b>Then</b></td><td>New game starts.</td></tr>

<tr><td rowspan="3">2.</td><td><b>Given</b></td><td>Click on "New game" option.</td></tr>
<tr><td><b>When</b></td><td>Enter a used city name, then click start.</td></tr>
<tr><td><b>Then</b></td><td>Asks for a new city name.</td></tr>

<tr><td rowspan="3">3.</td><td><b>Given</b></td><td>Click on "New game" option.</td></tr>
<tr><td><b>When</b></td><td>Leave city's name blank, then click start.</td></tr>
<tr><td><b>Then</b></td><td>Asks for a new city name.</td></tr>

<tr><td rowspan="3">4.</td><td><b>Given</b></td><td>Click on "Load game" option.</td></tr>
<tr><td><b>When</b></td><td>Select a city to continue, then click start.</td></tr>
<tr><td><b>Then</b></td><td>The selected game starts.</td></tr>

<tr><td rowspan="3">5.</td><td><b>Given</b></td><td>Click on "Load game" option.</td></tr>
<tr><td><b>When</b></td><td>Does not select any city, just click start.</td></tr>
<tr><td><b>Then</b></td><td>Asks to select a city to play.</td></tr>
</table>

<table>
<tr><th colspan="2">As a</th><th>Mayor</th></tr>
<tr><th colspan="2">I want to</th><th>save the game.</th></tr>

<tr><td rowspan="3">1.</td><td><b>Given</b></td><td>Click on "Game" on the menubar.</td></tr>
<tr><td><b>When</b></td><td>Select "Save game" option.</td></tr>
<tr><td><b>Then</b></td><td>The game saves the current state of the city.</td></tr>

<tr><td rowspan="3">2.</td><td><b>Given</b></td><td>Click on "Game" on the menubar.</td></tr>
<tr><td><b>When</b></td><td>Select "Exit game" option, then chose to save.</td></tr>
<tr><td><b>Then</b></td><td>The game saves the current state of the city, then closes.</td></tr>

<tr><td rowspan="3">3.</td><td><b>Given</b></td><td>Click on "Game" on the menubar.</td></tr>
<tr><td><b>When</b></td><td>Select "Exit game" option, then chose to not save.</td></tr>
<tr><td><b>Then</b></td><td>The game closes without save.</td></tr>
</table>

<table>
<tr><th colspan="2">As a</th><th>Mayor</th></tr>
<tr><th colspan="2">I want to</th><th>destroy a zone.</th></tr>
<tr><td rowspan="3">1.</td><td><b>Given</b></td><td>Selected a zone. The destroy button appears.</td></tr>
<tr><td><b>When</b></td><td>The Mayor presses the destroy button. Conflict free destruction.</td></tr>
<tr><td><b>Then</b></td><td>The zone will disappear. The Mayor gets some money back.</td></tr>
<tr><td rowspan="3">2.</td><td><b>Given</b></td><td>Selected a zone. The destroy button appears.</td></tr>
<tr><td><b>When</b></td><td>The Mayor presses the destroy button. Conflict destruction.</td></tr>
<tr><td><b>Then</b></td><td>The program asks whether you really want to destroy the zone.</td></tr>
<tr><td rowspan="3">3.</td><td><b>Given</b></td><td>The Mayor presses the destroy button. Conflict destruction.</td></tr>
<tr><td><b>When</b></td><td>Confirm.</td></tr>
<tr><td><b>Then</b></td><td>The zone will disappear. The Mayor has to pay compensation.</td></tr>
<tr><td rowspan="3">4.</td><td><b>Given</b></td><td>The Mayor presses the destroy button. Conflict destruction.</td></tr>
<tr><td><b>When</b></td><td>Cancell.</td></tr>
<tr><td><b>Then</b></td><td>Nothing happens.</td></tr>
</table>

<table>
<tr><th colspan="2">As a</th><th>Mayor</th></tr>
<tr><th colspan="2">I want to</th><th>view the statistics of a zone.</th></tr>
<tr><td rowspan="3">1.</td><td><b>Given</b></td><td>Zones have already been built.</td></tr>
<tr><td><b>When</b></td><td>Select a zone.</td></tr>
<tr><td><b>Then</b></td><td>The capacity, saturation and level of the zone appear.</td></tr>
</table>

<table>
<tr><th colspan="2">As a</th><th>Mayor</th></tr>
<tr><th colspan="2">I want to</th><th>view the statistics of the city.</th></tr>
<tr><td rowspan="3">1.</td><td><b>Given</b></td><td>Game is active.</td></tr>
<tr><td><b>When</b></td><td>Selected the statistics menu.</td></tr>
<tr><td><b>Then</b></td><td>The statistics about population, expenses and income appear.</td></tr>
</table>

<table>
<tr><th colspan="2">As a</th><th>Mayor</th></tr>
<tr><th colspan="2">I want to</th><th>modify the tax.</th></tr>
<tr><td rowspan="3">1.</td><td><b>Given</b></td><td>Selected the tax menu. A slider appears.</td></tr>
<tr><td><b>When</b></td><td>The Mayor moves the slider, and confirms the change.</td></tr>
<tr><td><b>Then</b></td><td>The tax changes.</td></tr>
<tr><td rowspan="3">2.</td><td><b>Given</b></td><td>Selected the tax menu. A slider appears.</td></tr>
<tr><td><b>When</b></td><td>The Mayor does not move the slider, and exits the dialog.</td></tr>
<tr><td><b>Then</b></td><td>The tax does not change.</td></tr>
<tr><td rowspan="3">3.</td><td><b>Given</b></td><td>Selected the tax menu. A slider appears.</td></tr>
<tr><td><b>When</b></td><td>The Mayor moves the slider, and cancels the changes.</td></tr>
<tr><td><b>Then</b></td><td>The tax does not change.</td></tr>
</table>

<table>
<tr><th colspan="2">As a</th><th>Mayor</th></tr>
<tr><th colspan="2">I want to</th><th>manipulate the time.</th></tr>
<tr><td rowspan="3">1.</td><td><b>Given</b></td><td>A game is active.</td></tr>
<tr><td><b>When</b></td><td>The player sets the time to normal. x1</td></tr>
<tr><td><b>Then</b></td><td>The time changes to the default.</td></tr>
<tr><td rowspan="3">2.</td><td><b>Given</b></td><td>A game is active.</td></tr>
<tr><td><b>When</b></td><td>The player sets the time to pass faster. x3</td></tr>
<tr><td><b>Then</b></td><td>The time passes three times faster.</td></tr>
<tr><td rowspan="3">3.</td><td><b>Given</b></td><td>A game is active.</td></tr>
<tr><td><b>When</b></td><td>The player sets the time to pass faster. x5</td></tr>
<tr><td><b>Then</b></td><td>The time passes five times faster.</td></tr>
<tr><td rowspan="3">4.</td><td><b>Given</b></td><td>A game is active.</td></tr>
<tr><td><b>When</b></td><td>The player pauses the time.</td></tr>
<tr><td><b>Then</b></td><td>The time stops.</td></tr>
<tr><td rowspan="3">5.</td><td><b>Given</b></td><td>A game is active. Time has stopped earlier.</td></tr>
<tr><td><b>When</b></td><td>The player resume the time.</td></tr>
<tr><td><b>Then</b></td><td>The time passes as it did before it has been stopped.</td></tr>
</table>

<table>
<tr><th colspan="2">As a</th><th>Mayor</th></tr>
<tr><th colspan="2">I want to</th><th>build residential zone.</th></tr>
<tr><td rowspan="3">1.</td><td><b>Given</b></td><td>Click on "Lakóépület" button.</td></tr>
<tr><td><b>When</b></td><td>Move the cursor above an empty field next to road.</td></tr>
<tr><td><b>Then</b></td><td>The field gets green background and on mouse click the residental zone builds.</td></tr>
<tr><td rowspan="3">2.</td><td><b>Given</b></td><td>Click on "Lakóépület" button.</td></tr>
<tr><td><b>When</b></td><td>Move the cursor above an empty field that is not adjacent with road.</td></tr>
<tr><td><b>Then</b></td><td>The field gets green background and on mouse click the field becomes selected as residential zone but it's not built yet. (the field gets "La" label)</td></tr>
<tr><td rowspan="3">3.</td><td><b>Given</b></td><td>Click on "Lakóépület" button.</td></tr>
<tr><td><b>When</b></td><td>Move the cursor above a non empty field.</td></tr>
<tr><td><b>Then</b></td><td>The field gets red background and on mouse click nothing happens.</td></tr>
</table>

<table>
<tr><th colspan="2">As a</th><th>Mayor</th></tr>
<tr><th colspan="2">I want to</th><th>build industry zone.</th></tr>
<tr><td rowspan="3">1.</td><td><b>Given</b></td><td>Click on "Ipari Terület" button.</td></tr>
<tr><td><b>When</b></td><td>Move the cursor above an empty field next to road.</td></tr>
<tr><td><b>Then</b></td><td>The field gets green background and on mouse click the industry zone builds.</td></tr>
<tr><td rowspan="3">2.</td><td><b>Given</b></td><td>Click on "Ipari Terület" button.</td></tr>
<tr><td><b>When</b></td><td>Move the cursor above an empty field that is not adjacent with road.</td></tr>
<tr><td><b>Then</b></td><td>The field gets green background and on mouse click the field becomes selected as industry zone but it's not built yet. (the field gets "Ip" label)</td></tr>
<tr><td rowspan="3">3.</td><td><b>Given</b></td><td>Click on "Ipari Terület" button.</td></tr>
<tr><td><b>When</b></td><td>Move the cursor above a non empty field.</td></tr>
<tr><td><b>Then</b></td><td>The field gets red background and on mouse click nothing happens.</td></tr>
</table>

<table>
<tr><th colspan="2">As a</th><th>Mayor</th></tr>
<tr><th colspan="2">I want to</th><th>build service zone.</th></tr>
<tr><td rowspan="3">1.</td><td><b>Given</b></td><td>Click on "Szolgáltatás" button.</td></tr>
<tr><td><b>When</b></td><td>Move the cursor above an empty field next to road.</td></tr>
<tr><td><b>Then</b></td><td>The field gets green background and on mouse click the service zone builds.</td></tr>
<tr><td rowspan="3">2.</td><td><b>Given</b></td><td>Click on "Szolgáltatás" button.</td></tr>
<tr><td><b>When</b></td><td>Move the cursor above an empty field that is not adjacent with road.</td></tr>
<tr><td><b>Then</b></td><td>The field gets green background and on mouse click the field becomes selected as service zone but it's not built yet. (the field gets "Szo" label)</td></tr>
<tr><td rowspan="3">3.</td><td><b>Given</b></td><td>Click on "Szolgáltatás" button.</td></tr>
<tr><td><b>When</b></td><td>Move the cursor above a non empty field.</td></tr>
<tr><td><b>Then</b></td><td>The field gets red background and on mouse click nothing happens.</td></tr>
</table>

<table>
<tr><th colspan="2">As a</th><th>Mayor</th></tr>
<tr><th colspan="2">I want to</th><th>build road.</th></tr>
<tr><td rowspan="3">1.</td><td><b>Given</b></td><td>Click on "Út" button.</td></tr>
<tr><td><b>When</b></td><td>Move the cursor above an empty field.</td></tr>
<tr><td><b>Then</b></td><td>The field gets green background and on mouse click the road builds. If there are adjacent fields that are selected as private zone but not built then they build automatically.</td></tr>
<tr><td rowspan="3">2.</td><td><b>Given</b></td><td>Click on "Út" button.</td></tr>
<tr><td><b>When</b></td><td>Move the cursor above a non empty field.</td></tr>
<tr><td><b>Then</b></td><td>The field gets red background and on mouse click nothing happens.</td></tr>
</table>

<table>
<tr><th colspan="2">As a</th><th>Mayor</th></tr>
<tr><th colspan="2">I want to</th><th>build university.</th></tr>
<tr><td rowspan="3">1.</td><td><b>Given</b></td><td>Click on "Egyetem" button.</td></tr>
<tr><td><b>When</b></td><td>Move the cursor above an empty field that is next to a road and has got empty field on the right and two free spaces unter these two.</td></tr>
<tr><td><b>Then</b></td><td>The field gets green background and on mouse click the university builds.</td></tr>
<tr><td rowspan="3">2.</td><td><b>Given</b></td><td>Click on "Egyetem" button.</td></tr>
<tr><td><b>When</b></td><td>Move the cursor above an empty field that is not adjacent with road and has got empty field on the right and two free spaces unter these two.</td></tr>
<tr><td><b>Then</b></td><td>The field gets green background and on mouse click the field becomes selected as university but it is not built yet. (the field gets "Egy" label)</td></tr>
<tr><td rowspan="3">3.</td><td><b>Given</b></td><td>Click on "Egyetem" button.</td></tr>
<tr><td><b>When</b></td><td>Move the cursor above a non empty field.</td></tr>
<tr><td><b>Then</b></td><td>The field gets red background and on mouse click nothing happens.</td></tr>
<tr><td rowspan="3">4.</td><td><b>Given</b></td><td>Click on "Egyetem" button.</td></tr>
<tr><td><b>When</b></td><td>Move the cursor above an empty field that is in the most right column or in the last row.</td></tr>
<tr><td><b>Then</b></td><td>The field gets red background and on mouse click nothing happens.</td></tr>
</table>

<table>
<tr><th colspan="2">As a</th><th>Mayor</th></tr>
<tr><th colspan="2">I want to</th><th>build police station.</th></tr>
<tr><td rowspan="3">1.</td><td><b>Given</b></td><td>Click on "Rendőrség" button.</td></tr>
<tr><td><b>When</b></td><td>Move the cursor above an empty field next to road.</td></tr>
<tr><td><b>Then</b></td><td>The field gets green background and on mouse click the police station builds. The public safety increases in its neighborhood and people become happier.</td></tr>
<tr><td rowspan="3">2.</td><td><b>Given</b></td><td>Click on "Rendőrség" button.</td></tr>
<tr><td><b>When</b></td><td>Move the cursor above an empty field that is not adjacent with road.</td></tr>
<tr><td><b>Then</b></td><td>The field gets green background and on mouse click the field becomes selected as police station but it's not built yet. (the field gets "Re" label)</td></tr>
<tr><td rowspan="3">3.</td><td><b>Given</b></td><td>Click on "Rendőrség" button.</td></tr>
<tr><td><b>When</b></td><td>Move the cursor above a non empty field.</td></tr>
<tr><td><b>Then</b></td><td>The field gets red background and on mouse click nothing happens.</td></tr>
</table>

<table>
<tr><th colspan="2">As a</th><th>Mayor</th></tr>
<tr><th colspan="2">I want to</th><th>build school.</th></tr>
<tr><td rowspan="3">1.</td><td><b>Given</b></td><td>Click on "Iskola" button.</td></tr>
<tr><td><b>When</b></td><td>Move the cursor above an empty field that is next to a road and has got an empty field on the right.</td></tr>
<tr><td><b>Then</b></td><td>The field gets green background and on mouse click the school builds.</td></tr>
<tr><td rowspan="3">2.</td><td><b>Given</b></td><td>Click on "Iskola" button.</td></tr>
<tr><td><b>When</b></td><td>Move the cursor above an empty field that is not adjacent with road and has got an empty field on the right.</td></tr>
<tr><td><b>Then</b></td><td>The field gets green background and on mouse click the field becomes selected as school but it's not built yet. (the field gets "Is" label)</td></tr>
<tr><td rowspan="3">3.</td><td><b>Given</b></td><td>Click on "Iskola" button.</td></tr>
<tr><td><b>When</b></td><td>Move the cursor above a non empty field.</td></tr>
<tr><td><b>Then</b></td><td>The field gets red background and on mouse click nothing happens.</td></tr>
<tr><td rowspan="3">4.</td><td><b>Given</b></td><td>Click on "Iskola" button.</td></tr>
<tr><td><b>When</b></td><td>Move the cursor above an empty field that is in the most right column.</td></tr>
<tr><td><b>Then</b></td><td>The field gets red background and on mouse click nothing happens</td></tr>
</table>

<table>
<tr><th colspan="2">As a</th><th>Mayor</th></tr>
<tr><th colspan="2">I want to</th><th>build stadium.</th></tr>
<tr><td rowspan="3">1.</td><td><b>Given</b></td><td>Click on "Stadion" button.</td></tr>
<tr><td><b>When</b></td><td>Move the cursor above an empty field that is next to a road and has got empty field on the right and two free spaces unter these two.</td></tr>
<tr><td><b>Then</b></td><td>The field gets green background and on mouse click the stadium builds and in it's neighborhood the happiness factor increases.</td></tr>
<tr><td rowspan="3">2.</td><td><b>Given</b></td><td>Click on "Stadion" button.</td></tr>
<tr><td><b>When</b></td><td>Move the cursor above an empty field that is not adjacent with road and has got empty field on the right and two free space unter these two.</td></tr>
<tr><td><b>Then</b></td><td>The field gets green background and on mouse click the field becomes selected as stadium but it's not built yet. (the field gets "St" label)</td></tr>
<tr><td rowspan="3">3.</td><td><b>Given</b></td><td>Click on "Stadion" button.</td></tr>
<tr><td><b>When</b></td><td>Move the cursor above a non empty field.</td></tr>
<tr><td><b>Then</b></td><td>The field gets red background and on mouse click nothing happens.</td></tr>
<tr><td rowspan="3">4.</td><td><b>Given</b></td><td>Click on "Stadion" button.</td></tr>
<tr><td><b>When</b></td><td>Move the cursor above an empty field that is in the most right column or in the last row.</td></tr>
<tr><td><b>Then</b></td><td>The field gets red background and on mouse click nothing happens.</td></tr>
</table>

<table>
<tr><th colspan="2">As a</th><th>Mayor</th></tr>
<tr><th colspan="2">I want to</th><th>upgrade residental zone.</th></tr>
<tr><td rowspan="3">1.</td><td><b>Given</b></td><td>Click on built residental zone that has not been upgraded yet or it has not reached the maximum level.</td></tr>
<tr><td><b>When</b></td><td>Click on upgrade button.</td></tr>
<tr><td><b>Then</b></td><td>The residental zone upgrades to the next level and the capacity of residents increases.</td></tr>
<tr><td rowspan="3">2.</td><td><b>Given</b></td><td>Click on built residental zone that has reached the maximum level</td></tr>
<tr><td><b>When</b></td><td>Click on upgrade button.</td></tr>
<tr><td><b>Then</b></td><td>The residental zone stays on its current level.</td></tr>
</table>

<table>
<tr><th colspan="2">As a</th><th>Mayor</th></tr>
<tr><th colspan="2">I want to</th><th>upgrade service zone.</th></tr>
<tr><td rowspan="3">1.</td><td><b>Given</b></td><td>Click on built service zone that has not been upgraded yet or it has not reached the maximum level.</td></tr>
<tr><td><b>When</b></td><td>Click on upgrade button.</td></tr>
<tr><td><b>Then</b></td><td>The service zone upgrades to the next level and the capacity of workers increases.</td></tr>
<tr><td rowspan="3">2.</td><td><b>Given</b></td><td>Click on built service zone that has reached the maximum level.</td></tr>
<tr><td><b>When</b></td><td>Click on upgrade button.</td></tr>
<tr><td><b>Then</b></td><td>The service zone stays on its current level.</td></tr>
</table>

<table>
<tr><th colspan="2">As a</th><th>Mayor</th></tr>
<tr><th colspan="2">I want to</th><th>upgrade industry zone.</th></tr>
<tr><td rowspan="3">1.</td><td><b>Given</b></td><td>Click on built industry zone that has not been upgraded yet or it has not reached the maximum level.</td></tr>
<tr><td><b>When</b></td><td>Click on upgrade button.</td></tr>
<tr><td><b>Then</b></td><td>The industry zone upgrades to the next level and the capacity of workers increases. The happiness of the neighborhood decreases due to the greater contamination.</td></tr>
<tr><td rowspan="3">2.</td><td><b>Given</b></td><td>Click on built industry zone that has reached the maximum level.</td></tr>
<tr><td><b>When</b></td><td>Click on upgrade button.</td></tr>
<tr><td><b>Then</b></td><td>The industry zone stays on its current level.</td></tr>
</table>

<table>
<tr><th colspan="2">As a</th><th>Mayor</th></tr>
<tr><th colspan="2">I want to</th><th>upgrade police station.</th></tr>
<tr><td rowspan="3">1.</td><td><b>Given</b></td><td>Click on police station that has not been upgraded yet or it has not reached the maximum level.</td></tr>
<tr><td><b>When</b></td><td>Click on upgrade button.</td></tr>
<tr><td><b>Then</b></td><td>The police station upgrades to the next level, the capacity of workers and the covered neighborhood increases.</td></tr>
<tr><td rowspan="3">2.</td><td><b>Given</b></td><td>Click on built police station that has reached the maximum level.</td></tr>
<tr><td><b>When</b></td><td>Click on upgrade button.</td></tr>
<tr><td><b>Then</b></td><td>The police station stays on its current level.</td></tr>
</table>

<table>
<tr><th colspan="2">As a</th><th>Mayor</th></tr>
<tr><th colspan="2">I want to</th><th>do diaster</th></tr>
<tr><td rowspan="3">1.</td><td><b>Given</b></td><td>Move cursor above the "Katasztrófa kérése" button on the game menu.</td></tr>
<tr><td><b>When</b></td><td>Mouseclick.</td></tr>
<tr><td><b>Then</b></td><td>Disaster happens, some of the buildings gets destroyed, happiness decreases.</td></tr>
</table>