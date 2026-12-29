# BlackNovaTraders – Core Rules Specification (SPEC.md)

*Generated from the repository `rewlf2/BlackNovaTraders`. All server‑coupled code (MySQL/SQL queries, PHP sessions, CGI output, cron jobs) has been stripped out; only the logical rules that affect game balance are kept.*

---

## 1. Core Constants  *(defined mainly in `bnt/config/config.php` and used throughout the codebase)*

| Constant | Value | Meaning / Use |
|----------|-------|---------------|
| `$bounty_maxvalue` | `0.15` | Maximum fraction of a player’s score that can be placed as a bounty per attack (`attack.php:175`). |
| `$bounty_ratio` | `0.75` | If `target_score / attacker_score < 0.75` the attack generates a federation bounty (`config.php:159; attack.php:158`). |
| `$level_factor` | `1.5` | Base multiplier for “level‑effectiveness”: `amount = level_factor ^ item_level` (used for ship stats, damage, upgrade cost, etc.) (`config.php:100`). |
| `$upgrade_factor` | `2` | Numeric base for upgrade‑cost exponent: `cost = upgrade_cost * (upgrade_factor ^ level_difference)` (`config.php:99`). |
| `$upgrade_cost` | `1000` | Base price multiplier for all ship‑system upgrades (`config.php:98`). |
| `$torp_dmg_rate` | `10` | Damage contributed by a single torpedo (`config.php:113`). |
| **Resource‑price globals** (included via `gen_score.php`) | `torpedo_price`, `armor_price`, `fighter_price`, `ore_price`, `organics_price`, `goods_price`, `energy_price`, `colonist_price` | Unit prices used when computing a ship’s / planet’s score. |
| **Developer‑device prices** (also in `gen_score.php`) | `dev_beacon_price`, `dev_emerwarp_price`, `dev_warpedit_price`, `dev_minedeflector_price`, `dev_escapepod_price`, `dev_fuelscoop_price`, `dev_lssd_price` | Cost per device when scoring a ship. |
| **Base resource values** (in `gen_score.php`) | `base_ore`, `base_goods`, `base_organics`, `base_credits` | Added to planet‑score formulas. |

*All other numeric constants (e.g. `sector_max`, `universe_size`) are read from the per‑instance `config.php` that is **not** tracked in the repo; treat them as instance‑specific constants.*

---

## 2. Data Structures (the “shape” of the main in‑memory objects)

| Table / Entity | Key Fields (most often used) | Comments |
|----------------|-----------------------------|----------|
| **`ships`** | `ship_id`, `character_name`, `password`, `email`, `ship_name`, `ship_destroyed` (`Y/N`), `hull`, `engines`, `power`, `computer`, `sensors`, `armor`, `shields`, `beams`, `torp_launchers`, `cloak`, `credits`, `turns`, `turns_used`, `ship_ore`, `ship_organics`, `ship_goods`, `ship_energy`, `ship_colonists`, `ship_fighters`, `torps`, `armor_pts`, `rating`, `sector`, `dev_beacon`, `dev_warpedit`, `dev_genesis`, `dev_minedeflector`, `dev_escapepod`, `dev_fuelscoop`, `score` (denormalised) | Core combatant / player entity. |
| **`planets`** | `planet_id`, `owner` (ship_id), `organics`, `ore`, `goods`, `energy`, `colonists`, `fighters`, `base` (`Y/N`), `torps` | Planet ownership contributes to a player’s total score. |
| **`universe`** | `sector_id`, `zone_id`, `distance` | Sector‑level map; distance is used for travel‑time / turn consumption. |
| **`zones`** | `zone_id`, `allow_attack` (`Y/N`) | Determines whether attacks are permitted in a given zone. |
| **`ip_bans`** | `ban_mask`, `ip_address` | Admin‑side IP blocking (not central to balance). |
| **`bounty`** | `bounty_on`, `placed_by`, `amount` | Records active bounties on a ship. |
| **`addon_event_calendar_events`** (add‑on) | `event_id`, `title`, `summary`, `body`, `starts_at`, `ends_at`, `visibility`, `cta_label`, `cta_url` | Ops‑beacon / event calendar – does **not** affect core game balance. |

