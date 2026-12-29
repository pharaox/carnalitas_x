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
| Expertise | +0.1% sell price per level, and milestones like vanilla's: every 5 levels as for alcohol, every 10 levels -10 days per abduction phase, and every 25 levels +5% trade route length |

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

| Level | Slots | Demand buildings | Gold cost |
| --- | ---: | ---: | ---: |
| I | 2 | 1 | 50 |
| II | 3 | 2 | 100 |
| III | 5 | 4 | 200 |
| IV | 7 | 6 | 300 |

- **Levels and costs** are the same as for vanilla's main buildings.
- **Reserved slot**: one slot at each level is only for the [relay](#entrepot-relay), or else the [supply building](#holdings), so supply never takes a slot from demand. Without either, it stays empty. Level IV has 7 slots, the engine's maximum.
- **Needed level**: the lowest level with enough demand slots for the buildings of all [mapped](#mapping) districts, and at least I for a relay or the supply building.
- **Limit**: at most one level above the needed level, so there is room for new districts, but players can't pay for many slots that stay empty.
- **Need**: none, all demand comes from the demand buildings.
- **Queue**: as for any upgrade, players can queue the next level of the main building and of the slave buildings, but it never starts, as their levels only change through the [decisions](#decisions) and the [sync](#sync). Their tooltips say so.

### Game Start

Every holding that has at least one mapped district, an entrepot, a [slave trade site](#slave-trade-sites), or the [supply building](#holdings) gets a starting level, the sum of its points. Below 1, it has no slave district, except at a slave trade site, which gets at least level I. The main building's limit applies, and if the [slave trade is illegal](#religion), the level is always 0.

| Factor | Condition | Points |
| --- | --- | ---: |
| Culture | Not [tolerant](#tolerant-cultures) | -2 |
| Culture | [Slave exporter](#slave-exporters) | 1 |
| Era | Early, high, and late medieval, each | -1 |
| Faith | `carn_doctrine_other_slavery_accepted` | 1 |
| Faith | `carn_doctrine_same_slavery_accepted` | 1 |
| Importance | Trade market capital | 1 |
| Settlement size | 4 or more / 7 or more | 1 / 2 |
| Prosperity | 10 or more / 20 or more | 1 / 2 |

Some examples in 867:

| Holding | Culture | Era | Faith | Importance | Size | Prosperity | Level |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Constantinople | 0 | -1 | 1 | 1 | 2 | 2 | IV, the highest |
| Kumbi | 1 | 0 | 2 | 1 | 1 | 1 | IV, its limit |
| Venice | 0 | -1 | 1 | 1 | 1 | 1 | III |
| Aden | 0 | -1 | 1 | 1 | 1 | 0 | II |
| A minor tribal holding in Poland | 1 | 0 | 2 | 0 | 0 | 0 | III, or its limit |
| A minor holding in Arabia | 0 | -1 | 1 | 0 | 0 | 0 | None |
| A market capital in Germany | 0 | -1 | 1 | 1 | 0 | 0 | I |

The era points make the [AI](#ai) grow fewer and smaller districts as cultures advance, both in later starts and during a game, so that the need grows less. A culture that enters a new era loses a point, so its districts stop growing, but the AI's band keeps them.

The setup runs in `on_game_start_after_lobby`, after Carnalitas adds its doctrines to all rites. It first adds the [innovation](#tolerant-cultures) and the [tradition](#slave-exporters) to their cultures, marks the [slave trade sites](#slave-trade-sites), and then adds the districts.

### Tolerant Cultures

Cultures that tolerate slavery have the *Slave Labor* innovation, `carnx_innovation_slave_labor`, with the `carnx_slavery_tolerant` parameter. The [game start](#game-start) setup checks the parameter for the county's culture.

- **Era**: tribal, so that it works for all cultures and governments.
- **No spread**: its `potential` requires the culture to already have it, so others can't see it or make progress on it.
- **Inheritance**: a divergent culture gets it from its parent, and a hybrid from either parent.
- **Changes**: only effects can add or remove it.

At game start, all cultures with these heritages get it. Some heritages gave up slavery in our period, and only get it in the earlier starts:

| Region | Heritages |
| --- | --- |
| Middle East and North Africa | Arabic, Berber, Egyptian, Iranian, Israelite, Syriac |
| Mediterranean and Black Sea | Byzantine, Caucasian, Iberian, Latin |
| Sub-Saharan Africa | Akan, Bantu, Central African, East African, Sahelian, Senegambian, Somalian, West African, Yoruba |
| Steppe | Hunnic, Magyar, Mongolic, Tungusic, Turkic |
| Europe | Balto-Finnic, Baltic, East Slavic, South Slavic, Ugro-Permian, Volga-Finnic; Brythonic, Goidelic, North Germanic, West Germanic, and West Slavic before 1178; Central Germanic and Frankish before 1066 |
| Asia | Austronesian, Burman, Buyeo, Dravidian, Indo-Aryan, Korean, Mon-Khmer, Qiangic, Tai, Tibetan, Viet; Chinese and Japonic before 1066 |

The list in `carnx_is_slavery_tolerant_historical_trigger` names all of vanilla's heritages, with the ones that aren't tolerant in comments: Albanian, Vlach, Ainuic, Hmongic, Nivkh, and Tocharian. RICE's own heritages have no counties at any start, so they need no entry. Other mods that add heritages with counties need an override of the trigger.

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

Two groups are only for some faiths, by the province's faith, and only with the historical universe rule. Elsewhere, the next group takes the slot:

- **`military`**: Islam, for slave soldiers such as mamluks and ghilman.
- **`temple`**: Hinduism, Buddhism, Taoism, and Zoroastrianism, for temple slaves.

A holding has at most 6 regular districts and 1 resource district, so it could need 7 demand buildings, one more than the 6 demand slots of level IV, but usually several districts map to the same group.

### Level

A building has 4 levels. Its level is the combined building level of all districts mapped to it, main buildings included, divided by 7 and rounded up, to at most 4. If there are no such districts, there is no building.

| Combined level of the mapped districts | 0 | 1-7 | 8-14 | 15-21 | 22+ |
| --- | ---: | ---: | ---: | ---: | ---: |
| Level | None | I | II | III | IV |

A fully built regular district has a combined level of about 24, and a resource district about 30, so a single one can bring its building to level IV. In vanilla's history, most districts have a combined level of 1 to 7, so most buildings start at level I and have room to grow.

Each level needs 5 slaves, from 5 at level I to 20 at level IV.

### Bonuses

While its need is met, a demand building gives a bonus that vanilla also gives for met needs in similar districts. The amount for each level is half of what vanilla usually gives for a single need in the same districts, mostly for 5 to 10 of a good. It's only half because:

- slaves are only a share of the labor in these institutions;
- the bonus comes on top of the ones from the district's own buildings, which vanilla already balances;
- the slave district doesn't take a slot from any other district.

Each level needs 5 more slaves and adds the same amount again, so at level IV the bonus is twice that of a single vanilla need.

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

In cultures that aren't [tolerant](#tolerant-cultures), the buildings lower popular opinion twice as much, through a `province_culture_modifier` in the need (*tested*).

The costs push few counties down a popular opinion level, and don't add counties to peasant or populist factions (*tested*).

### Sync

`carnx_sync_slave_district_buildings_effect` takes a province, and sets its relay, supply building, and demand buildings to match its districts and main building. It can run any number of times:

1. Remove the demand building with the lowest priority, while there are more than demand slots, or while it's no longer needed.
2. Set the relay or the supply building in the reserved slot.
3. Add the missing demand building with the highest priority, while there are free demand slots.
4. Upgrade or downgrade each building to its level.

Demand buildings have priority by their group's combined level. Downgrading the main building rebuilds the district, so the buildings with the highest priority remain. A missing demand building waits for a free slot, so buildings don't change with every small change of the combined levels.

The sync also adds or removes the [site](#slave-trade-sites) modifier.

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

- **Import-only need**: only slaves imported from other markets can meet it, and they are resold: 25, 50, 100, and 150 at levels I to IV. It's met after all ordinary needs of its market, so a relay in a market with unmet need, or without imports, stays empty.
- **Level**: that of the holding's main building, as for the [supply building](#holdings), so that relays move more slaves.
- **No origin**: slaves were brought to the Mediterranean and the Middle East from all sides, and a good with an origin can only move away from it. Relays don't trade the same slaves back and forth (*tested*).
- **No costs**: the slaves only pass through, so the relay has no [costs](#costs).

Many of vanilla's 42 entrepots are on historical slave trade routes:

| Route | Entrepots |
| --- | --- |
| Trans-Saharan | Jenne-Jeno, Manan, Sijilmasa, Tunis, Cairo |
| Eastern Europe | Novgorod, Kiev, Constantinople, Samarkand |
| Central Europe | Regensburg, Venice |
| Zanj | Aden, Hormuz, Baghdad |

### Slave Trade Sites

At game start, 20 holdings on historical slave trade routes become slave trade sites, marked by the province variable `carnx_slave_trade_site`, only with the historical universe rule, as they are vanilla baronies. They get a relay like entrepots, and a slave district of at least level I. They were picked to spread relays evenly between the supply and the need, in markets that are balanced or have a surplus.

| Region | Holdings |
| --- | --- |
| Sahel and Sahara | Takrur, Kumbi, Gao, Wargla, Zawila, Tripoli in Libya |
| Nile and Red Sea | Alexandria, Old Dongola, Jidda |
| Swahili and Somali coasts | Mogadishu, Unguja Ukuu |
| Western Europe | Marseille, Pisa, Dublin |
| Levant, Black Sea, and Volga | Tripoli in Syria, Trebizond, Bolghar |
| Persia and Central Asia | Isfahan, Gurganj, Kabul |

While its relay is active and the slave trade is legal, a site or a vanilla entrepot has *Slave Trade Site*, `carnx_slave_trade_site_modifier`, which supplies 20 slaves. It makes up for the supply building that the relay displaces, and makes these places interesting for merchants.

## Supply

Slaves are supplied where they were captured: in holdings, yurts, raids, and sieges, and also at [slave trade sites](#slave-trade-sites). Holdings supply them through a building of the slave district, and the others through static province modifiers.

### Holdings

A holding with a slave district gets the supply building, `carnx_captives_supply`, in the [reserved slot](#main-building), if it's a tribal holding, or a castle or temple citadel of a [tolerant](#tolerant-cultures) culture. Its level follows the holding's main building, and each level supplies 5 slaves, or 10 for [slave exporters](#slave-exporters):

| Main building | Supply building level | Slaves per level of the main building | Slave exporters |
| --- | --- | ---: | ---: |
| `tribe_01` and `tribe_02` | 2 and 4 | 10 | 20 |
| `castle_01` to `_04` | 1 to 4 | 5 | 10 |
| `temple_citadel_01` to `_04` | 1 to 4 | 5 | 10 |

- **Gates**: a `province_modifier` supplies 5 per level, and a `province_culture_modifier` 5 more where the culture has `carnx_slave_exporter`. Like all slave buildings, the supply building is [disabled](#sync) where the slave trade is illegal.
- **Needed level**: the supply building counts for the [needed level](#main-building), so a holding without mapped districts can get the district for it.
- **Exporter point**: slave exporters get an extra [point](#game-start), so that most of their holdings get the district.
- **Bonus and costs**: each level gives 0.05 `monthly_commerce_tax` and lowers the control baseline by 0.5, so slave exporters get both twice. Its slaves are sold, not put to work, so it lowers popular opinion, by 1 per level, only in cultures that aren't [tolerant](#tolerant-cultures).

Main buildings exist from the start and change slowly, so the supply is there from the first year. As tribes become feudal, their supply halves, as castles supply half as much per level. The [decisions](#decisions) add or remove the supply building with the district, but its level follows only the main building.

### Slave Exporters

Some cultures sold slaves to others, and supply twice as many slaves from the supply building and yurts. The list has only the main sellers of their own people or of war captives in our period, close to the need, not the traders who passed them on or the peoples they raided. Others with a large surplus, such as most of West Africa, are only [tolerant](#tolerant-cultures).

These cultures have the *Slave Traders* tradition, `carnx_tradition_slave_traders`:

- **Parameters**: `carnx_slave_exporter`, and also `carnx_slavery_tolerant`, so a culture that adopts it becomes [tolerant](#tolerant-cultures).
- **Effects**: more loot from raids, but slower cultural acceptance.
- **Requirements**: the slave trade is [legal](#religion) in the culture head's rite. The AI rarely picks it.

The supply building checks the parameter for the county's culture, and yurts for the culture of their owner, so a holding changes sides when its culture does.

At game start, these cultures get the tradition, even if they don't have a free slot for it (*tested*). Vanilla then blocks them from adding another one for 50 years, so the setup removes this cooldown. The start dates below decide who starts with it.

| Region | Cultures | Why |
| --- | --- | --- |
| Trans-Saharan trade | Pulaar, Wolof, Soninke, Malinke, Sorko, Hausa, Kanuri, Zaghawa, Gaw, and Songhai | Trans-Saharan slave trade, from south to north. Gaw becomes Songhai by 1178 |
| Baltic and North Sea | Norse, Prussian, Lithuanian, and Estonian; Norse-Gael, Polabian, and Pomeranian before 1178 | Slave raids around the Baltic and in the North Sea, and the slave market of Dublin |
| Slavic lands | Polish, Czech, Slovien, Russian, Ilmenian, Severian, and Volhynian, before 1066 | Rus slave trade to Constantinople and the Volga, and the slave market of Prague |
| Volga and the steppe | Bolghar, Cuman, Kipchak, Turkish, and Mogyer; Pecheneg before 1178; Khazar, Karluk, and Kimek before 1066 | Slave markets of Bolghar and Itil, Magyar raids, Turkic slaves sold through the Samanids, and the steppe trade through the Crimea |
| Nile, Red Sea, and Indian Ocean | Nubian, Afar, Somali, and Swahili | Baqt, the slaves that Nubia sent to Egypt every year, and the Red Sea and Zanj slave trade. The Swahili stand for the Zanj's inland peoples, whom vanilla doesn't have |
| Malay Archipelago and the Philippines | Malay, Javanese, and Bisayan | Slave trade of Srivijaya and Java, and Bisayan raids on the coast of China |

Ilmenian is Novgorod's culture before 1136. Severian and Volhynian are vanilla cultures that vanilla's history doesn't use, but RICE splits the Rus into them in 867.

With RICE, these RICE cultures are also slave exporters, as they take over the counties of vanilla's exporters or hold the caravan routes. The trigger checks them only if RICE's global variable `is_RICE_loaded_global_variable` is set, which RICE sets in `on_game_start`, before the setup. Without RICE, this gives an error at load that the variable is never set, but none for the missing cultures (*tested*).

| Region | Cultures | Why |
| --- | --- | --- |
| Trans-Saharan trade | Toubou and Tuareg | They hold the Saharan caravan routes. Toubou takes the Saharan counties of Zaghawa, and Tuareg those of Zaghawa in 867, and those of Butr when RICE's decision makes it emerge in later starts |
| Slavic lands | Krivich, before 1066 | RICE splits the Rus into Ilmenian, Krivich, Severian, and Volhynian in 867 |
| Nile, Red Sea, and Indian Ocean | Harla | Harla takes Harar and 6 more counties from Somali |
| Malay Archipelago and the Philippines | Danao | Danao takes Mindanao and Sulu from Bisayan |

### Nomads

Nomad and herder holdings can't have buildings, so nomads supply slaves through their [yurts](#domiciles). A province gets *Steppe Captives*, a modifier that produces 5 slaves for each level of the main building of a yurt there whose owner's rite allows the slave trade, or 10 if the owner's culture is a [slave exporter](#slave-exporters). If there are several such yurts, only one counts, which is rare, as yurts move with their realm capitals.

`carnx_sync_yurt_slaves_effect` removes the modifier everywhere and adds it again where the yurts are, at game start and on `yearly_global_pulse`. It sets each yurt's slaves in a variable of its province, and then adds the modifier where the variable is set, so no province counts a yurt twice. Between syncs, the amounts stay as they were, and the modifier stays where the yurts were, as `on_domicile_moved` fires in every province that a yurt passes.

Nomads have no demand, so this is all surplus.

### Raid and Siege Captives

When a raid delivers its loot, the captives are sold in the raider's capital. Its province gets *Raid Captives*, a modifier that produces slaves for 5 years, 4 for every 10 loot, rounded up, from 4 to 40. When a siege loots a holding, the sieger's capital gets *Siege Captives* in the same way, 4 for each level of the settlement's size, from 4 to 40. Each raid or siege adds its own modifier. Sieges of the province cut this production, as for other goods, and the same holds for *Steppe Captives* (*tested*).

### Balance

Slaves should be one of the most traded goods in all starts, about as scarce as vanilla's most traded goods. The targets, from 10 years after the start, are about the ranges that the [observer games](#observer-games) from 867, 1066, and 1178 achieve. A few metrics are slightly outside them for some years, but overall the games stay within the targets. Need includes local use, the slaves that holdings use from their own production. Vanilla's ranges are the medians of its 10 most traded goods in the same saves.

| Metric | Definition | Target | Vanilla |
| --- | --- | --- | --- |
| Unmet need | Unmet market need / need | 20% to 40% | 28% to 52% |
| Production / need | Production / need | 0.75 to 1.25 | 0.97 to 1.17 |
| Exported | Exports / production | 10% to 20% | 16% to 24% |
| Imported | Imports / need | 10% to 20% | 11% to 18% |
| Route share | Share of the trade routes that carry slaves | 8% to 15%, 1st or 2nd | Textiles 9% to 13%, the 3rd good 7% to 10% |
| Relay fill | Filled / capacity of the relays | A third to two thirds | |
| Exporters | Largest net exporters | Sub-Saharan Africa, the steppe, and eastern Europe | |

Two trends meet over a game:

- **Supply falls**, as tribes become feudal, and castles supply half as much per level of the main building.
- **Need grows**, as vanilla's districts grow, which raises the levels of the demand buildings, and as more holdings reach the points for a district.

The [era points](#game-start) correct both: as cultures enter a new era, the AI stops growing their districts, which slows the need. Late medieval cultures, which have lost 3 points, keep fewer districts, so the need then hardly grows, but the supply also falls further.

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

- a *Slave Market*, *Slave Entrepôt*, or supply building;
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
| The sync removes the slave buildings where the slave trade is illegal | The costs in the culture blocks of the supply building would stay until the sync |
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
| Whole heritages as slave exporters | Their cultures far from the need, such as most of West Africa, left almost all of their supply unused |
| Slave trade hubs that double a holding's production | Most were in markets that already had a surplus, while [sites](#slave-trade-sites) move slaves on |
| The supply building and the relay in demand slots | Supply took the only slot of most level I districts, so their demand was lost |
| Need by settlement size, through the `province_size` gate | Need per district grew as much within a size level |
| Need by the number of discovered economy innovations | Cultures hardly discovered new ones in 50 years, and a grant by era is as good and simpler |
| Points for shunned slavery doctrines | With most of Asia tolerant, they added 27% to 40% to the need at the start, mostly in Asia, which its supply couldn't meet |
| 1 point for tolerant cultures instead of 2 | It cut the need at the start by 35% to 52%, but the supply only by 13% to 25% |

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

- **Docs**: README, CHANGELOG, and `misc/files.md`, including the [overrides](#vanilla-overrides), and the texts in the other languages.

### Testing

- **Console**: levels II and higher of the main building and all slave buildings can only be built while `carnx_syncing_slave_district` is set on the province, so console tests that change them must set it first. To simulate razing in a province, first downgrade the main building to level I, as other levels leave the district without one, and then fire the on_action:
  ```
  effect province:1995 = { set_variable = carnx_syncing_slave_district every_built_regular_district = { limit = { has_building_or_higher = carnx_slave_district_01 } downgrade_building_effect = carnx_slave_district_01 } remove_variable = carnx_syncing_slave_district }
  effect province:1995 = { save_scope_as = province } trigger_event = { on_action = carnx_on_holding_razed }
  ```
- **Observer games**: save every 10 years, check the saves, and keep each game's `error.log`, which the next game overwrites. Debug mode is only needed for the yearly statistics and the decisions in the logs, as the save checks below don't need it. The yearly statistics count the markets' need without local use, so it's lower than the need below. Each new game starts with different random vanilla buildings, so compare districts only within a game.
- **Played characters**: to play a character from an observer game, use *Switch Character*. After the console's `play`, decisions such as *Set League Focus* can't be taken.
- **Save checks**, with throwaway Python scripts on the unpacked `gamestate`:
  - districts and buildings against the [game start](#game-start) points and the [mapping](#mapping), and buildings that wait for a slot;
  - holdings that changed type or lost the district since the previous save, slots without a district, and districts without a main building;
  - market totals of slaves (need, import-only need, production, surplus, imports), routes that carry slaves, prices, and loops;
  - the supply building against the main building, culture, and faith, and the yurt supply against the yurts of owners whose rite allows the slave trade, in saves from soon after 2 January;
  - the popular opinion of counties with and without the district, which the save stores as `opinion_of_liege` in `county_manager`, faction members, and the met needs of demand buildings.

### Observer Games

Three games with all the changes above. Production and need are the markets' totals, with local use, raids, and relays. The other columns are the [balance](#balance) metrics.

The game from 1066:

| Year | Districts | Production | Need | Unmet | Production / need | Exported | Imported | Route share | Relay fill |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 1067 | 2735 | 27243 | 20135 | 32% | 1.35 | 792, 3% | 4% | 2.7%, 13th | 13% |
| 1077 | 2747 | 31372 | 22979 | 26% | 1.37 | 2941, 9% | 13% | 11.3%, 2nd | 55% |
| 1087 | 2730 | 31150 | 25085 | 28% | 1.24 | 3529, 11% | 14% | 11.6%, 2nd | 40% |
| 1097 | 2642 | 30623 | 26685 | 30% | 1.15 | 3837, 13% | 14% | 11.5%, 2nd | 45% |
| 1107 | 2588 | 29879 | 27880 | 31% | 1.07 | 4085, 14% | 15% | 10.7%, 2nd | 45% |
| 1117 | 2530 | 29613 | 28710 | 31% | 1.03 | 4399, 15% | 15% | 11.0%, 2nd | 40% |

- **Need** grew by 43% in 50 years, 14% in the first decade and 3% in the last. Since 1087, it only grew with the levels of the demand buildings, from 4275 to 4897 in all, while their number stayed at about 3320.
- **Eras**: most counties entered the high medieval era from 1077 to 1087, 2145 of 3549 in 1117, while about 950 stayed tribal. Districts then fell slowly, from 2747 to 2530.
- **Supply** fell by 6% from 1077, as holding supply fell from 25520 to 22805, while yurts grew from 1195 to 2060, raids gave about 1300, and sieges 1200 to 1800. Tribal holding supply fell from 15890 to 12460, while castles and temple citadels grew from 9630 to 10345.
- **Previous game**, before the era points, the 4 levels, and the revised lists: in 1067, 2317 districts, about the same need, and 11360 of 24325 holding supply from exporters, against 8780 of 25520 now. In 1117, need was 36790, 83% more than in 1067, unmet need 41%, and production / need 0.79.

The game from 867:

| Year | Districts | Production | Need | Unmet | Production / need | Exported | Imported | Route share | Relay fill |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 867 | 2687 | 20481 | 16930 | 35% | 1.21 | 131, 1% | 1% | 0.9%, 31st | 5% |
| 877 | 2688 | 26901 | 19469 | 23% | 1.38 | 2382, 9% | 12% | 14.8%, 1st | 47% |
| 887 | 2699 | 27080 | 20350 | 22% | 1.33 | 2814, 10% | 14% | 15.0%, 1st | 51% |
| 897 | 2766 | 27605 | 21540 | 22% | 1.28 | 2885, 10% | 13% | 13.4%, 1st | 51% |
| 907 | 2857 | 28160 | 22755 | 23% | 1.24 | 2953, 10% | 13% | 13.6%, 1st | 49% |
| 917 | 2980 | 29152 | 23920 | 22% | 1.22 | 3418, 12% | 14% | 14.5%, 1st | 50% |

- **Need** grew by 41% in 50 years, 23% from 877, as no culture reached the high medieval era, and few tribal ones the early medieval era: 1778 of 3549 counties were still tribal in 917. Districts grew from 2687 to 2980.
- **Supply** grew with the districts, as tribal holding supply stayed at about 14800, and castles and temple citadels grew from 5295 to 7195.
- **Route share** was 13.4% to 15.0%, ahead of textiles at about 11%, and unmet need 22% to 23%.
- **Previous game**, before the era points, the 4 levels, and the revised lists: in 877, 1583 districts and 13110 need, about 55% of the 1066 game's need, against about the same now.

The game from 1178:

| Year | Districts | Production | Need | Unmet | Production / need | Exported | Imported | Route share | Relay fill |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 1179 | 2619 | 28502 | 23925 | 30% | 1.19 | 1723, 6% | 7% | 4.2%, 8th | 18% |
| 1189 | 2654 | 33696 | 30240 | 28% | 1.11 | 4824, 14% | 16% | 8.5%, 2nd | 47% |
| 1199 | 2776 | 34144 | 34935 | 32% | 0.98 | 5679, 17% | 16% | 8.2%, 2nd | 45% |
| 1209 | 2881 | 33745 | 38600 | 35% | 0.87 | 5301, 16% | 14% | 8.7%, 2nd | 37% |
| 1219 | 2851 | 33810 | 40525 | 35% | 0.83 | 6025, 18% | 15% | 8.7%, 2nd | 45% |
| 1229 | 2842 | 31442 | 41940 | 39% | 0.75 | 5200, 17% | 12% | 8.3%, 2nd | 35% |

- **Need** grew by 75% in 50 years, 61% until 1209, as two thirds of the counties start high medieval and lose no more points until late medieval. Districts grew from 2619 to 2881, and the levels of the demand buildings from 4075 to 6556.
- **Late medieval** came from 1199 to 1209, 1549 counties by 1229. Need growth then fell to 3% to 5% a decade, and districts stopped growing.
- **Supply** was about 34000 from 1189 to 1219, then fell to 31442. Tribal holding supply fell from 15920 to 8900, while castles and temple citadels grew from 12135 to 15500.
- **Route share** was 8.2% to 8.7%, close to textiles at 8.8% to 10%, as there are about 1600 profit routes, against 650 to 1000 in the earlier starts. 37 relays start at level III, with 4200 capacity.
