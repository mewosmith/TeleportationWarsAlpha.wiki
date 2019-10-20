
(2.9) Drops now correlate to information or rewards available from a module.  

|TYPES |Sectors|Stations|Ships |Blueprints|Eqmods|Lockboxes|Crew|
|------|-------|--------|------|----------|------|---------|----|
|REVEAL|reveal |reveal  |      |          |reveal|reveal   |
|REWARD|       |        |reward|reward    |      |         |reward|
|CREATE|       |        |create|          |      |         |
|Pedia |pedia  |pedia   |pedia |pedia     |pedia |pedia    |
|Nemesis|      |nemesis |nemesis|         |nemesis|nemesis|

Correlate faction information to faction drops   

7 types x ~45 factions = 315 items
```xml
<do_if value="$InventoryItem == $ArgonMap">
    <do_any>
        <find_sector name="$ArgonSectors" space="player.galaxy" owner="faction.argon" multiple="true"></find_sector>
        <create_lockbox macro="" ></create_lockbox>
        <add_encyclopedia_entry type="factions" item="" />
        <create_ship></create_ship>
    </do_any>
</do_if>
```
Investigate using custom tags