*All other tables (e.g. `ibank_accounts`, `logs`, `movement_log`) are used for accounting / logging and are omitted from the balance spec.*

---

## 3. Key Formulas (balance‑relevant; server‑SQL removed)

### 3.1 Score Generation  (`includes/gen_score.php`)

```
ship_score  = Σ( level_i = ROUND(pow($upgrade_factor, stat_i)) ) * $upgrade_cost
            + Σ( equipped_items_price )
            + planet_score
            + bank_score   (balance – loan)

planet_score = SUM(planets.organics)*$organics_price
            + SUM(planets.ore)*$ore_price
            + SUM(planets.goods)*$goods_price
            + SUM(planets.energy)*$energy_price
            + SUM(planets.colonists)*$colonist_price
            + SUM(planets.fighters)*$fighter_price
            + (planet.base='Y' ? base_credits : 0)
            + SUM(planets.torps)*$torpedo_price

bank_score   = (balance – loan) from ibank_accounts

final_score  = ROUND( sqrt(ship_score + planet_score + bank_score) )
            (capped at 0)
```

*The function is called `gen_score($ship_id)` and stored back into `ships.score`.*

### 3.2 Bounty Generation (`attack.php:175`)

```
if ( (target_score / attacker_score) < $bounty_ratio
    && target_email !~ /\\@xenobe$/ ) {
    bounty_amount = ROUND( attacker_score * $bounty_maxvalue );
    INSERT INTO bounty (bounty_on, placed_by, amount)
          VALUES ( attacker_ship_id , 0 , bounty_amount );
}
```

*If the attacker has a federation bounty on the target, the check is skipped.*

### 3.3 Combat Success / Detection Chance (`attack.php:207‑212`)

```
$success = (10 - $target_cloak + $player_sensors) * 5;
if ($success < 5)  $success = 5;
if ($success > 95) $success = 95;
```

*Higher sensors increase chance to detect a cloaked target.*

### 3.4 Flee Chance (`attack.php:214‑217`)

```
$flee = (10 - $target_engines + $player_engines) * 5;
```

*If `mt_rand(1,100) < $flee` the attacker flees, losing one turn.*

### 3.5 Torpedo Damage (`attack.php:233‑234; combat.php:103,256,752`)

```
torpedo_damage = $torp_dmg_rate * $torpedo_count;
```

*`$torp_dmg_rate = 10` (constant).  `$torpedo_count` is derived from `pow($level_factor, torp_launchers)` (see §3.8).*

### 3.6 Beam / Shield Absorption (`includes/num_beams.php`, `includes/num_shields.php`)

```
NUM_BEAMS($beams_level)   = round( pow($level_factor, $beams_level) * 100 );
NUM_SHIELDS($shields_level) = round( pow($level_factor, $shields_level) * 100 );
```

*These values are subtracted from the attacker’s energy before damage is applied.*

### 3.7 Upgrade Cost (`config.php:98‑99; attack.php:655‑656; combat.php:566,1141`)

```
ship_system_value = $upgrade_cost *
       Σ  ( pow($upgrade_factor, stat_level) )
```

*Summed over hull, engines, power, computer, sensors, beams, torp_launchers, shields, armor, cloak.*

### 3.8 Torpedo Launchers / Weapon Power (`attack.php:222‑228; combat.php:52,58,747`)

```
torp_launchers_power = round( pow($level_factor, $torp_launchers) ) * 10;
```

*Used both for damage calculation and for the “number of torpedoes” in a round.*

### 3.9 Score‑Based Bounty Ratio Check (`attack.php:158`)

