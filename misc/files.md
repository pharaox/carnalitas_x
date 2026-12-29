# Files

## Vanilla Files and Objects

### Implicit

* `common/buildings/holding_buildings/*.txt`
  * Main buildings of tribe, castle, city, temple, and temple citadel holdings
    * => `common/script_values/carnx_slave_trade_values.txt`
      * `carnx_*_holding_level_value`: levels of the main buildings
* `common/buildings/regular_primary_buildings.txt`, `common/buildings/resource_district_buildings/*.txt`
  * Main buildings of regular and resource districts
    * => `common/script_values/carnx_slave_trade_values.txt`
      * `carnx_*_demand_combined_level_value`: each district is mapped to exactly one demand building
* `common/culture/cultures/*.txt`
  * Cultures of the historical slave exporters
    * => `common/scripted_triggers/carnx_slave_trade_triggers.txt`
      * `carnx_is_slave_exporter_historical_trigger`
* `common/culture/pillars/00_heritage.txt`
  * All heritages
    * => `common/scripted_triggers/carnx_slave_trade_triggers.txt`
      * `carnx_is_slavery_tolerant_historical_trigger`: all heritages, with the ones that aren't tolerant in comments
* `common/domiciles/buildings/00_merchant_company_buildings.txt`
  * Trader buildings such as `merchant_company_precious_metals_traders_*`, and their constants
    * => `common/domiciles/buildings/carnx_merchant_company_buildings.txt`
      * `merchant_company_carnx_slave_traders_*`
* `common/domiciles/buildings/00_yurt_buildings.txt`
  * `yurt_main_*`
    * => `common/script_values/carnx_slave_trade_values.txt`
      * `carnx_yurt_level_value`
* `common/event_themes/00_event_themes.txt`
  * `merchant`: icon and sound
    * => `events/carnx_decision_events_1000.txt`
      * `carnx_decision_events.1000`: `override_icon` and `override_sound` for merchants
* `common/landed_titles/00_landed_titles.txt`
  * Baronies of the slave trade sites
    * => `common/scripted_effects/carnx_slave_trade_effects.txt`
      * `carnx_add_slave_trade_sites_effect`
* `common/modifiers/trade_good_price_modifiers.txt`
  * Static price modifiers of each trade good
    * => `common/modifiers/carnx_trade_good_price_modifiers.txt`
      * `trade_good_carnx_slaves_*_modifier`
* `common/religion/religion_types/*.txt`
  * `islam_religion`, `hinduism_religion`, `buddhism_religion`, `taoism_religion`, `zoroastrianism_religion`
    * => `common/scripted_triggers/carnx_slave_trade_triggers.txt`
      * `carnx_needs_slave_soldiers_trigger`, `carnx_needs_temple_slaves_trigger`
* `common/script_values/00_basic_values.txt`
  * `intimidated_reason_value`
    * => `common/script_values/carnx_slave_values.txt`
      * `carnx_intimidated_reason_value`
  * `cowed_reason_value`
    * => `common/script_values/carnx_slave_values.txt`
      * `carnx_cowed_reason_value`
* `common/scripted_effects/00_court_position_effects.txt`
  * Court position `*_title_accepted_effect`, `*_title_revoked_effect`, `*_title_invalidated_effect`
    * => `common/scripted_effects/carnx_court_position_effects.txt`
      * `carnx_*_title_*_effect`: call the vanilla effect where vanilla has one, else copy the vanilla position's `on_court_position_*` block
* `common/scripted_triggers/00_court_position_triggers.txt`
  * Court position validity triggers
    * => `common/scripted_triggers/carnx_court_position_triggers.txt`
* `common/scripted_effects/00_prison_effects.txt`
  * `execute_prisoner_effect`
    * => `common/scripted_effects/carnx_slave_effects.txt`
      * `carnx_enslave_effect`
* `events/dlc/gdp/gdp_visit_holding_decision_event.txt`
  * `gdp_visit_holding_decision_event.1000`: title, description, and leave option texts
    * => `events/carnx_decision_events_1000.txt`
      * `carnx_decision_events.1000`: title, description, and leave option texts for merchants

## Miscellaneous

### Court Positions

* For new councillor or court positions that could be held by slaves:
  * Adapt the position itself and all effects, modifiers, and triggers.
  * Consider updating `carnx_vanilla_court_position_traits_character_value` for aptitude traits.

### Trade Goods

* For new vanilla objects that list trade goods or trade good categories by name, such as custom localizations, triggers, effects, or categories, add slaves where they fit.
