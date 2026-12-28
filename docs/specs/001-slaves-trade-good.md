# Carnalitas Slavery Reimagined: Slaves as a Trade Good

Carnalitas Slavery Reimagined (alias `CSR`) is a comprehensive rework of the Carnalitas slavery system, aiming at improved balance and better integration with other aspects of the game. For an overview of its features, see the [README](../../README.md).

CK3 1.21 added a trade system with trade goods, markets, and trade routes. This document describes how CSR adds slaves to it as a trade good, with their own demand and supply.

Facts about vanilla are for CK3 1.21.2.

## Principles

- **Parallel to vanilla.** Slaves get their own district in their own slot. It never takes district or building slots from vanilla, and its buildings don't compete with vanilla's.
- **No vanilla overrides**, as much as possible.
- **Slaves are part of the labor, not a separate industry.** Medieval work was shared between slaves and more or less free workers, usually mostly free. So there are no slave mines or slave farms, only the share of slaves that vanilla's institutions employ.
- **Demand and supply follow the holding.** Players don't build or upgrade them. Demand buildings appear, grow, and disappear with the holding's vanilla districts, and supply follows the level of its main building.
- **Supply covers local demand first** and leaves a surplus for trade.
- **Faith and culture decide.** Where slavery of all faiths is illegal, there is no demand, supply, or resale. Elsewhere, tolerant faiths and cultures have more of it.
- **Neutral names.** Objects have names that fit any culture, with culture variants in localization where a historical name exists.

## Vanilla Systems

Only the parts that this design depends on are summarized here. Facts marked as *tested* were confirmed in game.

### Trade Goods

- **New goods** are plain database entries. Each needs 4 static modifiers, `trade_good_<x>_buy|sell_price_add|mult_modifier`, or `error.log` reports them (*tested*).
- **Production** comes from `trade_good_<x>_production_add` province modifiers, which also work without a potential for the good in the county (*tested*). Markets update monthly.
- **Needs** come only from `trade_good_need` blocks in buildings. A met need consumes the good locally (*tested*).
- **Gates**: a need takes at most one of each gate, such as `not_rite_parameter`, `culture_parameter`, or `is_coastal`. It can't have a trigger.
- **Market window**: a good that is alone in its need category is shown at the bottom under *Misc.* (*tested*), like vanilla's own one-good categories.
- **Scale**: a main resource produces 60 at tier 1 and 465 at tier 10, while tribal economy buildings produce 5 to 25. Most needs are 3 to 30.
- **Prices** don't depend on supply or need, only on the base price, prosperity, and modifiers. Much of the need stays unmet, also for vanilla's goods with the most need (*tested*).

### Trade Routes

- **Profit and commission routes** can carry any good. AI merchants have no list of goods: they score each good by profit, and favor those that they don't trade yet. They trade slaves on their own, and take commissions for them (*tested*).
- **Distribution routes** only carry basic goods.
- **Size**: a route has a base length of 10 provinces, 3 markets, and a capacity of 35. AI profit routes are typically 10 to 20 provinces long, and buy about 27 of a good (*tested*).
- **Trade expertise**: a need category needs a `levels` block, or merchants gain no expertise in it.
- **Changes**: AI merchants change the goods of their routes only every few years, so a good's share of the routes follows a change in its supply over several years (*tested*).

### Entrepots

- **Import-only needs**: a need with `skip_internal_fulfillment` can only be met by imports, after all ordinary needs in the market. It doesn't have to be in an entrepot district (*tested*).
- **Resale**: in vanilla's entrepot buildings, a met need produces the same amount again, through a `trade_good_<x>_production_flat` modifier. It can only be exported, so an entrepot passes goods on, but doesn't create any (*tested*).
- **Origin**: an entrepot can't supply another one that is closer to the good's `origin`, so a good can only move away from it. Without an origin, goods move between entrepots in any direction.

### Trade Bonuses

- **Categories**: a good is in one need category, and in any number of others, which only group goods for modifiers. Categories list their goods, so adding one needs an override.
- **All goods**: about 150 price and production modifiers use `trade_category_all`, such as those of perks, merchant buildings, and sieges, which halve production.
- **Complements**: `trade_category_non_<theme>`, for construction, food, luxury, and medicinal goods, are only used by market disruptions, such as sieges or epidemics.
- **Themes**, such as `trade_category_minerals`, raise the production of goods from vanilla's buildings.
- **Order**: a category's modifiers can only name categories that are defined before it, or the game may crash, according to tiger. `trade_category_all` is defined in a `00_` file, and vanilla's need categories, which use `trade_category_all_buy_price_mult`, in a `01_` file.

### Merchants

- **Company buildings**: internal buildings extend external ones through `previous_building`, so new ones need no override. Most categories and many goods have their own traders, such as `merchant_company_alcohol_traders_01`.
- **Purposes**: the artisan, creditor, and caravaneer purposes each give +20% expertise gain in 6 or 7 need categories, so each vanilla category is in one of them. Many features and the tracks of the merchant trait are tied to these purposes by name.
- **Trade posts**: the district lists its buildings, so a new one needs an override. Most raise the prices of a few goods, such as `trade_secure_storeroom_01`.
- **Trade leagues**: *Set League Focus* offers all categories with an expertise track, also slaves, but adds its modifier by the category's name.

### Merchant Events

- **Selection**: 46 of the 50 generic events, `gdp_trade_good_flavor.1001` to `1050`, can pick slaves. Some exclude goods with triggers, such as `gdp_tgf_good_fits_packing_trigger`, but many only with triggers in the event file, or not at all.
- **Effects** that choose by the name of the good or its category have no fallback, so they do nothing for slaves, such as `gdp_tgf_create_study_curio_effect`.

### Districts and Buildings

