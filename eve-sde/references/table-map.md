# JSONL File → Module → DB Table Map

Pulled directly from `/home/scripts/jsonl-evesde/Load.py`'s `LOADERS` list —
this is the authoritative map of which JSONL file(s) feed which loader module,
and which SQL tables that module owns. If this ever looks out of date, that
file is the source of truth; re-read it. For each table's actual columns, see
[columns.md](columns.md).

| Module | Source JSONL files | DB tables |
|---|---|---|
| `types` | types, typebonus, typematerials, typedogma, groups, categories, metagroups, marketgroups | invTypes, invTraits, invTypeMaterials, dgmTypeAttributes, dgmTypeEffects, invGroups, invCategories, invMetaGroups, invMetaTypes, invMarketGroups |
| `typelist` | typelists | typeListsHeader, typeListsIncludedTypeIDs, typeListsExcludedTypeIDs, typeListsIncludedGroupIDs, typeListsExcludedGroupIDs, typeListsIncludedCategoryIDs, typeListsExcludedCategoryIDs |
| `dogma` | dogmaattributecategories, dogmaattributes, dogmaeffects, dogmaunits | dgmAttributeCategories, dgmAttributeTypes, dgmEffects, eveUnits |
| `shipskills` *(derived, no source files — depends on `types`, `dogma`)* | — | shipSkills |
| `blueprints` | blueprints | industryBlueprints, industryActivity, industryActivityMaterials, industryActivityProducts, industryActivityProbabilities, industryActivitySkills |
| `npccorporations` | corporationactivities, npccorporationdivisions, npccorporations | crpActivities, crpNPCDivisions, crpNPCCorporationDivisions, crpNPCCorporations, crpNPCCorporationTrades |
| `map` | mapregions, mapconstellations, mapsolarsystems, mapstars, mapplanets, mapmoons, mapasteroidbelts, mapstargates, mapsecondarysuns, npcstations, stationservices, landmarks | mapRegions, mapConstellations, mapSolarSystems, mapDenormalize, mapCelestialStatistics, mapCelestialGraphics, mapJumps, mapLocationWormholeClasses, mapLandmarks, staStations, staServices |
| `planetary` | planetresources, planetschematics | planetResources, planetSchematics, planetSchematicsPinMap, planetSchematicsTypeMap |
| `buildjumps` *(derived — depends on `map`)* | — | mapSolarSystemJumps, mapRegionJumps, mapConstellationJumps |
| `agents` | agenttypes, agentsinspace | agtAgentTypes, agtAgentsInSpace |
| `character` | ancestries, bloodlines, characterattributes, factions, races | chrAncestries, chrBloodlines, chrAttributes, chrFactions, chrRaces |
| `npccharacters` | npccharacters | npcCharacters, agtAgents, agtResearchAgents |
| `certificates` | certificates, masteries | certCerts, certSkills, certMasteries |
| `skins` | skinmaterials, skins, skinlicenses | skinMaterials, skins, skinShip, skinLicense |
| `graphics` | graphicmaterialsets, graphics, icons | graphicMaterialSets, eveGraphics, eveIcons |
| `invnames` *(derived — depends on `map`, `types`, `npccorporations`, `npccharacters`)* | — | invNames, invUniqueNames |
| `clonegrades` | clonegrades | chrCloneGrades, chrCloneGradeSkills |
| `charactertitles` | charactertitles | chrTitles |
| `missions` | archetypes, dungeons, missions, epicarcs | dungeonArchetypes, mstMissions, mstMissionMessages, mstMissionExtraStandings, epicArcs, epicArcMissions, epicArcMissionNextMissions, dungeons, dungeonAllowedShips |
| `shiptree` | shiptreeelements, shiptreegroups, shiptreefactions, typeelements | shipTreeElements, shipTreeGroups, shipTreeGroupElements, shipTreeGroupPreReqSkills, shipTreeFactions, shipTreeFactionElements, typeElements |
| `military` | militarycampaigns, militarycampaignobjectives, mercenarytacticaloperations, sovereigntyupgrades | milCampaigns, milCampaignObjectives, milCampaignObjContentTags, mercenaryTacticalOperations, sovereigntyUpgrades |
| `skinr` | skinrcomponentcategories, skinrcomponentrarities, skinrcomponentpointvalues, skinrcomponents, skinrslotcategories, skinrslotnames, skinrslots, skinrslotconfigurations, skinrtierthresholds | skinrComponentCategories, skinrComponentRarities, skinrComponentPointValues, skinrComponents, skinrComponentTypes, skinrSlotCategories, skinrSlotNames, skinrSlots, skinrSlotAllowedCategories, skinrSlotConfigurations, skinrSlotConfigurationSlots, skinrSlotConfigurationShips, skinrTierThresholds |
| `compressible` | compressibletypes | compressibleTypes |
| `freelance` | freelancejobschemas | freelanceJobSchemas, freelanceJobSchemaContentTags, freelanceJobSchemaParameters |
| `translationlanguages` | translationlanguages | trnTranslationLanguages |
| `contraband` | contrabandtypes | invContrabandTypes |
| `controltower` | controltowerresources | invControlTowerResources |

## Shared table: `trnTranslations`

Several modules write into one shared table, each owning specific `tcID`
values (translation-column IDs). Never assume this table belongs to a single
module:

| tcIDs | Owning module |
|---|---|
| 6, 7, 8, 14, 15, 33 | `types` |
| 11, 12, 16, 19 | `character` |
| 17 | `certificates` |
| 20, 24 | `npccorporations` |

## Not yet in the map above

Verified by diffing `/opt/sde/files/*.jsonl` against every filename `Load.py`
references — these exist on disk but aren't wired into any loader, so their
data is only reachable by reading the JSONL directly, not via SQL:

- `dbuffCollections.jsonl`
- `dynamicItemAttributes.jsonl`
- `stationOperations.jsonl`
- `_sde.jsonl` (SDE build metadata, not game data — see
  [toolkit.md](toolkit.md) for the build-number field it contains)

Re-run this check yourself if the toolkit may have changed since:

```bash
comm -23 \
  <(ls /opt/sde/files/*.jsonl | xargs -n1 basename | tr 'A-Z' 'a-z' | sort) \
  <(grep -oP "(?<=')[a-zA-Z]+\.jsonl(?=')" /home/scripts/jsonl-evesde/Load.py | tr 'A-Z' 'a-z' | sort -u)
```

## Quick lookups

```bash
# Which JSONL file(s) feed a table? e.g. "where does industryActivity come from"
grep -B20 "'industryActivity'," /home/scripts/jsonl-evesde/Load.py | grep -A25 "module_name"

# Full list of every table in the schema
grep -oP "(?<=Table\(')[a-zA-Z_0-9]+" /home/scripts/jsonl-evesde/tableloader/tables.py

# A table's exact columns/types (note: variable name is unquoted in the source)
sed -n "/    <tableName> =  Table/,/^    )/p" /home/scripts/jsonl-evesde/tableloader/tables.py
```
