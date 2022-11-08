
# Overview

Before we go into the setup, here's a quick overview to understand the structure of the plugin. Firstly, as of **version 2.0.0** the term `entity` is used widely throughout the entire plugin. Entity refers to either a player or a group and this is dependent on the `enable-group` option within the `config.yml` file. For the sake of clarity, entity refers to a player if `enable-group` is set to false. Otherwise, entity refers to a group if `enable-group` is set to true.

Now that we are clear on the above, there are two primary ways for calculating an entity's net worth:
1) Balance
2) Land Claims

The choice to include balance is managed via the `include-bal` option while the the choice to include land claims is managed via the `include-land` option, both found within the `config.yml` file.

More information on the [group options](#group-options), [balance options](#balance-options) and [land options](#land-options) can be found in their respective sections. You may also refer to [example setups](#example-setups) that may aid your understanding in the configuration of the plugin.

# Initial Setup

The initial setup of the plugin is very simple. By default, all options in `config.yml` are disabled so the likelihood of the plugin not running on server start is practically 0. Simply **[download the JAR file from spigot](https://www.spigotmc.org/resources/survivaltop.96737/)**, drop it into your server and do a quick restart!

# Group Options

Group Options are found at the very top of the `config.yml` file under the **Generation Configurations** section. In particular, the following two fields are of our interest when managing group options:
- `enable-group`: true or false
- `group-type`: valid group type

By default, `enable-group` is set to false and `group-type` is completely ignored. However, if `enable-group` is set to true, then a valid `group-type` needs to be set as well. Otherwise, the group option will **refuse to work**. Recall that if `enable-group` is set to true, then entity throughout the whole plugin would refer to a group.

The list of supported valid group types as of **version 2.0.2** are as listed below:
- [FactionsUuid](https://www.spigotmc.org/resources/factionsuuid.1035/)  
- [KingdomsX](https://www.spigotmc.org/resources/kingdomsx.77670/)  
- [mcMMOParty](https://www.spigotmc.org/resources/official-mcmmo-original-author-returns.64348/)  
- [Parties](https://www.spigotmc.org/resources/parties-an-advanced-parties-manager.3709/)  
- [TownyAdvancedTown](https://www.spigotmc.org/resources/towny-advanced.72694/)  
- [TownyAdvancedNation](https://www.spigotmc.org/resources/towny-advanced.72694/)

Once `enable-group` is set to true and a valid `group-type` is provided, SurvivalTop will now calculate wealth based on groups. In other words, the net worth of all players within a group will be summed up together to give the total net worth of a group that is shown in the stats or leaderboard.

# Balance Options

Balance option is the simplest option to work with and is found under the **Vault Integration** section of `config.yml`. It contains only one field of interest:
- `include-bal`: true or false

By default, it is set to false. If set to true, it requires [Vault](https://www.spigotmc.org/resources/vault.34315/) as well as an economy plugin. Otherwise, this option will refuse to work.

# Land Options

Land options look like a daunting section but the setup is actually very straightforward. The fields of our interest can be found under the **Land Claim Plugin Integration** section and are as listed below:
- `include-land`: true or false
- `land-type`: valid land type
- `include-spawners`: true or false
- `include-containers`: true or false

By default, `include-land`, `include-spawners` and `include-containers` are set to false and the value of `land-type` is ignored. To use this section, the `include-land` option must be set to true and a valid `land-type` must be set as well.

The list of supported valid land types as of **version 2.0.2** are as listed below:
- GriefPrevention  
- Residence  
- UltimateClaims  
- GriefDefender  
- KingdomsX  
- CrashClaim  
- FactionsUuid  
- RedProtect  
- TownyAdvanced

# Example Setups