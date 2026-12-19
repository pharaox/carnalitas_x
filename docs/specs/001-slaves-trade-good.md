# Carnalitas Slavery Reimagined: Slaves as a Trade Good

Carnalitas Slavery Reimagined (alias `CSR`) is a comprehensive rework of the Carnalitas slavery system, aiming at improved balance and better integration with other aspects of the game. For an overview of its features, see the [README](../../README.md).

CK3 1.21 added a trade system with trade goods, markets, and trade routes. This document describes how CSR adds slaves to it as a trade good, with their own demand and supply.

The design is proven by a [spike](#spike), but its numbers are tentative, and some parameters and behavior are still open, see [Open Questions](#open-questions). Facts about vanilla are for CK3 1.21.1.1.

## Principles

- **Parallel to vanilla.** Slaves get their own district in their own slot. It never takes district or building slots from vanilla, and its buildings don't compete with vanilla's.
- **No vanilla overrides.** Everything is added in new files, effects, and on_actions.
- **Slaves are part of the labor, not a separate industry.** Medieval work was shared between slaves and more or less free workers, usually mostly free. So there are no slave mines or slave farms, only the share of slaves that vanilla's institutions employ.
- **Demand and supply follow the holding.** Players don't build or upgrade demand and supply buildings. They appear, grow, and disappear with the holding's vanilla districts.
- **Supply covers local demand first** and leaves a surplus for trade.
- **Faith decides.** Where slavery of other faiths is illegal, there is no demand, supply, or resale.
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
- **District by effect**: `add_regular_district` builds a district with its main building instantly, even if the holding type doesn't list it (*tested*). The district then doesn't show in the build list. It can't be replaced with `can_be_replaced = no` (*tested*).
- **Lost slot**: if a slot is lost, the last district becomes inactive, and players can reorder districts (*tested*). So a district must be removed before its slot. Slots are also lost when a settlement shrinks, and in vanilla's history some holdings have more districts than slots (*tested*).
- **Building slots**: `building_slots_for_host_district` in the main building sets how many buildings the district holds, up to 8 with the main building, `MAX_BUILDINGS`.
- **Effects**: `add_building`, `upgrade_building_effect`, `downgrade_building_effect`, and `remove_building` are instant and free, but still check the building's requirements. Main buildings can be downgraded (*tested*), but not removed.
- **Sync hook**: `on_building_completed` also fires the day after a building is added or removed by effect (*tested*), so no yearly pulse is needed.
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
| Need category | `trade_category_carnx_slaves`, with `levels` for trade expertise |

Some of vanilla's custom localizations list goods by name without a fallback: `GetTradeGood`, `GetTradeGoodCategory`, `GetTradeGoodUnit`, `GetTgfGoodLook`, and `GetTgfGoodNickname`. They need a branch for slaves.

The trade good is not linked to slave characters. They are still bought, sold, and captured as before.

## Slave District

The slave district, `carnx_slave_district`, is a regular district in an extra slot. A static modifier adds the slot, and the same effect builds the district. Its name in game is open, with *Slave Quarter* and *Slave Economy* as candidates.

### Origin

A holding gets the district in one of three ways:

- at game start, in chosen provinces;
- from events;
- from the *Encourage Slavery* decision.

It can't get the district if it already has more regular districts than slots, which `num_districts` and `district_slots` show, as the district would be inactive. If the settlement shrinks later, the slave district is the first to become inactive, like the last district in vanilla.

### Decisions

Both decisions select a holding of the ruler's domain, and then sync the district, see [Sync](#sync).

| Decision | Without the district | With the district |
| --- | --- | --- |
| *Encourage Slavery* | Adds the slot and the district | Upgrades the main building |
| *Discourage Slavery* | Not available | Downgrades the main building, or at level 1 removes the district and then the slot |

Vanilla's UI can't downgrade buildings, so the decisions are the only way to change the main building's level.

### Main Building

- **Slots**: its level sets how many other buildings fit in the district.
- **Limit**: its level is limited by the number of [mapped](#mapping) districts in the holding, including an entrepot, so players can't pay for slots that stay empty.
- **Need**: none, all demand comes from the demand buildings.
- **Cost**: the decision has a cost, and the building lowers county control and popular opinion, more with each level.

## Demand and Supply Buildings

### Mapping

Each of vanilla's 19 regular and 29 resource districts maps to exactly one group, and several districts can map to the same one. The mapping is tentative.

| Group | Building | Regular districts | Resource districts |
| --- | --- | --- | --- |
| `military` | Supply | tribal military, wanua | - |
| `military` | Demand, or supply for slave exporters | military, border forts | - |
| `market` | Demand, or supply for slave exporters | market | - |
| `household` | Demand | household, bureaucratic, patrician | - |
| `field` | Demand | manor houses, villages, tribal economy | all others (20): crops, livestock, textiles, and plantations |
| `mine` | Demand | - | mine, salt, stone |
| `craft` | Demand | guild | ceramics |
| `temple` | Demand | temple, religious community, mandala | - |
| `entertainment` | Demand | entertainment | - |
| `labor` | Demand | urban housing, walls, port | forestry, fish, furs, ivory, amber |

Demand and supply are separate buildings, `carnx_<group>_demand` and `carnx_<group>_supply`. Only `military` and `market` have both.

- **Demand** buildings have a slave need, and give a bonus that fits their group while it's met.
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

- **Supply**: 35 to 40 at level I, so that a supplier has about 30 slaves left to sell. With much less, it's not worth a route of its own, and can't fill a relay.
- **Demand**: 5 per level for each demand building.

### Slave Exporters

In some cultures, the military and market districts supplied slaves to others. This covers realms that went on raiding and selling slaves after they stopped being tribal, such as Kanem.

`carnx_is_slave_exporter_trigger` holds the list. It checks the county's culture, so a county changes sides when its culture does. The list is a starting point:

| Cultures | Why |
| --- | --- |
| Central African, Sahelian, Senegambian, and West African heritages | Trans-Saharan slave trade |
| Norse-Gael | Slave market of Dublin |

Candidates are Nubian, Somali, and Swahili cultures for the Red Sea and Zanj trade, and Caucasian ones for the Black Sea. Port districts could also supply slaves in pirate cultures, as a `port` group of their own.

### Sync

`carnx_sync_slave_district_effect` takes a province, and sets its demand, supply, and relay buildings to match its districts. It can run any number of times:

1. Remove the buildings that are no longer needed, so that a building that replaces another one finds a free slot.
2. Add the missing buildings while there are free slots, starting with the relay, and then the group with the highest combined level.
3. Upgrade or downgrade each building to its level.

These buildings can only be built while the sync sets a variable on the province, so neither players nor the AI can build them.

The sync runs:

- after a decision, an event, or the game start setup adds or changes the district;
- on `on_building_completed`, when the holding's buildings change;
- on `on_county_culture_change`, when the county's culture does.

## Entrepot Relay

Vanilla's entrepot districts pass goods on over long distances. In a holding that has one, the slave district gets a relay building, `carnx_entrepot_relay`, that does the same for slaves:

- **Import-only need**: only slaves imported from other markets can meet it, and they are resold. The amounts are the same as in vanilla's entrepot buildings, from 25 at level I to 200 at level V.
- **Level**: from the entrepot district's combined building level, as for the [other buildings](#level).
- **No origin**: slaves were brought to the Mediterranean and the Middle East from all sides, and a good with an origin can only move away from it.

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
| Culture parameters for slave exporters | Vanilla's don't match our list. Our own need an innovation or a tradition, which shows in the culture window |
| One building with both a need and production, switched by culture | Needs several "none of these parameters" gates, and a need takes only one |
| Potential trade goods for slave exporters | A fixed list of counties that no effect can change |

## Open Questions

### Trade

- **Loops**: without an origin, can relays trade the same slaves back and forth? It didn't happen in a 10-year test, but few relays had enough supply to resell any, so recheck it with the final balance.
- **Commission routes**: should a decision or event let a ruler commission a merchant to bring slaves, with `create_commission_trade_route`?
- **Merchant events**: vanilla's generic trade good events can pick slaves. Do their texts fit, or do they need changes?

### Parameters

- Base price, and needs and production at each level, starting from [Balance](#balance).
- Number of levels and slots of the main building.
- Cost of the decisions, and the main building's effect on control and popular opinion.
- The bonus of each group while its need is met.
- The final mapping and list of slave exporters.

### Behavior

- **Game start**: which provinces have the district, and at what level. Those with an entrepot on a slave trade route are candidates.
- **Events**: which ones add or change the district.
- **AI**: when it uses the decisions.
- **Feudalization**: does the sync run when a tribal holding becomes feudal? If not, `on_government_change` is needed.
- **Full district**: if the main building is downgraded and has fewer slots than buildings, which ones does the sync remove? And does a new group with a higher combined level replace a smaller one?
- **Build queue**: should the sync clear queued upgrades by downgrading the building first, should a tooltip explain why they never start, or should each level be a separate building?
- **Brothels**: the `entertainment` group covers them for now. CPR could add more.

## Spike

Only the `carnx_spike_` objects are temporary, the trade good's own objects can be kept. The spike proves the mechanics, but not the balance: its numbers differ from this document, and its main building still has a need.

Everything in it was tested in game, except for a tribal holding becoming feudal. To test AI trade, take the *Spread Slavery* decision, which adds the district to market capitals everywhere, and observe for some years.

Kumbi, the capital of Ghana, is a good test province for supply, tribal in 867 and feudal in 1066, and Cairo for demand. Neither has a military or market district in 1066, so replace another district to test them, for example:

```
effect capital_province = { remove_district_type = walls_district add_regular_district = military_district }
```

## Next Steps

1. Merge `main`, and check the spike on the current CK3 version.
2. Settle the open parameters and behavior in this document.
3. Implement the trade good and its display, then the district with its buildings, sync, decisions, and game start setup, and then raid captives.
4. Remove the spike, and update the README, the changelog, and `misc/files.md`.