```
if ( (target_score / playerscore) < $bounty_ratio || $target_turns_used < $bounty_minturns )
```

*`$bounty_minturns` is another constant from `config.php` (value = 0 by default).*

### 3.10 Salvage Value after Combat (`attack.php:655‑656`)

```
ship_value = $upgrade_cost *
       Σ ( pow($upgrade_factor, target_stat) )
ship_salvage_rate = mt_rand(10,20);
salvage = ship_value * ship_salvage_rate / 100;
```

*Credits and resources are returned to the attacker.*

---

## 4. Round / Time‑Progress Logic

| Aspect | Current implementation | What it means for a *single‑player / turn‑based* conversion |
|--------|-----------------------|-------------------------------------------------------------|
| **Turns per ship** | Each ship has a `turns` counter (integer).  Actions (attack, move, upgrade) decrement `turns` by 1. When `turns` reaches 0 the ship cannot act until the next “game tick”. | In a pure turn‑based setting, **one player action = one turn**.  The `turns` counter can be treated as the *action budget* for the round; after the budget is exhausted the round ends. |
| **Tick / cron** | No explicit cron jobs were found in the repo.  Turn advancement is driven by player requests (each HTTP request that performs an action also reduces `turns`). | To convert to a single‑player round, **remove the per‑action decrement** and instead give the player a *fixed budget* (e.g. 5 turns per round) that they may allocate as they wish. |
| **Sector / Zone transitions** | Moving to a new sector consumes 1 turn (implicit in `attack.php` and `traderoute.php`).  Zone `allow_attack` may block attacks. | In a single‑player round, movement can be modelled as “spend 1 turn to change sector”.  If the zone blocks attacks, simply skip the combat step. |
| **Score recalculation** | `gen_score()` is called after any change that modifies ship/planet assets (admin, upgrade, combat). | After each round, recompute the player’s score using the same `gen_score` formula; the resulting integer becomes the round‑ending score. |
| **Bounty timing** | bounty is created instantly when the ratio condition is met (`attack.php:158`). | In a round‑based game, award the bounty **at the end of the round** if the condition held during any attack within that round. |
| **Device timers** (e.g. `dev_emerwarp`, `dev_fuelscoop`) | Some devices have a limited number of charges; each use decrements the charge. | Treat charges as “uses per round”.  If a device runs out, it simply becomes unavailable until the next round (or can be repaired). |

**Bottom line for a single‑player conversion:**  
- Give each player a *turn budget* (e.g. 5–10 turns per round).  
- Every chosen action (attack, move, upgrade, use device) consumes one unit from that budget.  
- At the end of the budget, compute final scores, apply bounty rules, and start a new round.  
- All constants (`$bounty_maxvalue`, `$bounty_ratio`, `$level_factor`, `$upgrade_factor`, `$torp_dmg_rate`, etc.) remain unchanged; only the *trigger* for decrementing turns changes from “per HTTP request” to “per chosen action within the round”.

---

## 5. Unclear / Hard‑coded Formulas that Appear Directly in HTML / PHP‑Output

