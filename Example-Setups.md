# Overview

Given the flexibility of the plugin, it is impossible to cover every possible combinations of usage. The following examples below try to show the most common use cases for various land claim and group plugins. Note that only the relevant fields are shown to keep the page condensed. For other configuration options in `config.yml`, they can be found on the **[Tutorial Section](https://github.com/TavernCraft-Devs/SurvivalTop/wiki/Tutorial)**. If you require any assistance with a specific setup, please reach out for help on our **[discord](https://discord.gg/X8VSdZvBQY).**

# GriefPrevention Land + No Groups

The following setup shows the use of **GriefPrevention** as the `land-type` with no groups enabled (i.e. entity refers to player). It also has all wealth options enabled (i.e. spawners and containers are also included).
```
enable-group: false  
group-type: FactionsUuid   
include-land: true
land-type: GriefPrevention  
include-spawners: true 
include-containers: true  
include-bal: true
include-inventory: true
```
In the above case, leaderboard will show individual players based on their wealth.

# GriefPrevention Land + mcMMO Party Groups

The following setup shows the use of **GriefPrevention** as the `land-type` with `group-type` being the **mcMMOParty** (i.e. entity refers to group). It also has all wealth options enabled (i.e. spawners and containers are also included).
```
enable-group: true
group-type: mcMMOParty   
include-land: true
land-type: GriefPrevention  
include-spawners: true 
include-containers: true  
include-bal: true
include-inventory: true
```
In the above case, leaderboard will show mcMMO parties based on their total wealth.

# FactionsUUID Land + FactionsUUID Groups

The following setup would be a standard for **Factions** servers where the `land-type` is **FactionsUuid** and the `group-type` is also **FactionsUuid** (i.e. entity refers to group). In the example below, all wealth options are enabled but the balance option is disabled. 
```
enable-group: true 
group-type: FactionsUuid   
include-land: true
land-type: FactionsUuid
include-spawners: true 
include-containers: true  
include-bal: false
include-inventory: true
```
In the above case, leaderboard will show FactionsUuid groups based on their total wealth.

# KingdomsX Land + KingdomsX Groups

The following setup would be a standard for **KingdomsX** servers where the `land-type` is **KingdomsX** and the `group-type` is also **KingdomsX** (i.e. entity refers to group). In the example below, all wealth options are enabled but the balance and inventory options are disabled. 
```
enable-group: true 
group-type: KingdomsX  
include-land: true
land-type: KingdomsX
include-spawners: true 
include-containers: true  
include-bal: false
include-inventory: false
```
In the above case, leaderboard will show KingdomsX groups based on their total wealth.

# UltimateClaims Land + Parties Groups

The following setup shows the use of **UltimateClaims** as the `land-type` with `group-type` being the **mcMMOParty** (i.e. entity refers to group). It also has all options enabled but excludes spawners and containers in land.
```
enable-group: true 
group-type: Parties  
include-land: true
land-type: UltimateClaims
include-spawners: false 
include-containers: false 
include-bal: true
include-inventory: true
```
In the above case, leaderboard will show Parties groups based on their total wealth.

# TownyAdvanced Land + Town Groups

The following setup shows the use of **TownyAdvanced** as the `land-type` with `group-type` being the **TownyAdvancedTown** (i.e. entity refers to group). It also has balance enabled but all other wealth options disabled.
```
enable-group: true 
group-type: TownyAdvancedTown  
include-land: false
land-type: TownyAdvanced
include-spawners: false 
include-containers: false 
include-bal: true
include-inventory: false
```
In the above case, leaderboard will show Towny Advanced groups (grouping done based on Town, see next example for Nation) based on their total wealth.

# TownyAdvanced Land + Nation Groups

The following setup shows the use of **TownyAdvanced** as the `land-type` with `group-type` being the **TownyAdvancedNation** (i.e. entity refers to group). It also has balance enabled but all other wealth options disabled.
```
enable-group: true 
group-type: TownyAdvancedNation  
include-land: false
land-type: TownyAdvanced
include-spawners: false 
include-containers: false 
include-bal: true
include-inventory: false
```
In the above case, leaderboard will show Towny Advanced groups (grouping done based on Nation, see previous example for Town) based on their total wealth.

# GriefPrevention Land + FactionsUUID Groups

No seriously why are you looking at this section... Is this setup possible? Yes! But you should really be wondering why you would set `land-type` to **GriefPrevention** and then use **FactionsUuid** as the `group-type`... Other wonky combinations such as using KingdomsX with TownyAdvanced is entirely possible as well but one should really question that decision! Assuming all features are enabled, then you would get the following setup.
```
enable-group: true 
group-type: FactionsUuid  
include-land: true
land-type: GriefPrevention
include-spawners: true 
include-containers: true 
include-bal: true
include-inventory: true
```
In the above case, leaderboard will show FactionsUuid groups, based on their total wealth (calculated by the grief prevention claims of the players in the same faction). See how weird it is now? Please reconsider this setup.