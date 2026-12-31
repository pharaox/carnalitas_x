# Carnalitas Slavery Reimagined (CSR)

CSR is a CK3 mod that reworks the slavery system of Carnalitas, aiming at improved balance and better integration with other aspects of the game. `README.md` gives an overview of its features.

GitHub: [pharaox/carnalitas_x](https://github.com/pharaox/carnalitas_x)

@../../ck3/.claude/CLAUDE.md
@../../xxx_compatch/scripts/.env
@../README.md

## Context

- **Bases**: CSR requires Carnalitas, `../carnalitas`. Its slavery decisions come from `../vls`, which `make update-deps` copies in.
- **Specs**: `docs/specs` has the designs of larger features. Read the relevant spec before changing its feature:
  - `001-slaves-trade-good.md`: slaves as a trade good, with their own districts, buildings, and trade
- **Overrides**: the *Changes to Vanilla* section of `README.md` lists the vanilla objects that CSR overrides. `misc/files.md` lists the ones that CSR depends on without overriding them.
- **Tiger**: run with `make tiger` in the CSR root.

## Guidelines

### General

- Execute all commands in the CSR root, `carnalitas_x` in `PROJECTS_MODS_DIR`.
- CSR's own files have LF line endings.

### Naming

- New files and objects start with `carnx_`.
- Files that override vanilla objects are named `zzz_carnx_<vanilla-filename>`, unless the load order needs another name, such as `00_zzz_carnx_trade_good_categories.txt`.
- Mark each changed line of a vanilla override with a `# CSR: <description>` comment.

### Conventions

- **Symmetry**: opposite effects, triggers, and decisions, such as add and remove, upgrade and downgrade, or encourage and discourage, have the same structure, names, and usage. Breaking it needs an explicit, well-motivated decision.
- **Comments**: short ones on the more important objects, such as "Does something" or "Represents something", and ones that break long lists into sections. No separator lines, no references to the spec, and no reasons for parameters, which go in the spec.
- **Texts**: never "masters", ownership and trade are described in a neutral way.
- **Names**: values end with `_value`, except for chances and multipliers. Scopes have short names without the mod prefix, and temporary scopes are used where they are enough. Variables keep the prefix. Use `min` and `max`, not `smallest` and `largest`.
- **Simplicity**: inline a simple trigger that is used once, use vanilla's defines such as `define:NProvince|MAX_DISTRICTS`, and no `count` in a `while` with a `limit`.

### Specs

- Keep the design agnostic of observer games: it states targets and decisions, and that observer games stay within the targets. Vanilla facts and design parameters are fine.
- Keep texts concise and neutral. Don't write "Proposal" in a list of open questions.

## Engine Facts

- **Needs by good**: CSR's buildings declare their need by good, so `trade_category_need` returns 0 for slaves. Use `trade_good_need`, `trade_good_surplus`, and `trade_good_unfulfilled_need` with the good.
- **Quoted triggers**: the form `"trade_good_need(trade_good_type:trade_good_carnx_slaves)"` works in game, also for `production_of_trade_good_type`, `trade_good_surplus`, and `trade_good_unfulfilled_need`. Tiger reports it, so `ck3-tiger.conf` ignores it in `carnx_stats_values.txt`. There is no tiger issue yet, but #388 on `variable_map(...)` may be related.
- **Debug log**: `carnx_debug_log_effect` writes to `debug.log`, and `carnx_error_log_effect` to `error.log`, both only in debug mode. The yearly statistics of the slave trade go to `error.log`.