| File (relative to repo) | Line(s) | What is hard‑coded / ambiguous |
|--------------------------|---------|--------------------------------|
| `bnt/admin.php` | 221 | `echo "<input type='text' name='hull' value=\\\"$row[hull]\\\">";` – the displayed value is a raw DB field; no formula, but the *pattern* of embedding DB values in HTML can be error‑prone. |
| `bnt/admin.php` | 228 | `echo "<input type='text' name='engines' value=\\\"$row[engines]\\\">";` – same as above. |
| `bnt/admin.php` | 235 | `echo "<input type='text' name='power' value=\\\"$row[power]\\\">";` – same. |
| `bnt/attack.php` | 207 | `$success = (10 - $targetinfo['cloak'] + $playerinfo['sensors']) * 5;` – the *calculation* is inline PHP, but the resulting HTML (e.g. “You have a X % chance to detect”) is not shown; the formula is clear. |
| `bnt/attack.php` | 214 | `$flee = (10 - $targetinfo['engines'] + $playerinfo['engines']) * 5;` – same comment. |
| `bnt/attack.php` | 233 | `$playertorpdmg = $torp_dmg_rate * $playertorpnum;` – torpedo damage formula embedded in the combat display. |
| `bnt/attack.php` | 234 | `$targettorpdmg = $torp_dmg_rate * $targettorpnum;` – same. |
| `bnt/combat.php` | 151 | `$attackerfighterslost+=$planettorps * $torp_dmg_rate;` – damage‑allocation formula inside a combat loop. |
| `bnt/combat.php` | 256 | `$planettorpdamage = $torp_dmg_rate * $planettorps;` – planetary torpedo damage. |
| `bnt/combat.php` | 752 | `$targettorpdmg = $torp_dmg_rate * $targettorpnum;` – target torpedo damage. |
| `bnt/includes/num_beams.php` | 28 | `return round (pow ($level_factor, $level_beams) * 100);` – beam‑count formula (used when rendering “NUM_BEAMS” in HTML). |
| `bnt/includes/num_shields.php` | 28 | `return round (pow ($level_factor, $level_shields) * 100);` – shield‑absorption formula. |
| `bnt/includes/num_fighters.php` | 28 | `return round (pow ($level_factor, $level_computer) * 100);` – fighter count. |
| `bnt/includes/num_holds.php` | 28 | `return round (pow ($level_factor, $level_hull) * 100);` – hold capacity. |
| `bnt/includes/num_armor.php` | 28 | `return round (pow ($level_factor, $level_armor) * 100);` – armor points. |
| `bnt/includes/num_torpedoes.php` | 28 | `return round (pow ($level_factor, $level_torp_launchers) * 100;` – torpedo count. |

*These lines are flagged because the *mathematical relationship* is embedded directly in the PHP that generates HTML; if you later move to a template‑engine or separate front‑end, the formulas must be extracted into reusable functions.*

---

## 6. What Was **Excluded** (server‑coupled code)

| Category | Reason for exclusion |
|----------|----------------------|
| **All `SELECT / INSERT / UPDATE` queries** (e.g. `bnt/admin.php` lines that call `$db->Execute(...)`) | Directly touch the MySQL backend; not part of the *game‑logic* balance. |
| **Session handling** (`updatecookie()`, `$_SESSION` usage) | Infrastructure, not a rule that affects balancing. |
| **CGI / PHP output (`echo`, `print` statements that render HTML)** | Presentation layer; only the underlying formulas are kept. |
| **Cron / scheduled jobs** | No explicit cron found; turn advancement is request‑driven. |
| **Add‑on code (`addons/event_calendar/`, `addons/ops_beacon/`)** | Optional extensions; they do not influence core game balance. |
| **Vendor libraries (PHPMailer, ADOdb, etc.)** | External dependencies; only the constants they expose (e.g. `$torp_dmg_rate`) are kept. |

---

### How to Use This SPEC

1. **Balance tweaking** – Adjust the constants listed in §1 (e.g., change `$bounty_ratio` or `$upgrade_factor`) and recompute the derived formulas (§3) to see the effect on scores, bounties, and salvage.  
2. **Single‑player conversion** – Apply the “turn‑budget” model from §4; all formulas stay exactly the same, only the *trigger* for decrementing turns changes.  
3. **Front‑end migration** – Pull the “hard‑coded” formulas from §5 into dedicated functions (e.g., `calculateBeamPower($level)`, `calculateShieldAbsorption($level)`) so the UI can call them without duplicating the logic.  
4. **Debugging** – When a player reports “bounty not granted”, verify the ratio check (`target_score / attacker_score < $bounty_ratio`) using the numeric values from the player’s ship/planet score (computed via `gen_score`).  

--- 

*End of SPEC.md*