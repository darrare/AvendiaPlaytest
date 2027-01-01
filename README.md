# Avendia — Closed Alpha Playtest

Welcome to the playtest repository for **Avendia**! This repo hosts the latest Android and Windows test builds and serves as our central bug tracker.

## 📥 Download Latest Build
Grab the newest `.apk` (Android) or `.exe` (Windows) directly from the **[Latest Release](https://github.com/darrare/AvendiaPlaytest/releases/latest)** page under **Assets**.

### How to Install on Android
1. On your Android device, tap the link above and download the `.apk` file from the **Assets** dropdown at the bottom of the release notes.
2. Open your **Files** or **Downloads** app and tap the downloaded `.apk`.
3. If prompted, tap **Settings** and enable **Allow from this source** for your browser or file manager.
4. If Google Play Protect shows a warning (normal for early indie builds not yet on the Play Store), tap **More details** → **Install anyway**.
5. *Updating:* As long as you install the new APK over the existing app without uninstalling first, your save data will carry over.

### How to Play on Windows
1. Download the `.exe` file from the **Assets** dropdown at the bottom of the release notes (64-bit Windows 10 or 11). There is nothing to install.
2. Double-click it to play. If Windows SmartScreen shows a warning (normal for early indie builds that are not code-signed), click **More info** → **Run anyway**.
3. *Updating:* Download the new `.exe` and delete the old one. Your save is stored separately and will carry over. Android and Windows saves are not shared.

---

## ⚠️ Known Issues & Placeholders
Please check this list before submitting a bug report—we are already aware of these items and are actively working on them:

* **Placeholder Art & Animations:** Many character sprites, enemy models, icons, and UI elements are currently temporary assets and will be replaced in upcoming updates.
* **Audio / SFX:** Sound effects and background music are still work-in-progress or missing in several areas.
* **Save Compatibility:** Major balance or progression updates during the beta may occasionally require a save wipe (we will note this in the Changelog if it happens).

## 🐛 Reporting Bugs & Feedback
Found a crash, visual glitch, or balance issue? 
* Open a **[New Bug Report](https://github.com/darrare/AvendiaPlaytest/issues)** (or click the **Issues** tab above).
* Check existing open issues first to see if someone else already reported it—if so, leave a thumbs-up or add extra details in a comment!

---

## 🗺️ Beta Roadmap
Here is what we are currently focusing on for upcoming test builds:

### 🔨 In Progress (Next Up)
* Core combat feel, skill responsiveness, and 1st-job balance tuning
* Replacing temporary placeholder art and UI icons
* Fixing high-priority crashes and soft-locks reported by testers

### 📅 Planned for Later Beta Builds
* Additional maps, monster varieties, and boss encounters
* Sound effects, ambient audio, and music tracks
* Expanded progression systems and quality-of-life settings

---


## 📋 Changelog

### v0.1.5-alpha (2026-12-31)

**Before you update:** your save still loads. Loose gems turn into Gem Fragments, and your old Anvil damage and Cauldron health ranks move into the new Prism.

#### New Features
- **A new look:** the whole interface is now painted, from the windows and icons to the world map.
- **Rifts:** an endless solo challenge. Fight through four kinds of monsters, then beat the guardian for all the rewards.
- **Codex:** a book that explains stats, skills, materials, monsters and rules.
- **The Prism:** spend Gem Fragments at the Anvil to make all your heroes stronger.
- **Station upgrades:** the Anvil, Crafting Bench and Cauldron each have their own upgrades.
- **Play while Auto Mode is on:** just move, jump or click. Auto continues when you let go.
- **Change your keys** in Options, and save or load a copy of your account.

#### Balance & Gameplay Changes
- Gems cost only Gem Fragments and are raised right inside your gear.
- Salvaging gear gives Gem Fragments and shows what you got.
- Gear icons show their gem sockets.
- The Roster shows all eight heroes on one screen.
- The skill tree now runs from left to right.
- The bank has filters.

#### Bug Fixes
- Windows no longer overlap at the largest interface size.
- Windows and cards no longer change size when you switch tabs or buy upgrades.
- The health, resource and EXP bars are no longer oversized during the tutorial.

#### For Testing Only: 2nd Jobs
- The eight 2nd jobs are still test content. They are not part of the original release and may change or disappear.

*This is a test build with debug tools under **Options → Debug menu**. Some of them replace or wipe your save. If you use them, please say so in your reports.*

### v0.1.4-alpha (2026-12-29)

**Before you update:** your save still loads. Talent points stay where they are, but most special talents now do something else, so look through your tree. Resetting it is free.

#### New Features
- **Rebuilt talents:** 159 talents across all classes and jobs were redesigned. The big ones now change how you play, and the smaller ones build on them.
- **Potion belt:** potions never run out. They recharge over time and when you defeat enemies, and your hero drinks them automatically. New potions include Second Wind, Quicksilver, Chain Brew and the Giant's Draught.
- **Skill labels:** every skill shows labels such as Melee, Projectile or Area, and every talent shows which of your skills it works with.
- **Quicker talent changes:** double-tap a basic talent to fill it.
- **Auto Mode per spec:** each of a hero's two specs keeps its own Auto Mode settings.
- **Combat log:** record your damage from Options, for boss fights only if you like.

#### For Testing Only: 2nd Jobs
- Eight 2nd jobs, two per class, with levels up to 100. **They are not part of the original release** and may change or disappear.
- Beat the Corrupted Arbiter and finish the story to meet Warden Tamsin in the village, or use **Pass the 2nd Job Trial** in the Debug menu.

#### Balance & Gameplay Changes
- **Smaller skills:** many class skills hit a smaller area or fewer enemies, and Mage skills cost less Mana. Big areas now come from your build.
- **Starfall** hits the five closest enemies instead of the whole screen, and **Arrow Rain** covers one platform.
- **Earthshatter** hits the toughest enemy in front of you hardest.
- **Shadow Dash** rests for half a second after each dash.
- **Rogue finishers** grow stronger with every extra Combo Point.
- **Talents** no longer give endless dashes.
- **Monsters** now return in waves across the whole map.
- **Map Mastery:** 20 stars per map, with bonuses that count only on that map.
- **Mega-Crits** hit harder.
- **Long-term upgrades** rotate through all material tiers, so older maps stay useful.
- **Gear comparison** now ignores upgrades and gems, so it is easier to read.

#### Bug Fixes
- Three talents that promised an extra dash charge now give it.

*This is a test build with debug tools under **Settings → Debug menu**. Some of them replace or wipe your save. If you use them, please say so in your reports.*

### v0.1.3-alpha (2026-12-28)

**Before you update:** your save still loads, but a new character is recommended, because skills, talents and gear changed a lot. Your talent points are refunded once, and a second ring goes back to your bag.

#### New Features
- **New talent trees:** each branch now has two lanes you can switch between halfway, with more talents that change how you play.
- **New utility skills at Lv. 12:** the Warrior's Chain Pull drags enemies to you, the Mage's Starfall hits everything on screen, and the Rogue's Death Mark marks enemies on its own. The Hunter keeps Arrow Rain.
- **Mr. Moneybags:** rescue him from the Suncrest Moth (Lv. 33) to buy six endless upgrades with gold.
- **Trinkets:** a new gear slot with a random damage stat. It replaces the second ring.
- **Time Crystals:** use one to get an hour of idle gains at once.
- **Rare gear bonuses:** some pieces can roll a special line, such as an extra mobility charge or an extra projectile.
- **Map Mastery on the World Map:** see each map's stars, rewards and progress.

#### Balance & Gameplay Changes
- **Skill bar:** five buttons, each with a fixed job. Skills are no longer moved around.
- **Gear drops:** monsters drop gear far less often, and only their own special pieces, in any rarity. No stat raises the chance.
- **Gold:** all your heroes now share one wallet.
- **Long-term upgrades:** station, Clan Hall and hawk upgrades now have 200 ranks. Each monster in the Bestiary has ten.
- **Rescues:** Rowan and the Clan Hall now come at Lv. 16. Hale comes at Lv. 35, but parts of the camp work before that.
- **Hero slots:** they now open from the combined levels of all your heroes.
- **Maps:** monsters stand on almost every platform, and all monsters on a map share one level. Wind columns and bounce mushrooms are gone; ladders replace them.
- **Teleporting:** a road map opens for teleport as soon as you reach its kill count.
- **Leveling:** Lv. 10–19 need 30% less EXP.
- **Overkill:** it takes more power to count one defeat as several.
- **Gathering:** monsters ignore you and can't hurt you while you gather.
- **Idle gains:** heroes left in a town or boss room earn nothing. To earn from gathering, leave your hero while they are gathering.
- **Switching heroes:** cooldowns, health and the potion timer are kept, and time away counts.
- **Daily resets:** bounties and boss chests now reset at midnight your time.
- **Potions:** auto-heal now starts at 80% health for every hero. You can change it.
- **Hunter:** crossbows are now bows.

#### Bug Fixes
- Auto Mode no longer struggles with jumps when your hero is fast.
- Auto Mode no longer uses Phase Blink or Skybreaker Leap when you have switched them off.
- Mage and Hunter basic attacks hit the monster right in front of you first.
- Your potion auto-heal setting is now remembered after a restart.
- A rescued captive's `?` shows as soon as the cage opens.
- Clan and boss augment cards no longer pause the game.
- Buying Clan Hall upgrades should feel smoother.

*This is a test build with debug tools under **Settings → Debug menu**, including one that wipes your save and a new test multiplier for EXP, gold and drops. If you use them, please say so in your reports.*

### v0.1.2-alpha (2026-12-27)

**Before you update:** a new character is recommended. Your save still loads, but old gear keeps its old stats, which don't fit the new balance. Because the talent trees changed, you may also find your talent points refunded.

#### New Features
- **Windows version:** play on a 64-bit Windows PC. Download the `.exe` and run it, no installation needed. Android and Windows saves are separate.
- **New talent branches:** every class now has a branch for groups, one for bosses and a third with its own style. New branches include Colossal Cleave (Warrior) and Fire Arrows, Sniper and Ricochet (Hunter). The Mage's Arcane branch now echoes your big spells.
- **New skills:** the Rogue's Shadow Dash replaces Grapple, and the Hunter's Arrow Rain replaces Field Device. The Hunter's Vault now fires arrows.
- **Clan Hall:** rescue Clanmaster Rowan (Lv. 35) for job banners and four upgrades that help all your heroes.
- **Station power upgrades:** spend materials on six lasting upgrades, such as damage, health and gear strength, for every hero.
- **Daily boss chests:** one per day for each boss, with up to 3 saved.
- **12 boss augments:** rare permanent bonuses to loot, gathering, crafting and idle time.
- **Short damage numbers** (such as 11.3k), on by default. You can switch them off in Settings.

#### Balance & Gameplay Changes
- **Bosses:** standing on a platform no longer keeps you safe. Bosses leap, aim at you or break platforms, and they take no damage from outside the arena.
- **Boss aura:** all healing you receive is halved during a boss fight.
- **Monsters:** tougher, harder-hitting and in larger groups on the road maps.
- **Leveling:** slower after Lv. 20. Lv. 50 should take about 50 hours, and later maps need more kills to open.
- **Classes:** damage is now much closer between classes. The Mage spends Mana in bursts, then recovers.
- **Stats:** Haste speeds up attacks and casts, and the new Tempo shortens cooldowns. Life on Hit is now Life on Kill. Gear and gems give less crit.
- **Crafting:** choose a gear slot and pick a guaranteed stat. Catalysts, lures and transmuting are gone.
- **Masterworking:** all gear can reach +20, and upgrades are worth more.
- **Rescues:** craftsmen now return at different points: Bench and Anvil at Lv. 11, Camp at 16, Cauldrons at 23.
- **Bags:** bag upgrades now apply to all your heroes.
- **Idle gains:** now 20% of what your hero really earns in Auto Mode. The Roster shows the numbers.
- **Auto Mode:** you can now set whether Auto uses your mobility skill as an attack or only to reach far targets.

*This is a test build with debug tools under **Settings → Debug menu**, including one that wipes your save. If you use them, please say so in your reports.*

### v0.1.1-alpha (2026-12-26)

#### New Features
- **Debug menu:** this is a test build, so you can open debug tools from **Settings → Debug menu**, and test maps are available.
  - **Careful:** the debug options include wiping your save.
  - If you use debug tools, please say so in any bug or balance report.

There are no gameplay changes or bug fixes in this build. Install it over `v0.1.0-alpha` to keep your save.

### v0.1.0-alpha (2026-12-26)

#### New Features
- **Four classes:** Warrior, Mage, Rogue and Hunter, each with its own skills and talent tree.
- **World 1 (levels 1–50):** a tutorial, Greenhollow Village and a road of 20 maps, with a final trial behind a sealed door.
- **Rescue the craftsmen:** defeat bosses on side branches to open new crafting stations in town.
- **Crafting:** craft gear sets, improve them at the Anvil, brew at the Cauldrons, and trap and cook at the Trapper's Camp.
- **Gathering:** six professions that level up as you use them.
- **Roster:** play several heroes who share a bank and materials.
- **Auto Mode and offline gains:** your heroes can fight or gather for you, and earn while you're away.
- **Long-term goals:** Bestiary levels, harder boss tiers, contracts, achievements and titles.
- **Touch controls** for Android phones.

*Art and sound are placeholders. This is an early alpha, so a save wipe may be needed later.*
