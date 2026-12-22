# Carnalitas Slavery Reimagined: Slaves as a Trade Good

Carnalitas Slavery Reimagined (alias `CSR`) is a comprehensive rework of the Carnalitas slavery system, aiming at improved balance and better integration with other aspects of the game. For an overview of its features, see the [README](../../README.md).

CK3 1.21 added a trade system with trade goods, markets, and trade routes. This document describes how CSR adds slaves to it as a trade good, with their own demand and supply.

Some parameters and behavior are still open, see [Open Questions](#open-questions). Facts about vanilla are for CK3 1.21.1.1.

## Principles

- **Parallel to vanilla.** Slaves get their own district in their own slot. It never takes district or building slots from vanilla, and its buildings don't compete with vanilla's.
- **No vanilla overrides**, as much as possible.
- **Slaves are part of the labor, not a separate industry.** Medieval work was shared between slaves and more or less free workers, usually mostly free. So there are no slave mines or slave farms, only the share of slaves that vanilla's institutions employ.
- **Demand and supply follow the holding.** Players don't build or upgrade demand and supply buildings. They appear, grow, and disappear with the holding's vanilla districts.
- **Supply covers local demand first** and leaves a surplus for trade.
- **Faith and culture decide.** Where slavery of other faiths is illegal, there is no demand, supply, or resale. Elsewhere, tolerant faiths and cultures have more of it.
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

### Trade Routes

- **Profit and commission routes** can carry any good. AI merchants have no list of goods: they score each good by profit, and favor those that they don't trade yet. They trade slaves on their own, and take commissions for them (*tested*).
- **Distribution routes** only carry basic goods.
- **Size**: a route has a base length of 10 provinces, 3 markets, and a capacity of 35. AI profit routes are typically 10 to 20 provinces long, and buy about 27 of a good (*tested*).
- **Trade expertise**: a need category needs a `levels` block, or merchants gain no expertise in it.

### Entrepots

- **Import-only needs**: a need with `skip_internal_fulfillment` can only be met by imports, after all ordinary needs in the market. It doesn't have to be in an entrepot district (*tested*).
- **Resale**: in vanilla's entrepot buildings, a met need produces the same amount again, through a `trade_good_<x>_production_flat` modifier. It can only be exported, so an entrepot passes goods on, but doesn't create any (*tested*).
- **Origin**: an entrepot can't supply another one that is closer to the good's `origin`, so a good can only move away from it. Without an origin, goods move between entrepots in any direction.

### Districts and Buildings

- **Slots**: all slots other than regular ones are limited to one per province, and vanilla uses all of them. Regular slots come from settlement size, up to 6. The maximum is 7, `MAX_DISTRICTS`, and slots beyond it are ignored (*tested*).
- **Extra slot**: a static province modifier with `district_slot_add = 1` adds a regular slot at once (*tested*).
- **District by effect**: `add_regular_district` builds a district with its main building instantly, also at game start, and even if the holding type doesn't list it (*tested*). The district then doesn't show in the build list. It can't be replaced with `can_be_replaced = no` (*tested*).
- **Lost slot**: if a slot is lost, the last district becomes inactive, and players can reorder districts (*tested*). So a district must be removed before its slot. Slots are also lost when a settlement shrinks, and in vanilla's history some holdings have more districts than slots (*tested*).
- **Building slots**: `building_slots_for_host_district` in the main building sets how many buildings the district holds, up to 8 with the main building, `MAX_BUILDINGS`.
- **Effects**: `add_building`, `upgrade_building_effect`, `downgrade_building_effect`, and `remove_building` are instant and free, but still check the building's requirements. Main buildings can't be removed, and can only be downgraded to level 1. Downgrading one to a higher level with `downgrade_building_effect`, `downgrade_this_building`, or `replace_building_effect` leaves the district without a main building (*tested*).
- **Sync hook**: `on_building_completed` also fires the day after a building is added or removed by effect (*tested*), but not for all changes. In an observer game, slave buildings that raids had destroyed were not restored, and removing a whole district didn't fire it.
- **Holding type**: when it changes, all regular districts are lost, but province modifiers stay, so the extra slot does too. Vanilla then often fills all slots with generated districts. Before almost all conversions of a tribal holding, it calls `holding_pre_feudalize_effect`.
- **Razing**: each time nomads raze a holding, every regular district loses one level of its main building. At level 1 the main building is destroyed, even if the district has other buildings, which stay behind without it. `on_holding_razed` fires each time.
- **Build queue**: a building that has a next level can always be queued in the UI, even if its requirements fail. Such an upgrade never starts and stays in the queue (*tested*). According to the docs, `downgrade_building_effect` cancels ongoing upgrade work, so downgrading and upgrading the building again may clear it, but not at level 1.
- **Nomad and herder holdings** can't have buildings.

### Raids

- `on_raid_loot_delivered` fires when a raid army delivers its loot, with `scope:raider` and `scope:raid_loot`. `on_siege_looting` fires when a siege loots a holding.
- The `scale` of a static modifier is calculated once, when the modifier is added, so each raid can add a production of its own (*tested*).

## Trade Good

| Property | Value |
| --- | --- |
| Key | `trade_good_carnx_slaves` |
| Base price | 0.1, the same as textiles and gems |
| Basic | No, so distribution routes don't carry it |
| Origin | None, so slaves move between entrepots in any direction, see [Entrepot Relay](#entrepot-relay) |
| Icon | The shackles of `carnx_chain.dds`, as in CSR's slave interactions |
| Need category | `trade_category_carnx_slaves`, with `levels` for trade expertise |

Some of vanilla's custom localizations list goods by name without a fallback: `GetTradeGood`, `GetTradeGoodCategory`, `GetTradeGoodUnit`, `GetTgfGoodLook`, and `GetTgfGoodNickname`. They can only be replaced as a whole, so CSR overrides them with an added entry for slaves.

The trade good is not linked to slave characters. They are still bought, sold, and captured as before.

## Slave District

The slave district, `carnx_slave_district`, is a regular district in an extra slot. A static modifier adds the slot, and the same effect builds the district. Its name in game is *Slave Economy*, as it stands for the role of slaves in society, not for a place.

### Origin

A holding gets the district at game start, see [Game Start](#game-start), or from the *Encourage Slavery* decision.

It can't get the district if it already has more regular districts than slots, which `num_districts` and `district_slots` show, as the district would be inactive. If the settlement shrinks later, the slave district is the first to become inactive, like the last district in vanilla.

### Decisions

Both decisions select a holding of the ruler's domain, and then sync the district, see [Sync](#sync).

| Decision | Without the district | With the district |
| --- | --- | --- |
| *Encourage Slavery* | Adds the slot and the district | Upgrades the main building |
| *Discourage Slavery* | Not available | Rebuilds the district with the main building one level lower, or at level 1 removes the district and then the slot |

Vanilla's UI can't downgrade buildings, so the decisions are the only way to change the main building's level.

Both decisions cost 25 prestige and half the gold cost of the [level](#main-building) that they add or remove.

### Main Building

| Level | Other buildings | Gold cost | County control baseline | Popular opinion |
| --- | ---: | ---: | ---: | ---: |
| I | 1 | 50 | -3 | -3 |
| II | 2 | 100 | -6 | -6 |
| III | 4 | 200 | -9 | -9 |
| IV | 7 | 300 | -12 | -12 |

- **Levels and costs** are the same as for vanilla's main buildings.
- **Needed level**: the lowest level with enough room for the buildings of all [mapped](#mapping) districts and the [entrepot relay](#entrepot-relay).
- **Limit**: at most one level above the needed level, so there is room for new districts, but players can't pay for many slots that stay empty.
- **Need**: none, all demand comes from the demand buildings.

### Game Start

Every holding that has at least one mapped district or an entrepot gets a starting level, the sum of its points minus 3. Below 1, it has no slave district. The main building's limit applies, and if the rite has the `other_slavery_illegal` parameter, the level is always 0.

| Factor | Condition | Points |
| --- | --- | ---: |
| Culture | [Tolerant](#tolerant-cultures) | 2 |
| Faith | `carn_doctrine_other_slavery_accepted` | 1 |
| Faith | `carn_doctrine_same_slavery_accepted` | 1 |
| Importance | Trade market capital | 1 |
| Importance | Has an entrepot or a district that supplies slaves | 1 |
| Importance | Realm capital of a king or higher | 1 |
| Settlement size | 4 or more / 7 or more | 1 / 2 |
| Prosperity | 10 or more / 20 or more | 1 / 2 |

Some examples in 867:

| Holding | Culture | Faith | Importance | Size | Prosperity | Level |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Constantinople | 2 | 1 | 3 | 2 | 2 | IV, the highest |
| Kumbi | 2 | 2 | 3 | 1 | 1 | III, its limit |
| Venice | 2 | 1 | 3 | 1 | 1 | IV, its limit |
| Aden | 2 | 1 | 2 | 1 | 0 | III |
| A minor tribal holding in Poland | 2 | 2 | 0 | 0 | 0 | I |
| A minor holding in Arabia | 2 | 1 | 0 | 0 | 0 | None |
| A market capital in Germany | 0 | 1 | 1 | 0 | 0 | None |

In 867, about 1500 of 6200 holdings get a slave district, and their total supply is slightly below their demand, 8500 to 9200.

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

## Demand and Supply Buildings

### Mapping

Each of vanilla's 19 regular and 29 resource districts maps to exactly one group, and several districts can map to the same one.

| Group | Building | Regular districts | Resource districts |
| --- | --- | --- | --- |
| `military` | Supply | tribal military, wanua | - |
| `military` | Demand, or supply for slave exporters | military, border forts | - |
| `market` | Demand, or supply for slave exporters | market, and port for slave exporters | - |
| `household` | Demand | household, bureaucratic, patrician | - |
| `field` | Demand | manor houses, villages, tribal economy | all others (20): crops, livestock, textiles, and plantations |
| `mine` | Demand | - | mine, salt, stone |
| `craft` | Demand | guild | ceramics |
| `temple` | Demand | temple, religious community, mandala | - |
| `entertainment` | Demand | entertainment | - |
| `labor` | Demand | urban housing, walls, and port for all others | forestry, fish, furs, ivory, amber |

Demand and supply are separate buildings, `carnx_<group>_demand` and `carnx_<group>_supply`. Only `military` and `market` have both.

- **Demand** buildings have a slave need, and give a [bonus](#bonuses) while it's met.
- **Supply** buildings produce slaves.

A holding has at most 6 regular districts and 1 resource district, so its groups always fit in the 7 slots that a district can have next to its main building. With an [entrepot relay](#entrepot-relay), they could need 8, but usually several districts map to the same group.

### Level

A building has 5 levels, like vanilla's regular buildings. Its level is the combined building level of all districts mapped to it, main buildings included, divided by 5 and rounded up, to at most 5. If there are no such districts, there is no building.

| Combined level of the mapped districts | 0 | 1-5 | 6-10 | 11-15 | 16-20 | 21+ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Level | None | I | II | III | IV | V |

A fully built regular district has a combined level of about 24, and a resource district about 30, so a single one can bring its building to level V. In vanilla's history, most districts have a combined level of 1 to 5, so most buildings start at level I and have room to grow.

### Balance

A supply building covers the need of its own holding, and leaves a surplus that is worth a trade route. Level I matters most, as most buildings start there.

| Level | I | II | III | IV | V |
| --- | ---: | ---: | ---: | ---: | ---: |
| Supply | 40 | 80 | 120 | 160 | 200 |
| Demand | 5 | 10 | 15 | 20 | 25 |

A level I supplier then has about 30 slaves left to sell. With much less, it's not worth a route of its own, and can't fill a relay.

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

### Slave Exporters

In some cultures, the military, market, and port districts supplied slaves to others. This covers realms that went on raiding and selling slaves after they stopped being tribal, such as Kanem.

These cultures have the *Slave Traders* tradition, `carnx_tradition_slave_traders`:

- **Parameters**: `carnx_slave_exporter`, and also `carnx_slavery_tolerant`, so a culture that adopts it becomes [tolerant](#tolerant-cultures).
- **Effects**: more loot from raids, but slower cultural acceptance.
- **Requirements**: the culture head's rite doesn't have the `other_slavery_illegal` parameter. The AI rarely picks it.

`carnx_is_slave_exporter_trigger` checks the parameter for the county's culture, so a county changes sides when its culture does. It also accepts vanilla's `culture_can_raid_at_sea_even_if_feudal` parameter, from the *Practiced Pirates* tradition.

At game start, these cultures get the tradition, even if they don't have a free slot for it (*tested*). Vanilla then blocks them from adding another one for 50 years, so the setup removes this cooldown.

| Cultures | Why |
| --- | --- |
| Central African, Sahelian, Senegambian, and West African heritages, and Zaghawa | Trans-Saharan slave trade, from south to north |
| Norse and Estonian | Slave raids in the Baltic and the North Sea |
| Norse-Gael | Slave market of Dublin |
| Nubian | Baqt, the slaves sent to Egypt every year |
| Bolghar | Slave market of Bolghar on the Volga |
| Somali and Swahili | Red Sea and Zanj slave trade |

### Sync

`carnx_sync_slave_district_buildings_effect` takes a province, and sets its demand, supply, and relay buildings to match its districts. It can run any number of times:

1. Remove the building with the lowest priority, while there are more buildings than slots, or while it's no longer needed.
2. Add the missing building with the highest priority, while there are free slots and it's needed.
3. Upgrade or downgrade each building to its level.

The relay has the highest priority, then supply, and then demand. Within supply and demand, the group with the highest combined level comes first. Downgrading the main building rebuilds the district, so the buildings with the highest priority remain. A missing building does not replace one with a lower priority, but waits for a free slot.

The game sends a message for each building that effects add or upgrade. CSR overrides vanilla's `msg_building_done` so that these messages are combined into one, which also applies to all other buildings.

These buildings can only be built while the sync sets a variable on the province, so neither players nor the AI can build them.

The sync runs:

- after a decision, the game start setup, or a [conversion](#conversion) adds or changes the district;
- on `on_building_completed`, when the holding's buildings change;
- on `yearly_playable_pulse`, for all counties of the ruler, as `on_building_completed` doesn't cover all changes, and `on_county_culture_change` may not cover new cultures;
- a day after `on_holding_razed`. If the main building was destroyed or the district is inactive, the district and its slot are removed instead;
- on `on_county_culture_change`, when the county's culture does;
- on `on_tradition_added` and `on_tradition_removed`, for all counties of the culture.

### Conversion

When a tribal holding is converted, such as to a castle, it keeps its slave district:

1. Before the conversion, the district and its slot are removed, and its level is stored in a province variable. So vanilla fills only its own slots with generated districts. Vanilla also generates buildings by the holding's building levels, which are recalculated without the slave district.
2. A day later, both are added back at that level, if the [decision](#decisions) could add them.

For this, CSR overrides vanilla's `tgp_silk_road_feudalize_holding_effect`, a small effect that only `holding_pre_feudalize_effect` calls.

A few other conversions don't call it, such as when a holding becomes a nomad camp, a temple becomes a city, or an event turns a holding into a temple. The district is then lost, and the extra slot stays. *Encourage Slavery* can only add the district again after *Discourage Slavery* has removed this slot.

## Entrepot Relay

Vanilla's entrepot districts pass goods on over long distances. In a holding that has one, the slave district gets a relay building, `carnx_entrepot_relay`, that does the same for slaves:

- **Import-only need**: only slaves imported from other markets can meet it, and they are resold. The amounts are the same as in vanilla's entrepot buildings, from 25 at level I to 200 at level V.
- **Level**: from the entrepot district's combined building level, as for the [other buildings](#level).
- **No origin**: slaves were brought to the Mediterranean and the Middle East from all sides, and a good with an origin can only move away from it. In two observer games from 867 to 897, relays didn't trade the same slaves back and forth (*tested*).

Many of vanilla's 42 entrepots are on historical slave trade routes:

| Route | Entrepots |
| --- | --- |
| Trans-Saharan | Jenne-Jeno, Manan, Sijilmasa, Tunis, Cairo |
| Eastern Europe | Novgorod, Kiev, Constantinople, Samarkand |
| Central Europe | Regensburg, Venice |
| Zanj | Aden, Hormuz, Baghdad |

## Raid Captives

When a raid delivers its loot, the captives are sold in the raider's capital. Its province gets a modifier that produces slaves for 5 years, 1 for every 10 loot, rounded up, from 1 to 10. Each raid adds its own.

This is the only supply of nomads and herders, whose holdings can't have buildings. Sieges could work in the same way through `on_siege_looting`.

## Religion

A rite with the `other_slavery_illegal` doctrine parameter from Carnalitas has no demand, supply, or relay, and its raiders bring no captives. Rites that only shun slavery trade as usual.

If slavery content is disabled in the game rules, Carnalitas removes these doctrines from all rites, so no rite has the parameter and the check passes. All features must therefore also check the `carn_slavery_content` rule.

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
| A need of the main building | It took half of a level I supply, and a need has no gate to exclude suppliers |
| Raising `MAX_DISTRICTS` | Not needed for one extra slot, and it's a global value that may conflict with other mods |
| Building the main building's levels in the UI | Vanilla's UI has no downgrade |
| Only vanilla's culture parameters for slave exporters | Except for the one for pirates, they don't match our list |
| A list of heritages for tolerant cultures | Not shown in the game, and can't change |
| A tradition for tolerant cultures | Most cultures would have it, and it takes one of a few slots |
| A culture pillar for tolerant cultures | The types of pillars are fixed, and a parameter in vanilla's heritages needs overrides |
| One building with both a need and production, switched by culture | Needs several "none of these parameters" gates, and a need takes only one |
| Potential trade goods for slave exporters | A fixed list of counties that no effect can change |
| Restarting lost districts automatically, with the game start logic | It can't tell them from districts that players have removed, and razed holdings would get them back for free |

## Open Questions

### Parameters

- **Balance**: do the prices, supply, demand, costs, and bonuses work well in long games? In an observer game from 867 to 897, total supply stayed slightly below demand, 9300 to 10300, but:
  - Military supply of about 6900 was waiting for a free slot. If the AI upgraded these districts, supply would far exceed demand.
  - About 4400 of the markets' need of 7100 was not met, although other markets had a surplus of 6400.
- **Spread**: do the starting points and culture lists put slavery where it was common historically?
- **Popular opinion**: should tolerant cultures lose less of it?
- **Innovation**: should *Slave Labor* have small bonuses or maluses of its own?

### Trade

- **Merchant events**: vanilla's generic trade good events can pick slaves. Do their texts fit, or do they need changes?

### Behavior

- **AI**: it doesn't use the decisions yet. It could use *Encourage Slavery* in holdings below their [starting level](#game-start), recalculated with the current points. This would also restart districts that were lost to razing or a [conversion](#conversion), while players decide on their own. A slot that was left without a district must be removed first. How does the AI select a holding?
- **Build queue**: how to deal with upgrades that can be queued, but never start?

## Notes

Working notes for continuing the work, as of CK3 1.21.2. They are not part of the design.

### Next Steps

- **Restore message**: `carnx_post_convert_holding_effect` gives up without a message if `carnx_can_add_slave_district_trigger` fails. A debug message would explain cases like Thurso, see [Observer Games](#observer-games).
- **Leftover slots**: remove a slot that was left without a district, but not one with an inactive district, which becomes active again when the settlement grows.
- **Balance** and **AI**: see [Open Questions](#open-questions).
- **Docs**: README, CHANGELOG, and `misc/files.md`, including the overrides below, and the texts in the other languages.
- **Tiger**: optionally report the quoted trigger form below as a tiger issue.

Decided so far: vanilla events aren't changed for this, CSR's own events are out of scope for now, and vanilla's razing of main buildings is not fixed in Unop.

### Overrides

| File | Overrides |
| --- | --- |
| `common/customizable_localization/zzz_carnx_gdp_custom_loc.txt` | The custom localizations that list goods by name, see [Trade Good](#trade-good) |
| `common/messages/zzz_carnx_01_domain_messages.txt`, `localization/english/replace/zzz_carnx_messages_l_english.yml` | `msg_building_done`, see [Sync](#sync) |
| `common/scripted_effects/zzz_carnx_10_dlc_tgp_silk_road_scripted_effects.txt` | `tgp_silk_road_feudalize_holding_effect`, based on Unop's version, see [Conversion](#conversion) |

### Engine Facts

- **Holding type**: there is no on_action for a changed holding type. Right before `holding_pre_feudalize_effect`, vanilla stores the holding's `combined_building_level` for generated buildings in `tribal_to_feudal_building_level`, `tribal_to_mandala_building_level`, or `generic_to_mandala_building_level`, for 1 day. CSR recalculates them without the slave district.
- **Other conversions**: about 20 other `set_holding_type` calls don't use `holding_pre_feudalize_effect`. Most are for empty baronies or nomads, but some convert existing holdings, such as `bp2_yearly.1065`, which turns a holding into a temple, and `burgher_win_self_rule_effect`, which turns a temple into a city.
- **Inactive districts**: `every_built_regular_district` skips them, unless it has `include_inactive = yes`. `carnx_slave_district_level_value` is then 0.
- **Needs by good**: the buildings declare their need by good, so `trade_category_need` returns 0 for slaves. Use `trade_good_need`, `trade_good_surplus`, and `trade_good_unfulfilled_need` with the good.
- **Quoted triggers**: the form `"trade_good_need(trade_good_type:trade_good_carnx_slaves)"` works in game, also for `production_of_trade_good_type`, `trade_good_surplus`, and `trade_good_unfulfilled_need`. Tiger reports it, so `ck3-tiger.conf` ignores it in `carnx_stats_values.txt`. There is no tiger issue yet, but #388 on `variable_map(...)` may be related.
- **Script value aliases**: `a = b` fails at load if `b` is a formula, use `a = { value = b }`. Only `error.log` shows it, not tiger.
- **Capitals**: landless rulers usually have a `capital_province`, but a few rulers have none, so use `capital_province ?= { }` when iterating rulers.
- **Decision costs**: `cost` can use `scope:title` of the `select_barony_title_in_realm` widget, as in vanilla's `pam_monastic_order_new_movement_decision`. `minimum_cost` is shown like a cost, but not paid.
- **Yearly pulse**: after loading a save, the yearly global pulse ran 8 times on the first day. In normal play, it runs once a year on 2 January.
- **Debug log**: `carnx_debug_log_effect` writes to `debug.log` only in debug mode. The game stops writing these lines after a while, in the second observer game in August 889. The yearly statistics also go to `error.log`, which works without debug mode.

### Testing

- **Console**: levels II and higher of the main building and all slave buildings can only be built while `carnx_syncing_slave_district` is set on the province, so console tests that change them must set it first. To simulate razing in a province, first downgrade the main building to level I, as other levels leave the district without one, and then fire the on_action:
  ```
  effect province:1995 = { set_variable = carnx_syncing_slave_district every_built_regular_district = { limit = { has_building_or_higher = carnx_slave_district_01 } downgrade_building_effect = carnx_slave_district_01 } remove_variable = carnx_syncing_slave_district }
  effect province:1995 = { save_scope_as = province } trigger_event = { on_action = carnx_on_holding_razed }
  ```
- **Observer games**: start in 867 with debug mode, save every 10 years, and check the saves. Each new game starts with different random vanilla buildings, so compare districts only within a game.
- **Save checks**, with throwaway Python scripts on the unpacked `gamestate`:
  - districts and buildings against the [game start](#game-start) points and the [mapping](#mapping), and buildings that wait for a slot;
  - holdings that changed type or lost the district since the previous save, slots without a district, and districts without a main building;
  - market totals of slaves (need, import-only need, production, surplus, imports), routes that carry slaves, prices, and loops.

### Observer Games

The first game, from 867 to 897, lost all 38 districts of converted tribes, which led to the [conversion](#conversion) override. The second game, with the fixes:

| Year | Districts | Supply | Demand | Waiting supply | Traded | Routes with slaves |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| 877 | 1501 | 8400 | 9725 | 1240 | 2046 | 105 of 899 |
| 887 | 1497 | 8800 | 10030 | 4200 | 2545 | 129 of 964 |
| 897 | 1496 | 9320 | 10310 | 7160 | 2659 | 128 of 1025 |

Supply and demand are those of the buildings, without raids. Waiting supply is that of supply buildings that wait for a slot.

- **Conversions**: 28 of 32 converted holdings kept the district. Two became temples, 3166 through `bp2_yearly.1065` and 3856 probably too. Cabardinia (603) was razed and became a nomad camp. Thurso (1707) became a castle, and its slot was removed, but the district was not restored, and it also lost its resource district. Thurso is not the county capital.
- **Razing**: removed 3 districts with their slots, without leaving broken districts.
- **Other**: 13 to 23 districts are inactive at any time. Raids bring about 390 slaves at any time. Prices stay at about 0.081 to buy and 0.103 to sell.

### Conventions

- **Symmetry**: opposite effects, triggers, and decisions, such as add and remove, upgrade and downgrade, or encourage and discourage, have the same structure, names, and usage. Breaking it needs an explicit, well-motivated decision.
- **Comments**: short ones on the more important objects, such as "Does something" or "Represents something", and ones that break long lists into sections. No separator lines, no references to the spec, and no reasons for parameters, which go in the spec.
- **Texts**: never "masters", ownership and trade are described in a neutral way.
- **Names**: values end with `_value`, except for chances and multipliers. Scopes have short names without the mod prefix, and temporary scopes are used where they are enough. Variables keep the prefix. Use `min` and `max`, not `smallest` and `largest`.
- **Simplicity**: inline a simple trigger that is used once, use vanilla's defines such as `define:NProvince|MAX_DISTRICTS`, and no `count` in a `while` with a `limit`.