- **Slots**: all slots other than regular ones are limited to one per province, and vanilla uses all of them. Regular slots come from settlement size, up to 6. The maximum is 7, `MAX_DISTRICTS`, and slots beyond it are ignored (*tested*).
- **Extra slot**: a static province modifier with `district_slot_add = 1` adds a regular slot at once (*tested*).
- **District by effect**: `add_regular_district` builds a district with its main building instantly, also at game start, and even if the holding type doesn't list it (*tested*). The district then doesn't show in the build list. It can't be replaced with `can_be_replaced = no` (*tested*).
- **Lost slot**: if a slot is lost, the last district becomes inactive, and players can reorder districts (*tested*). So a district must be removed before its slot. Slots are also lost when a settlement shrinks, and in vanilla's history some holdings have more districts than slots (*tested*).
- **Inactive districts**: `num_districts` doesn't count them, and `every_built_regular_district` skips them, unless it has `include_inactive = yes`.
- **Building slots**: `building_slots_for_host_district` in the main building sets how many buildings the district holds, up to 8 with the main building, `MAX_BUILDINGS`. In another building of the district, it adds no slot, although the building's tooltip lists it (*tested*). `add_building` fails in a district without a free slot, and `error.log` reports it (*tested*).
- **Disabled buildings**: a building whose `is_enabled` trigger fails gives no effects, and can't be constructed, as `is_enabled` is checked together with `can_construct_potential`. Vanilla disables tribal district buildings in other holdings this way.
- **Effects**: `add_building`, `upgrade_building_effect`, `downgrade_building_effect`, and `remove_building` are instant and free, but still check the building's requirements. Main buildings can't be removed, and can only be downgraded to level 1. Downgrading one to a higher level with `downgrade_building_effect`, `downgrade_this_building`, or `replace_building_effect` leaves the district without a main building (*tested*).
- **Random damage**: `destroy_random_building_variable_effect`, which raids and some events use, downgrades a random building other than the main one in a random regular district. It fails for a building whose requirements fail, and `error.log` reports it (*tested*).
- **Sync hook**: `on_building_completed` also fires the day after a building is added or removed by effect (*tested*), but not for all changes: it didn't fire when raids damaged buildings, or when a whole district was removed (*tested*).
- **Holding type**: when it changes, all regular districts are lost, but province modifiers stay, so the extra slot does too. Vanilla then often fills all slots with generated districts. There is no on_action for it. Before almost all conversions of a tribal holding, vanilla calls `holding_pre_feudalize_effect`, and right before it stores the holding's `combined_building_level` for the generated buildings for 1 day, in `tribal_to_feudal_building_level`, `tribal_to_mandala_building_level`, or `generic_to_mandala_building_level`.
- **Other conversions**: about 20 other `set_holding_type` calls don't use `holding_pre_feudalize_effect`. Most are for empty baronies or nomads, but some convert existing holdings, such as `bp2_yearly.1065`, which turns a holding into a temple, and `burgher_win_self_rule_effect`, which turns a temple into a city.
- **Razing**: each time nomads raze a holding, every regular district loses one level of its main building. At level 1 the main building is destroyed, even if the district has other buildings, which stay behind without it. `on_holding_razed` fires each time. This is left as it is, and the [sync](#sync) removes a slave district whose main building was destroyed.
- **Build queue**: a building that has a next level can always be queued in the UI, even if its requirements fail. Such an upgrade never starts and stays in the queue (*tested*). An upgrade's `can_construct_potential` works like `can_construct_showing_failures_only`, so it can't hide the upgrade.
- **Holding main buildings**: castles have `castle_01` to `_04`, temple citadels `temple_citadel_01` to `_04`, and tribal holdings `tribe_01` and `tribe_02`, in their holding district. `has_building` and `has_building_or_higher` find them in the province, as in vanilla's holy order values.
- **Nomad and herder holdings** can't have buildings.

### Decision Widgets

- **AI**: the engine sets `scope:title` of the `select_barony_title_in_realm` widget, and selects only titles that pass `title_valid` (*tested*). There the title is the root, and the ruler is `scope:ruler`.

### Raids and Sieges

- `on_raid_loot_delivered` fires when a raid army delivers its loot, with `scope:raider` and `scope:raid_loot`. `on_siege_looting` fires once for each siege that loots a holding, with the sieger as root and `scope:barony` (*tested*).
- The `scale` of a static modifier is calculated once, when the modifier is added, so each raid can add a production of its own (*tested*). The save stores it as `multiplier`, so it survives a reload (*tested*).

### Domiciles

- **Yurts**: nomadic rulers have a yurt, a domicile whose main building has 6 levels, `yurt_main_01` to `_06`. It moves with the realm capital, and `on_domicile_moved` fires in each province on the way.
- **Scopes**: `every_domicile` iterates all domiciles, and `every_province_domicile` those in a province. During play, `every_province_domicile` can list a yurt twice, until a reload rebuilds the lists (*tested*). It's not known if `every_domicile` can do the same. `owner` is the owner, and `domicile_location` the province.
- **Orphaned yurts**: when a nomadic ruler dies and their camp title, `x_c_nomad_<n>`, is destroyed, the yurt stays in the save with its location, but `every_domicile` skips it, or its `owner` is empty (*tested*).
- **Buildings**: the AI mostly builds the herd and warfare buildings of yurts, and almost never the raiding ones, such as `raid_main_yurt` (*tested*).

### Counties

- **Popular opinion**: its levels are 25 points wide, Neutral from -25 to 25, and below -25 they lower urban and civic taxes, levies, and the control baseline. Counties join peasant and populist factions only below 0.
- **Control** levels are 5 points wide. Below 50, each level lowers all taxes and levies by 5% or 10%, and above it, only levies, by 1% to 5%.

## Trade Good

| Property | Value |
| --- | --- |
| Key | `trade_good_carnx_slaves` |
| Base price | 0.1, the same as textiles and gems |
| Basic | No, so distribution routes don't carry it |
| Origin | None, so slaves move between entrepots in any direction, see [Entrepot Relay](#entrepot-relay) |
| Icon | The shackles of `carnx_chain.dds`, as in CSR's slave interactions |
| Need category | `trade_category_carnx_slaves`, with `levels` for trade expertise |

Some of vanilla's custom localizations list goods by name without a fallback: `GetTradeGood`, `GetTradeGoodCategory`, `GetTradeGoodUnit`, `GetTgfGoodLook`, and `GetTgfGoodNickname`. Others have a fallback that doesn't fit slaves: the singular of `GetTgfGoodIsAre`, `GetTgfGoodIsThat`, `GetTgfGoodItIs`, and `GetTgfGoodItThem`, and the "gatherers" of `GetTgfGoodGatherers`. They can only be replaced as a whole, so CSR overrides them with an added entry for slaves.

Slave characters are still bought, sold, and captured as before, and CSR's own events don't use the good. The good only affects where and at what price they are traded, see [Slave Characters](#slave-characters).

## Slave District

The slave district, `carnx_slave_district`, is a regular district in an extra slot. A static modifier adds the slot, and the same effect builds the district. Its name in game is *Slave Economy*, as it stands for the role of slaves in society, not for a place.

### Origin

A holding gets the district at game start, see [Game Start](#game-start), or from the *Encourage Slavery* decision.

It can't get the district if it already has more regular districts than slots, which `num_districts` and `district_slots` show, or if it has an inactive district, which `num_districts` doesn't count. In both cases the district would be inactive, as a new slot goes to an inactive district first (*tested*). If the settlement shrinks later, the slave district is the first to become inactive, like the last district in vanilla.

### Decisions

Both decisions select a holding of the ruler's domain, and then sync the district, see [Sync](#sync).

| Decision | Without the district | With the district |
| --- | --- | --- |
| *Encourage Slavery* | Adds the slot and the district | Upgrades the main building |
| *Discourage Slavery* | Not available | Rebuilds the district with the main building one level lower, or at level 1 removes the district and then the slot |

Vanilla's UI can't downgrade buildings, so the decisions are the only way to change the main building's level.

Both decisions cost 25 prestige and half the gold cost of the [level](#main-building) that they add or remove.

### AI

The AI uses both decisions to keep each holding near its target level, the [starting level](#game-start) with the current points:

- **Encourage**: in a holding below its target level.
- **Discourage**: where the slave trade is illegal, or the points are 2 below the current level. Without this band, many districts would be removed and added again as prosperity goes up and down around 10.
- **Budget**: only if the gold cost is within the ruler's short-term budget, `short_term_gold`.
- **Personality**: the chance to take *Encourage Slavery* is 50%, and greed raises it and compassion lowers it by up to 50 each, so greedy or callous rulers always take it and compassionate or generous ones never do. CSR's slavery attitudes add or subtract 15, as in its interactions. For *Discourage Slavery*, it's the reverse. It slows the growth of districts, but hardly changes the route share (*tested*).
- **Selection**: AI rulers check the decisions once a year. For them, the widget's `title_valid` also checks the band and the budget, so the engine selects a matching holding (*tested*).

This also restores districts that razing removed. Players decide on their own.

### Main Building

| Level | Other buildings | Gold cost |
| --- | ---: | ---: |
| I | 1 | 50 |
| II | 2 | 100 |
| III | 4 | 200 |
| IV | 7 | 300 |

- **Levels and costs** are the same as for vanilla's main buildings.
- **Needed level**: the lowest level with enough room for the buildings of all [mapped](#mapping) districts, the [entrepot relay](#entrepot-relay), and [Captives](#holdings).
- **Limit**: at most one level above the needed level, so there is room for new districts, but players can't pay for many slots that stay empty.
- **Need**: none, all demand comes from the demand buildings.
- **Queue**: as for any upgrade, players can queue the next level of the main building and of the slave buildings, but it never starts, as their levels only change through the [decisions](#decisions) and the [sync](#sync). Their tooltips say so.

### Game Start

Every holding that has at least one mapped district, an entrepot, or [Captives](#holdings) gets a starting level, the sum of its points minus 3. Below 1, it has no slave district. The main building's limit applies, and if the [slave trade is illegal](#religion), the level is always 0.

| Factor | Condition | Points |
| --- | --- | ---: |
| Culture | [Tolerant](#tolerant-cultures) | 2 |
| Culture | [Slave exporter](#slave-exporters) | 1 |
| Faith | `carn_doctrine_other_slavery_accepted` | 1 |
| Faith | `carn_doctrine_same_slavery_accepted` | 1 |
| Importance | Trade market capital | 1 |
| Settlement size | 4 or more / 7 or more | 1 / 2 |
| Prosperity | 10 or more / 20 or more | 1 / 2 |

Some examples in 867:

| Holding | Culture | Faith | Importance | Size | Prosperity | Level |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Constantinople | 2 | 1 | 1 | 2 | 2 | IV, the highest |
| Kumbi | 3 | 2 | 1 | 1 | 1 | IV, its limit |
| Venice | 2 | 1 | 1 | 1 | 1 | III |
| Aden | 2 | 1 | 1 | 1 | 0 | II |
| A minor tribal holding in Poland | 3 | 2 | 0 | 0 | 0 | II |
| A minor holding in Arabia | 2 | 1 | 0 | 0 | 0 | None |
| A market capital in Germany | 0 | 1 | 1 | 0 | 0 | None |

In later starts, more holdings get the district, as there are more developed holdings.

The setup runs in `on_game_start_after_lobby`, after Carnalitas adds its doctrines to all rites. It first adds the [innovation](#tolerant-cultures) and the [tradition](#slave-exporters) to their cultures, and then the districts.

### Tolerant Cultures

Cultures that tolerate slavery have the *Slave Labor* innovation, `carnx_innovation_slave_labor`, with the `carnx_slavery_tolerant` parameter. The [game start](#game-start) setup checks the parameter for the county's culture.

- **Era**: tribal, so that it works for all cultures and governments.
- **No spread**: its `potential` requires the culture to already have it, so others can't see it or make progress on it.
- **Inheritance**: a divergent culture gets it from its parent, and a hybrid from either parent.
- **Changes**: only effects can add or remove it.

At game start, all cultures with these heritages get it:

| Region | Heritages |
| --- | --- |
| Middle East and North Africa | Arabic, Berber, Egyptian, Iranian, Syriac |
| Mediterranean and Black Sea | Byzantine, Caucasian, Iberian, Latin |
| Sub-Saharan Africa | Akan, Bantu, Central African, East African, Sahelian, Senegambian, Somalian, West African, Yoruba |
| Steppe | Hunnic, Magyar, Mongolic, Tungusic, Turkic |
| Northern and Eastern Europe | Balto-Finnic, Baltic, East Slavic, Goidelic, North Germanic, South Slavic, Ugro-Permian, Volga-Finnic, West Slavic |
| Asia | Austronesian, Burman, Buyeo, Dravidian, Korean, Mon-Khmer |

## Demand Buildings

### Mapping

Each of vanilla's 19 regular and 29 resource districts maps to exactly one group, and several districts can map to the same one.

| Group | Regular districts | Resource districts |
| --- | --- | --- |
| `military` | military, border forts, tribal military, wanua | - |
| `market` | market | - |
| `household` | household, bureaucratic, patrician | - |
| `field` | manor houses, villages, tribal economy | all others (20): crops, livestock, textiles, and plantations |
| `mine` | - | mine, salt, stone |
| `craft` | guild | ceramics |
| `temple` | temple, religious community, mandala | - |
| `entertainment` | entertainment | - |
| `labor` | urban housing, walls, port | forestry, fish, furs, ivory, amber |

Each group has a demand building, `carnx_<group>_demand`, with a slave need. While the need is met, it gives a [bonus](#bonuses) and has [costs](#costs). Slaves come from holdings, yurts, raids, and sieges, see [Supply](#supply).

A holding has at most 6 regular districts and 1 resource district, so its groups always fit in the 7 slots that a district can have next to its main building. With an [entrepot relay](#entrepot-relay), they could need 8, but usually several districts map to the same group.

### Level

A building has 5 levels, like vanilla's regular buildings. Its level is the combined building level of all districts mapped to it, main buildings included, divided by 5 and rounded up, to at most 5. If there are no such districts, there is no building.

| Combined level of the mapped districts | 0 | 1-5 | 6-10 | 11-15 | 16-20 | 21+ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Level | None | I | II | III | IV | V |

A fully built regular district has a combined level of about 24, and a resource district about 30, so a single one can bring its building to level V. In vanilla's history, most districts have a combined level of 1 to 5, so most buildings start at level I and have room to grow.

Each level needs 5 slaves, from 5 at level I to 25 at level V.

### Bonuses

While its need is met, a demand building gives a bonus that vanilla also gives for met needs in similar districts. The amount for each level is half of what vanilla usually gives for a single need in the same districts, mostly for 5 to 10 of a good. It's only half because:

- slaves are only a share of the labor in these institutions;
- the bonus comes on top of the ones from the district's own buildings, which vanilla already balances;
- the slave district doesn't take a slot from any other district.

Each level needs 5 more slaves and adds the same amount again, so at level V the bonus is 2.5 times that of a single vanilla need.

| Group | Bonus |
| --- | --- |
| `military` | `levy_size` |
| `market` | `monthly_commerce_tax` |
| `household` | `monthly_prestige` |
| `field` | `food_supply_add` |
| `mine` | `mining_tax_mult` |
| `craft` | `prosperity_growth` |
| `temple` | `monthly_religious_tax` |
| `entertainment` | `monthly_urban_tax` |
| `labor` | `province_size_baseline_add` |

### Costs

Each level of a building lowers the county control baseline by 0.5 and popular opinion by 1, while its need is met. The costs are in the same modifiers as the bonuses, so a building without slaves costs nothing, and neither does the main building (*tested*).

Vanilla's needs usually give +1 control and +1 popular opinion. Control affects taxes and levies much more than popular opinion, so its cost is half of that, as for the bonuses, while popular opinion's is the same.

In cultures that aren't [tolerant](#tolerant-cultures), the buildings lower popular opinion twice as much, through a `province_culture_modifier` in the need (*tested*). [*Captives*](#holdings) has costs of its own.

The costs push few counties down a popular opinion level, and don't add counties to peasant or populist factions (*tested*).

### Sync

`carnx_sync_slave_district_buildings_effect` takes a province, and sets its relay, *Captives*, and demand buildings to match its districts and main building. It can run any number of times:

1. Remove the building with the lowest priority, while there are more buildings than slots, or while it's no longer needed.
2. Add the missing building with the highest priority, while there are free slots and it's needed.
3. Replace the building with the lowest priority with the missing one with the highest, while the missing one is of a higher priority kind.
4. Upgrade or downgrade each building to its level.

The relay has the highest priority, then *Captives*, and then the demand group with the highest combined level. Downgrading the main building rebuilds the district, so the buildings with the highest priority remain.

A missing relay or *Captives* replaces a demand building, so a holding relays slaves as soon as it has an entrepot, and supplies slaves before it needs them. A missing demand building waits for a free slot, so buildings don't change with every small change of the combined levels.

Where the [slave trade is illegal](#religion), `is_enabled` [disables](#districts-and-buildings) all slave buildings, so they have no need, supply, bonuses, or costs (*tested*). As building [effects](#districts-and-buildings) check their requirements, the sync doesn't run there, and the buildings stay as they are until the trade is legal again, or until the district is downgraded or removed.

The game sends a message for each building that effects add or upgrade. CSR overrides vanilla's `msg_building_done` so that these messages are combined into one, which also applies to all other buildings.

These buildings can only be built while the sync sets a variable on the province, so neither players nor the AI can build them. Vanilla effects that damage a random building, such as raids, skip the slave district, as damage to the other districts already lowers its buildings.

The sync runs:

- after a decision, the game start setup, or a [conversion](#conversion) adds or changes the district;
- on `on_building_completed`, when the holding's buildings change;
- on `yearly_playable_pulse`, for all counties of the ruler, as `on_building_completed` doesn't cover all changes;
- a day after `on_holding_razed`. If the main building was destroyed or the district is inactive, the district and its slot are removed instead.

### Conversion

When a tribal holding is converted, such as to a castle, it keeps its slave district:

1. Before the conversion, the district and its slot are removed, and its level is stored in a province variable. So vanilla fills only its own slots with generated districts. Vanilla also generates buildings by the holding's building levels, which are recalculated without the slave district.
2. A day later, both are added back at that level, if the [decision](#decisions) could add them.

For this, CSR overrides vanilla's `tgp_silk_road_feudalize_holding_effect`, a small effect that only `holding_pre_feudalize_effect` calls.

A few other conversions don't call it, such as when a holding becomes a nomad camp, a temple becomes a city, or an event turns a holding into a temple. The district is then lost, and the extra slot stays, which vanilla then fills with one of its own districts (*tested*). *Encourage Slavery* can only add the district again after *Discourage Slavery* has removed this slot, which the AI rarely does. This is rare, and removing the slot would make the vanilla district inactive, see [Districts and Buildings](#districts-and-buildings).

## Entrepot Relay

Vanilla's entrepot districts pass goods on over long distances. In a holding that has one, the slave district gets a relay building, `carnx_entrepot_relay`, that does the same for slaves:

- **Import-only need**: only slaves imported from other markets can meet it, and they are resold. The amounts are the same as in vanilla's entrepot buildings, from 25 at level I to 200 at level V.
- **Level**: from the entrepot district's combined building level, as for the [other buildings](#level).
- **No origin**: slaves were brought to the Mediterranean and the Middle East from all sides, and a good with an origin can only move away from it. Relays don't trade the same slaves back and forth (*tested*).
- **No costs**: the slaves only pass through, so the relay has no [costs](#costs).

Many of vanilla's 42 entrepots are on historical slave trade routes:

| Route | Entrepots |
| --- | --- |
| Trans-Saharan | Jenne-Jeno, Manan, Sijilmasa, Tunis, Cairo |
| Eastern Europe | Novgorod, Kiev, Constantinople, Samarkand |
| Central Europe | Regensburg, Venice |
| Zanj | Aden, Hormuz, Baghdad |

## Supply

Slaves are supplied where they were captured: in holdings, yurts, raids, and sieges. Holdings supply them through a building of the slave district, and the others through static province modifiers with a `scale`.

### Holdings

A holding with a slave district gets *Captives*, `carnx_captives`, if it's a tribal holding, or a castle or temple citadel of a [slave exporter](#slave-exporters). Its level is that of the holding's main building, and each level supplies slaves:

| Main building | Levels | Others | Slave exporters |
| --- | ---: | ---: | ---: |
| `tribe_01` and `tribe_02` | 2 | 10 per level | 20 per level |
| `castle_01` to `_04` | 4 | None | 20 per level |
| `temple_citadel_01` to `_04` | 4 | None | 20 per level |

- **Gates**: a `province_modifier` supplies 10 per level, and a `province_culture_modifier` 10 more where the culture has `carnx_slave_exporter`. Like all slave buildings, *Captives* is [disabled](#sync) where the slave trade is illegal.
- **Supply first**: *Captives* has a higher priority than the demand buildings, so it takes the only slot of a level I district. It also counts for the [needed level](#main-building), so a holding without mapped districts can get the district for it.
- **Exporter point**: slave exporters get an extra [point](#game-start), so that most of their castles get the district.
- **Bonus and costs**: each 10 slaves give 0.05 `monthly_commerce_tax` and lower the control baseline by 0.5, so slave exporters get both twice. Captives are sold, not put to work, so they lower popular opinion, by 1 per level, only in cultures that aren't [tolerant](#tolerant-cultures).

Main buildings exist from the start and change slowly, so the supply is there from the first year. In later starts, as tribes become feudal, the castles of slave exporters keep up their supply. The [decisions](#decisions) add or remove *Captives* with the district, but its level follows only the main building.

### Slave Exporters

Some cultures sold slaves to others, and supply twice as many slaves per level, also from castles and temple citadels. This covers realms that went on raiding and selling slaves after they stopped being tribal, such as Kanem.

These cultures have the *Slave Traders* tradition, `carnx_tradition_slave_traders`:

- **Parameters**: `carnx_slave_exporter`, and also `carnx_slavery_tolerant`, so a culture that adopts it becomes [tolerant](#tolerant-cultures).
- **Effects**: more loot from raids, but slower cultural acceptance.
- **Requirements**: the slave trade is [legal](#religion) in the culture head's rite. The AI rarely picks it.

*Captives* checks the parameter for the county's culture, and yurts for the culture of their owner, so a holding changes sides when its culture does.

At game start, these cultures get the tradition, even if they don't have a free slot for it (*tested*). Vanilla then blocks them from adding another one for 50 years, so the setup removes this cooldown.

| Cultures | Why |
| --- | --- |
| Akan, Central African, Sahelian, Senegambian, West African, and Yoruba heritages, and Zaghawa | Trans-Saharan slave trade, from south to north |
| Norse, and the Baltic and Balto-Finnic heritages | Slave raids around the Baltic and in the North Sea |
| Norse-Gael | Slave market of Dublin |
| East Slavic and West Slavic heritages, only in starts before 1000 | Rus slave trade to Constantinople and the Volga, and the slave market of Prague, until both declined in the 11th century |
| Bolghar | Slave market of Bolghar on the Volga |
| Khazar, Pecheneg, Cuman, and Kipchak | Steppe slave trade through Itil and the Crimea |
| East African heritage | Baqt, the slaves that Nubia sent to Egypt every year, and the Red Sea slave trade |
| Bantu and Somalian heritages | Red Sea and Zanj slave trade |
| Malay, Javanese, and Bisayan | Slave trade of Srivijaya and Java, and Bisayan raids on the coast of China |

### Slave Trade Hubs

At game start, a few holdings that were centers of the slave trade get the *Slave Trade Hub* province modifier, `carnx_slave_hub_modifier`. It doubles the slaves that the province produces, with `trade_good_carnx_slaves_production_mult`, so it adds nothing where nothing supplies slaves. It's flavor, with a small effect on the [balance](#balance).

| Holdings | Starts | Why |
| --- | --- | --- |
| Dublin | All | Slave market of the Irish Sea |
| Bolghar | All | Slave market on the Volga |
| Kumbi, Gao, and Manan | All | Trans-Saharan slave trade at the capitals of Ghana, Gao, and Kanem |
| Unguja Ukuu | All | Zanj slave trade to the Persian Gulf |
| Hedeby, Kiev, and Itil | Before 1000 | Norse, Rus, and Khazar slave markets |
| Takrur | From 1000 | Trans-Saharan slave trade, after its rulers became Muslim |

### Nomads

Nomad and herder holdings can't have buildings, so nomads supply slaves through their [yurts](#domiciles). A province gets *Steppe Captives*, a modifier that produces 10 slaves for each level of the main building of a yurt there whose owner's rite allows the slave trade, or 20 if the owner's culture is a [slave exporter](#slave-exporters). If there are several such yurts, only one counts, which is rare, as yurts move with their realm capitals.

`carnx_sync_yurt_slaves_effect` removes the modifier everywhere and adds it again where the yurts are, at game start and on `yearly_global_pulse`. It sets each yurt's slaves in a variable of its province, and then adds the modifier where the variable is set, so no province counts a yurt twice. Between syncs, the amounts stay as they were, and the modifier stays where the yurts were, as `on_domicile_moved` fires in every province that a yurt passes.

Nomads have no demand, so this is all surplus.

### Raid and Siege Captives

When a raid delivers its loot, the captives are sold in the raider's capital. Its province gets *Raid Captives*, a modifier that produces slaves for 5 years, 4 for every 10 loot, rounded up, from 4 to 40. When a siege loots a holding, the sieger's capital gets *Siege Captives* in the same way, 4 for each level of the settlement's size, from 4 to 40. Each raid or siege adds its own modifier. Sieges of the province cut this production, as for other goods, and the same holds for *Steppe Captives* (*tested*).

### Balance

Supply is set so that slaves are one of the most traded goods in all starts. Tribal holdings supply most of the slaves, and slave exporters supply the most to others. The targets, from about 30 years after the start:

- **Route share**: slaves are 6% to 12% of the goods on profit routes in all starts.
- **Exporters**: Sub-Saharan Africa is the largest net exporter in all starts.

## Trade Features

Slaves take part in vanilla's other trade features like other goods. CSR overrides categories, triggers, a script value, effects, and custom localizations for them, but no events. Vanilla's other lists of goods, such as `is_breakable_trade_good_trigger` or `county_potential_trade_good_count_value`, already fit slaves.

### Categories

Slaves are in `trade_category_all` and its 4 complements, so they get the same general bonuses and maluses as other goods, such as those of merchant buildings or sieges (*tested*). They are in no theme, as none stands for slave labor. The override is in a file that sorts between vanilla's `00_` and `01_` files, see [Trade Bonuses](#trade-bonuses).

### Merchant Companies

- **Traders**: *Slave Traders*, `merchant_company_carnx_slave_traders_01` to `_06`, is a trader building for slaves in the *Marketplace*, like *Bullion Traders*. It can only be built where the slave trade is legal, see [Religion](#religion). There is no renown building in the *Guilds*, such as *Grain Exchange*, as merchant companies don't produce slaves.
- **Purpose**: the caravaneer purpose also gives +20% expertise gain for slaves, for the caravan trade (*tested*).

### Trade Leagues

A league can focus on slaves, which adds `league_focused_category_carnx_slaves_modifier`, like vanilla's for other categories (*tested*).

### Merchant Events

Generic events can pick slaves, and describe them with CSR's [localizations](#trade-good) (*tested*). Where their texts or effects don't fit, slaves are excluded through these triggers and values:

| Trigger or value | Events |
| --- | --- |
| `gdp_tgf_not_livestock_good_trigger` | 1001, 1015, 1023, 1030, 1037, 1048, 1050 |
| `gdp_tgf_good_fits_imitator_trigger` | 1010 |
| `gdp_tgf_good_fits_sample_trigger` | 1017 |
| `gdp_tgf_good_fits_display_trigger` | 1032 |
| `gdp_tgf_good_fits_packing_trigger` | 1036 |
| `gdp_tgf_fledgling_buy_market_trigger` | 1014 |
| `gdp_tgf_study_expertise_level_value` | 1021 |
| `gdp_tgf_renowned_in_category_trigger` | 1022 |
| `gdp_tgf_stranger_holder_market_trigger` | 2018 |

The last four exclude slaves only in their events, which pick their goods through triggers in the event file. Only 1014 uses the first, and the other three read a temporary scope that only their event saves before using them.

- *Ask the Old Hands* (1014) would pack slaves. It can't use a market where the route buys them.
- *Know the Goods* (1021) and *Trading Names* (1022) would give no curio or nickname for slaves. Slaves never count as studied or renowned in them (*tested*).
- *Have You Herd* (2018) would pick slaves as livestock, since `gdp_tgf_not_livestock_good_trigger` excludes them. It can't use a market where the merchant's routes trade them.

Other events keep slaves, although their texts fit them less well:

- *Portrait of Wealth* (1043) and *Goods from Home* (1049) have no variants for other goods in vanilla either, such as horses.
- *Dreams of Profit* (1005) and *An Heir in the Making* (1009) have variants for livestock, but pick their good through `gdp_tgf_setup_good_effect`, which 4 events with fitting texts share.
- *Wrong Measure* (1018) excludes livestock, but its triggers call no shared trigger after saving their temporary scopes.

`gdp_tgf_add_category_modifier_effect` gives slaves the same modifiers as other categories (1031, 1033) (*tested*).

## Religion

The slave trade is illegal in a rite where the doctrines of Carnalitas make slavery of both the same and other faiths a crime, so that a custom faith with only one of them trades as usual. Such a rite has no demand, supply, or relay, as its slave buildings are [disabled](#sync), its raiders and siegers bring no captives, and the yurts of its rulers supply no slaves. Rites that only shun slavery trade as usual.

If slavery content is disabled in the game rules, Carnalitas removes these doctrines from all rites, so no rite makes slavery a crime and the check passes. All features must therefore also check the `carn_slavery_content` rule.

## Slave Characters

The trade good and slave characters stay separate. A few one-way links let the trade good decide where and at what price slave characters are traded, without either system depending on the other.

### Slave Markets

Adventurers and merchants can buy and sell slaves while visiting a holding with a slave market. Besides the holding's prosperity, size, trade districts, and rank, the holding has a slave market if its province has:

- a *Slave Market*, *Slave Entrepôt*, or *Captives* building;
- *Raid Captives*, *Siege Captives*, or *Steppe Captives*;
- a domicile with *Slave Traders*.

These replace the tribal *Feast Halls* and *Wantilan* districts, the estate *Market*, and the *Trade Yurt* as conditions.

### Local Prices

Slave prices depend on the slaves in the market where the other party of the deal is: the buyer or the seller who doesn't start it, as for the government factor. Each unit of surplus makes them 0.2% lower, and each unit of unmet need 0.2% higher, up to 100 units, so by at most 20%. Buying and selling prices change alike, and the price breakdown shows it as *Local Market*. Without a market, such as at sea, prices don't change.

### Merchant Prices

A merchant whose trade routes carry slaves, not counting commission routes, gets better prices, like the *Slave Trader* attitude: 10% lower when buying and 10% higher when selling. Both stack. The price breakdown shows them as *Buyer Trade Routes* and *Seller Trade Routes*.

## Rejected Alternatives

| Alternative | Why not |
| --- | --- |
| Slave needs in vanilla buildings | Needs overrides of each building |
| CSR buildings in vanilla districts | Full districts have no free slots, and each district needs an override |
| Specialized buildings, such as slave mines, plantations, or galley pens | They compete with vanilla's buildings, and suggest that only slaves did that work |
| A special, entrepot, or other non-regular slot | Vanilla uses them in exactly the provinces where they matter |
| A relay in vanilla's entrepot district | Needs an override, and takes slots from vanilla's buildings |
| An origin for the good | Any single point blocks some of the historical routes between entrepots |
| Several slave goods, each with its own origin | Every need and supply would have to handle all of them |
| A need of the main building | It took much of a small supplier's surplus, and a need has no gate to exclude suppliers |
| Lower costs for tolerant cultures | They hold almost all slave buildings, so the costs would be lower almost everywhere |
| Costs of the main building | They applied also without slaves, so where demand was unmet, which is most districts in later starts, a district cost more than it gave |
| Raising `MAX_DISTRICTS` | Not needed for one extra slot, and it's a global value that may conflict with other mods |
| Building the main building's levels in the UI | Vanilla's UI has no downgrade |
| Vanilla's culture parameters for slave exporters, such as that of *Practiced Pirates* | They don't match our list, and the one for pirates would add the castles of cultures such as the Sindhi |
| A list of heritages for tolerant cultures | Not shown in the game, and can't change |
| A tradition for tolerant cultures | Most cultures would have it, and it takes one of a few slots |
| A culture pillar for tolerant cultures | The types of pillars are fixed, and a parameter in vanilla's heritages needs overrides |
| One building with both a need and production, switched by culture | Needs several "none of these parameters" gates, and a need takes only one |
| Supply buildings in the slave district, for military, market, and port districts | Districts grow over decades, so supply was low in later starts, and exporters' castles, such as Ghana's, have few such districts |
| Supply from all castles | Far more supply than need |
| A supply modifier for holdings, outside the slave district | No bonus or costs, and the decisions don't change it |
| The sync removes the slave buildings where the slave trade is illegal | The costs in the culture blocks of *Captives* would stay until the sync |
| A supply level for each holding, with its own decisions | A second pair of decisions and AI targets, for a small gain |
| Field demand as supply for slave exporters | The Sahel also used slaves in its fields, and the supply would far exceed the need |
| Potential trade goods for slave exporters | A fixed list of counties that no effect can change |
| Restarting lost districts automatically, with the game start logic | It can't tell them from districts that players have removed, and razed holdings would get them back for free |
| A new merchant company purpose | The tracks of the merchant trait and many features are tied to vanilla's purposes by name |
| A slave building in trade posts | Needs an override of the district, and takes a slot from vanilla's buildings for a small bonus in one market |
| Slaves in an existing trade post building | Needs overrides of all its levels, and doesn't fit its goods |
| Points for entrepots, and for the realm capitals of kings | The route share needs neither |
| A supply bonus for market capitals | The route share doesn't need it |
| An AI check of the market's unmet need | The band is enough, and it would only add complexity |
| Yurt supply from a building other than the main one, such as the raiding ones | The AI almost never builds the raiding ones, and the ones that it builds don't fit captives |
| Yurt supply only for independent rulers | Vassals own many of the yurts, and later starts, where yurts matter most, can't spare their supply |
| Bonuses or maluses of the *Slave Labor* innovation | It only marks tolerant cultures, and the district already has its own |
| Blocking the queue of slave buildings in the UI | Needs an override of vanilla's county view, a large GUI file that other mods often override |
| Overrides of merchant events | Copies of large vanilla events, to be updated with the game |
| Generic texts for merchant events | They change vanilla's texts for all goods, in all languages |

## Vanilla Overrides

| File | Overrides |
| --- | --- |
| `common/customizable_localization/zzz_carnx_gdp_custom_loc.txt` | The custom localizations that list goods by name, see [Trade Good](#trade-good) |
| `common/laws/zzz_carnx_00_realm_laws.txt` | `company_purpose_caravaneer`, see [Merchant Companies](#merchant-companies) |
| `common/messages/zzz_carnx_01_domain_messages.txt`, `localization/english/replace/zzz_carnx_messages_l_english.yml` | `msg_building_done`, see [Sync](#sync) |
| `common/script_values/zzz_carnx_gdp_merchant_values.txt` | `gdp_tgf_study_expertise_level_value`, see [Trade Features](#trade-features) |
| `common/scripted_effects/zzz_carnx_00_building_effects.txt` | `destroy_random_building_variable_effect`, see [Sync](#sync) |
| `common/scripted_effects/zzz_carnx_10_dlc_tgp_silk_road_scripted_effects.txt` | `tgp_silk_road_feudalize_holding_effect`, based on Unop's version, see [Conversion](#conversion) |
| `common/scripted_effects/zzz_carnx_gdp_merchant_scripted_effects.txt` | `gdp_tgf_add_category_modifier_effect`, see [Trade Features](#trade-features) |
| `common/scripted_effects/zzz_carnx_gdp_republic_effects.txt` | `gdp_apply_league_focused_category_modifier_effect` and `gdp_clear_league_focused_category_modifiers_effect`, see [Trade Leagues](#trade-leagues) |
| `common/scripted_triggers/zzz_carnx_gdp_merchant_triggers.txt` | The 8 triggers that exclude slaves from merchant events, see [Trade Features](#trade-features) |
| `common/trade/trade_good_categories/00_zzz_carnx_trade_good_categories.txt` | `trade_category_all` and its 4 complements, see [Categories](#categories) |

## Future Work

Further links between the trade good and slave characters, each self-contained like those in [Slave Characters](#slave-characters):

- **Court positions**: slave court positions could get a bonus from the slave district's buildings in the capital, such as *Mameluke Captain* from *Slave Soldiers*, and *Slave Concubine* and *Slave Eunuch* from *Household Slaves*, when their need is met.
- **Slavery attitudes**: the attitudes could give bonuses or maluses to slave districts or merchant companies, such as more supply income or slave expertise gain for the *Slave Trader*, and less for the *Liberator*.
- **Merchant events**: CSR's own merchant events could use slaves as the good. For example, a trader on a route that carries slaves brings a notable captive, a real character, whom the merchant can buy, free, or pass on. Such events are outside vanilla's pool of generic events, so they need no overrides.
- **Slave revolts**: events could lower the control or popular opinion of counties with a slave district, more so with high-level demand buildings, and push them toward the peasant faction.

## Notes

Working notes for continuing the work. They are not part of the design.

### Next Steps

- **Observer games**: games from 867 and 1178 with [Captives](#holdings) and the changes below, to check the [balance](#balance) targets and the [yurt sync](#nomads), and a new game from 1066 after the [tenth](#observer-games). The [slave exporters](#slave-exporters) and [hubs](#slave-trade-hubs) of the 1178 start need a review.
- **Fewer exporters**: remove the [tradition](#slave-exporters) from cultures whose surplus can't reach the need, such as the West African, Central African, Akan, Yoruba, and Senegambian heritages, to be agreed. In the tenth game, these cultures left 91% to 100% of their *Captives* supply unused, so this mostly removes unused surplus. The steppe cultures stay, as their yurt supply is mostly traded.
- **Castles of tolerant cultures**: *Captives* also in the castles and temple citadels of [tolerant](#tolerant-cultures) cultures that aren't slave exporters, with 5 slaves per level of the main building. *Captives* now supplies 10 per level in any holding, so this amount needs its own gate. In the 1107 save of the tenth game, about 840 such holdings with a slave district would supply about 8200 more slaves, mostly where the need is unmet: Byzantium, Persia, Arabia, Italy, Spain, West Slavia, and the Maghreb. Unmet need would fall from about 18100 to about 11200, if the new supply meets the need in its own market.
- **Relays at slave trade sites**: relays also at historical sites of the slave trade, such as the edges of the Sahara (Awdaghost, Walata, Timbuktu, Awjila, Tripoli, Dongola), Mediterranean ports (Venice, Pisa, Marseille, Alexandria, Constantinople), and the Pontic steppe and the Volga (Kiev, Novgorod, Itil, Azov). Their level follows the holding's main building, from 25 at level I to 150 at level IV, like *Captives*, not the entrepot district. Whether vanilla's entrepots keep their relays is open.
  - **Sites**: a relay fills only where its market already meets its own need, as import-only needs come last, see [Entrepots](#entrepots). In a surplus market, its resale only adds to the surplus. So sites in markets with unmet need or a large surplus get no relay, and neither do sites with *Captives*, which are mostly hubs and exporter holdings.
  - **Estimate**: in the 1107 save, 25 of about 60 sites checked met their own need, with a capacity of about 1300, and would move about 700 to 1200 slaves. With the castles of tolerant cultures, 9 more sites would meet their need.
- **Reserved slot**: the main building gets one more slot at each level, 2, 3, 5, and 7, which only a relay or *Captives* can use, and never both. Without them, it stays empty. Which one a holding with both an entrepot and *Captives* gets, such as Manan, is open. Then supply buildings never take a slot from a demand building, and the sync's priorities and the [needed level](#main-building) only weigh demand buildings against each other. A building can't bring its own slot, see [Districts and Buildings](#districts-and-buildings).
  - **Level IV** keeps 7 slots, the engine's maximum, so there demand gets 6 slots with a relay or *Captives*. In the 1107 save, 28 districts were at level IV.
  - **Estimate**: in the 1107 save, up to 624 districts would get a demand building back, with up to 5900 more need. About 4400 of it is in markets with unused surplus, as *Captives* is mostly in tribal and exporter holdings, so unmet need would only grow by about 1600. If demand buildings could also use the slot, need would grow by up to 17500 more.
  - **Combined**: with the castles of tolerant cultures, the relays, and the reserved slot, unmet need in the 1107 save would fall from 59% to about a third of the need.
- **Docs**: README, CHANGELOG, and `misc/files.md`, including the [overrides](#vanilla-overrides), and the texts in the other languages.

### Testing

- **Console**: levels II and higher of the main building and all slave buildings can only be built while `carnx_syncing_slave_district` is set on the province, so console tests that change them must set it first. To simulate razing in a province, first downgrade the main building to level I, as other levels leave the district without one, and then fire the on_action:
  ```
  effect province:1995 = { set_variable = carnx_syncing_slave_district every_built_regular_district = { limit = { has_building_or_higher = carnx_slave_district_01 } downgrade_building_effect = carnx_slave_district_01 } remove_variable = carnx_syncing_slave_district }
  effect province:1995 = { save_scope_as = province } trigger_event = { on_action = carnx_on_holding_razed }
  ```
- **Observer games**: save every 10 years, check the saves, and keep each game's `error.log`, which the next game overwrites. Run them in debug mode, as the yearly statistics and the decisions are only logged then. The yearly statistics count the markets' need without local use, so it's lower than the need below. Each new game starts with different random vanilla buildings, so compare districts only within a game.
- **Played characters**: to play a character from an observer game, use *Switch Character*. After the console's `play`, decisions such as *Set League Focus* can't be taken.
- **Save checks**, with throwaway Python scripts on the unpacked `gamestate`:
  - districts and buildings against the [game start](#game-start) points and the [mapping](#mapping), and buildings that wait for a slot;
  - holdings that changed type or lost the district since the previous save, slots without a district, and districts without a main building;
  - market totals of slaves (need, import-only need, production, surplus, imports), routes that carry slaves, prices, and loops;
  - *Captives* against the main building, culture, and faith, and the yurt supply against the yurts of owners whose rite allows the slave trade, in saves from soon after 2 January;
  - the popular opinion of counties with and without the district, which the save stores as `opinion_of_liege` in `county_manager`, faction members, and the met needs of demand buildings.

### Observer Games

The first game, from 867 to 897, lost all 38 districts of converted tribes, which led to the [conversion](#conversion) override. The second game, with the fixes:

| Year | Districts | Supply | Demand | Waiting supply | Traded | Routes with slaves |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| 877 | 1501 | 8400 | 9725 | 1240 | 2046 | 105 of 899 |
| 887 | 1497 | 8800 | 10030 | 4200 | 2545 | 129 of 964 |
| 897 | 1496 | 9320 | 10310 | 7160 | 2659 | 128 of 1025 |

The third game, with the [trade features](#trade-features):

| Year | Districts | Supply | Demand | Waiting supply | Traded | Routes with slaves |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| 877 | 1501 | 8440 | 9480 | 920 | 2234 | 109 of 872 |
| 887 | 1496 | 9000 | 9775 | 4000 | 2306 | 120 of 941 |
| 897 | 1490 | 9400 | 10055 | 6800 | 2363 | 129 of 1005 |

Supply and demand are those of the buildings, without raids and the relays' import-only need. Waiting supply is that of supply buildings that wait for a slot.

- **Conversions**: 28 of 32 converted holdings kept the district. Two became temples, 3166 through `bp2_yearly.1065` and 3856 probably too. Cabardinia (603) was razed and became a nomad camp. Thurso (1707) became a castle, and its slot was removed, but the district was not restored, and it also lost its resource district. Thurso is not the county capital.
- **Razing**: removed 3 districts with their slots, without leaving broken districts.
- **Other**: 13 to 23 districts are inactive at any time. Raids bring about 390 slaves at any time. Prices stay at about 0.081 to buy and 0.103 to sell.
- **Third game**: the balance is the same as in the second, and every slave district has the buildings that the [sync](#sync) gives it. In 897, the markets produce 9814 slaves for a need of 7415, but routes export only 2363 of the surplus of 6273, and most unmet need is in markets without slave production.
- **Merchants**: in 897, *Slave Traders* is the second most common trader building, 11 of 71 after 13 *Clothes Traders*, which may be too many for a single good. Slaves are also the second most common company expertise, in 121 of 521 companies. All owners of *Slave Traders* have rites that allow the slave trade. No league focuses on slaves.

The fourth game, with the current [game start](#game-start) points, supply of 20 per level, and the [AI](#ai). From 897, the [sync](#sync) also replaced buildings of a lower kind:

| Year | Districts | Production | Need | Waiting supply | Exported | Route share |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| 877 | 1451 | 3864 | 9060 | 380 | 880 | 6.5%, 4th |
| 887 | 1471 | 3957 | 9485 | 2000 | 1011 | 7.3%, 4th |
| 897 | 1539 | 4243 | 10035 | 3620 | 1116 | 6.1%, 5th |
| 907 | 1567 | 9287 | 9135 | 40 | 2147 | 6.9%, 4th |
| 917 | 1636 | 10444 | 9685 | 60 | 2536 | 7.5%, 3rd |
| 927 | 1715 | 11506 | 10515 | 120 | 2781 | 7.2%, 3rd |

Production and need are the markets' totals, with raids and relays. The route share is that of slaves among the goods on profit routes, and its rank among all goods.

- **Start**: in 867, 1446 holdings got the district, with a production of 3512 for a need of 8805.
- **Waiting supply**: until 897, it grew with the tribes' new military districts. The replacement then raised production to 7300 within a year, and the route share followed over several years. After 907, production and need both grew by about 1% a year.
- **AI**: from 907, it took about 10 decisions a year, all in holdings within the band. From 897 to 907, the decision costs logged errors, which probably blocked most AI decisions, as it took only 36. In 927, about 50 holdings were in the band, as their holders lacked the gold or the short-term budget.
- **Fixes**: adding the district failed in holdings with an inactive district, see [Origin](#origin), and random building damage failed in the slave district, see [Sync](#sync).
- **Other goods**: in 927, textiles led with 11.5%, followed by incense with 9.0%, and salt was 4th with 7.0%.

The fifth game, from 867, adds [captives](#raid-and-siege-captives) from sieges and the [yurt supply](#nomads), with captives at half their current amount. The sync replaces buildings from the start:

| Year | Districts | Production | Yurts | Need | Exported | Route share |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| 877 | 1449 | 9988 | 5240 | 8995 | 1777 | 9.1%, 3rd |
| 887 | 1463 | 11436 | 4680 | 8770 | 2354 | 10.4%, 2nd |
| 897 | 1503 | 13209 | 4500 | 8930 | 2467 | 9.9%, 2nd |
| 907 | 1561 | 15475 | 5120 | 9240 | 2566 | 9.4%, 2nd |

- **Share**: highest at 11.4% in 889, then about 9.5% from 900, as other goods gained routes. Textiles led with 12.5% in 907.
- **Surplus**: production grew by about 200 a year, mostly from military supply districts, but after 897 exports stayed at about 2500 and unmet need at about 46%. So routes, not supply, limit the trade.
- **Yurts**: a third to a half of the supply. Their markets left almost all of it unsold, and had 16% of the routes with slaves in 907.
- **Captives**: raids and sieges brought about 6% of the supply, with most modifiers at the lowest amount, which led to doubling them. Each siege that looted added its captives.

The sixth game, from 1066, with the same code:

| Year | Districts | Production | Yurts | Need | Exported | Route share |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| 1068 | 2184 | 6479 | 4660 | 17350 | 559 | 2.3%, 15th |
| 1077 | 2202 | 9203 | 6080 | 19210 | 1911 | 5.1%, 5th |
| 1087 | 2365 | 10975 | 6380 | 22625 | 3063 | 5.9%, 5th |
| 1097 | 2521 | 13226 | 6880 | 26100 | 3867 | 7.5%, 3rd |
| 1107 | 2675 | 13594 | 6580 | 29385 | 3859 | 8.1%, 2nd |

- **Without yurts and siege captives**, an earlier game from 1066 reached only 3.0% (13th) in 1077, and about 5% (5th) in 1097 and 1107, with a production of 6800 in 1107.
- **Yurts**: 47% to 64% of the supply, and their markets exported 78% of the slaves in 1068, and 42% to 60% later, as few holdings supply them. Military supply districts produced only 2480 in 1068.
- **Need** grew by about 1.4% a year, faster than production, which levelled off at about 14000, so unmet need rose to 79%. In 1107, textiles led with 13.3%, and salt fell to 4th with 6.8%.

The seventh game, from 1178, with the doubled captives:

| Year | Districts | Production | Yurts | Need | Exported | Route share |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| 1180 | 3405 | 7389 | 5040 | 40965 | 1793 | 3.8%, 9th |
| 1190 | 3460 | 10662 | 6320 | 47085 | 2657 | 4.0%, 9th |
| 1200 | 3514 | 12752 | 7000 | 53470 | 3745 | 4.1%, 9th |
| 1210 | 3576 | 14755 | 8780 | 57925 | 4976 | 4.3%, 7th |
| 1220 | 3609 | 17957 | 10120 | 63585 | 6357 | 4.4%, 7th |

- **Share**: 2.7% in 1179, then 3.7% to 4.4%, rising slowly. In 1220, 204 of 1626 profit routes carried slaves, more than in the other starts, but the goods on all routes were twice as many as in 1107. Textiles led with 9.7%, and slaves trailed salt, 6th, by 0.4 points. More captives would raise all starts alike, as sieges and raids are about as common as in the other starts.
- **Yurts**: 54% to 64% of the supply, and their markets exported 57% to 69% of the slaves. Military supply districts produced 2740 in 1180 and 7040 in 1220. Captives were 8% to 11% of the supply from 1190. Vassals owned 79% of the yurt levels in 1220, against 42% in 907 and 26% in 1107.
- **Double counting**: in 1210 and 1220, 14 and 22 provinces counted their yurt twice, which added 560 in 1210, see [Domiciles](#domiciles). A reload cleared all of them, which led to the new [yurt sync](#nomads).
- **Need** grew by about 1.1% a year, slower than production, so unmet need fell from 91% to 84%.

Costs, from the saves of 907, 1107, and 1220, with the former costs of the main building, -3 control and popular opinion per level:

- **Popular opinion**: the costs pushed 4% to 8% of the counties with a level I district down a popular opinion level, and 11% to 20% with level II. In all groups, 1% to 3% of the counties were in peasant or populist factions, with or without the district. Tolerant cultures held 90% to 99% of the districts, 99.4% to 100% of the supply buildings, and 94% to 99% of the demand buildings.
- **Control**: 75% to 83% of the counties were below 50 control, where each point costs 1% to 2% of all taxes and levies, against about 0.1% for a point of popular opinion.
- **Met needs**: 53% of the demand buildings in 907, 26% in 1107, and 20% in 1220. 37% to 79% of the districts had neither supply nor a met need, depending on start and level.

The eighth game, from 867 to 1050, with the doubled captives and the new [yurt sync](#nomads), the former costs of the main building, and without the AI's [personality](#ai):

| Year | Districts | Production | Yurts | Need | Exported | Route share |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| 890 | 1480 | 13485 | 5540 | 8985 | 2263 | 10.9%, 2nd |
| 930 | 1772 | 20295 | 7020 | 11280 | 4951 | 11.2%, 1st |
| 970 | 2071 | 23060 | 7560 | 15760 | 6183 | 11.7%, 1st |
| 1010 | 2148 | 21179 | 7280 | 18780 | 7020 | 10.8%, 1st |
| 1050 | 2464 | 18887 | 5620 | 26300 | 9307 | 9.9%, 1st |

- **Share**: by the yearly statistics, 11.2% on average from 897 to 989, above 11% in 74 of 93 years, with a high of 12.1%. Then 10.9% from 990 to 1034, falling to 9.8% in 1043. Slaves led from 910, as textiles fell from 15.3% in 868 to 8.0% in 1050.
- **Supply**: production peaked at about 23500 around 990. Military supply districts gave 56% to 63% of it, about 12000 from 950, and captives 4% to 6%. The yurts that supply slaves fell from 242 in 890 to 142 in 1050, while yurts without an owner grew from 89 to 1356.
- **Need** grew all game, faster than production from 970, so production fell below it at about 1020.
- **Discouraging**: around 991, the Roman Rite made slavery of other faiths a crime, and the AI removed about 180 districts in the next 9 years, 132 of them by 993.
- **Yurt sync**: exact in the saves from soon after 2 January. Those from 1 January are from before that year's sync.
- **Leftover slots**: 1 province had the extra slot without the district in 890, 4 in 970, and 8 in 1050, all temples, and vanilla districts filled them. Province 102 kept its leftover slot from 890 to 1050.
- **Errors**: none from the slave trade. From the 950s, `carnx_get_template_character_effect` logged about 10000 `capital_province` errors a decade, for rulers without a capital, which led to `capital_province ?=` there. `error.log` ended in July 1043, at 51 MB.

The ninth game, from 867 to 907, with all changes, including the AI's [personality](#ai) and the new [costs](#costs):

| Year | Districts | Production | Yurts | Need | Exported | Route share |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| 877 | 1444 | 10478 | 5500 | 8795 | 1496 | 9.7%, 3rd |
| 887 | 1449 | 12140 | 5040 | 8805 | 2141 | 12.0%, 1st |
| 897 | 1492 | 14207 | 4940 | 9055 | 2561 | 11.9%, 1st |
| 907 | 1547 | 16499 | 5900 | 9395 | 2659 | 10.8%, 1st |

- **Personality**: the AI took 142 decisions to encourage slavery by 907, against 209 in the eighth game, and the first ones only in 879, as the rulers who took them early in the eighth game were generous or lacked gold. By the yearly statistics, districts grew by 114 instead of 160 from 877 to 907, but production was about the same in 907, at about 16700.
- **Share**: 12.0% on average from 881 to 897, against 11.3% in the eighth game, with more slaves on about as many routes, and then 10.8% to 11.1% from 900, as in the eighth game. From 897 to 907, both averaged about 11%. Slaves led from 887, with textiles 2nd at 10.5% in 907.
- **Costs**, in 907: 923 counties had costs, almost all in tolerant cultures, of 1.5 popular opinion and 0.8 control on average. They pushed about 2% of them down a popular opinion level, and about 5% below 0. 2.1% of them were in peasant or populist factions, against 3.1% to 3.4% of the tolerant counties without costs. 87% of them were below 50 control, and 57% of the demand buildings had their need met.
- **Yurt sync**: exact in 907. No errors from the slave trade.

The tenth game, from 1066 to 1107, with [Captives](#holdings), the [slave trade hubs](#slave-trade-hubs), and the [legality](#religion) check:

| Year | Districts | Production | Yurts | Need | Unmet | Exported | Route share |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 1067 | 2317 | 23541 | 1950 | 17090 | 75% | 739 | 2.7%, 15th |
| 1077 | 2332 | 27771 | 3660 | 19645 | 56% | 4229 | 10.5%, 2nd |
| 1087 | 2440 | 27841 | 3800 | 23150 | 57% | 4883 | 10.1%, 2nd |
| 1097 | 2588 | 27745 | 4000 | 27150 | 59% | 5545 | 10.7%, 2nd |
| 1107 | 2709 | 28182 | 4250 | 30565 | 59% | 6303 | 11.1%, 2nd |

Unmet is the share of the need that the markets don't meet.

- **Design checks**: in all saves, *Captives* matched the main building, the culture, and the faith of every holding, and the hubs and exporters were as intended. An earlier game from 1066 showed that Zawila has no slave district, so it was dropped from the hubs.
- **Doctrines**: in that earlier game, the historical slavery doctrines submod gave Shugendō and Ari, which split off on 15 September 1066, the reverse of their historical doctrines: slavery of the same faith accepted, and of other faiths a crime. The submod now seeds new faiths and rites by religion family too, and both historical doctrines submods check the content rules. In this game, every rite had its doctrines.
- **Share**: 2.7% in 1067, as the setup runs a day after the start, and then 10.1% to 11.1%, 2nd after textiles, within the target. In 1107, textiles led with 12.1%, and slaves were also 2nd by traded volume, with 7.0% after wood's 7.9%.
- **Supply**: production stayed at about 28000 from 1077, as main buildings change slowly. *Captives* gave 75% to 78% of it, 63% to 65% from slave exporters, yurts 13% to 15%, and raids and sieges 9% to 11%.
- **Need** grew by about 1.5% a year, so unmet need grew from 11000 to 18100, while about 22000 of the surplus stayed unused.
- **Distribution**: slaves lacked routes to the need, not supply. In 1107, the unused surplus was in Guinea, Kanem-Bornu, Mali, Scandinavia, Mongolia, Abyssinia, and Nusantara, and the unmet need in Persia, Byzantium, Arabia, Spain, Italy, West Slavia, and the Maghreb. Only 13% of the unmet need had unused surplus within 20 provinces, against 53% for salt, although slaves already traveled the farthest of all goods, a median of 21 provinces. Slave exporters left 70% of their *Captives* supply unused, and the Yoruba, Central African, Akan, West African, and Senegambian heritages 91% to 100%.
- **Exporters**: the steppe was the largest net exporter from 1077, with 1100 to 1700, against 1000 to 1400 from Sub-Saharan Africa, almost all from Abyssinia and Azania. West Africa exported almost nothing, so the exporter target was missed.
- **Relays**: of the 21 relays whose market met its own need, only 10 filled, with 20 to 25 of their 25 each. Those in surplus markets only added to the surplus, such as Jenne-Jeno with 118 unsold, and those in markets with unmet need stayed empty.
- **Errors**: none from the slave trade. Elsewhere in CSR, `carnx_is_unavailable_slave_trigger` compared an army with a character, when vanilla's `raiding.0014` called it with an army as root.
