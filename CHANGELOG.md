# Changelog

## 0.10.1 — 2026-12-19

- Verified on Foundry v14 (14.369): every compendium entry loads there. Foundry v13 still works. No content
  changes.

## 0.10.0 — 2026-11-20

Requires sr2e 0.161.0 (the Reflex Recorder's rules).

### Added
- **Reflex Recorder (Concentration)** (p.27: Body Cost .1, 10,000¥, Availability 5/6 days): learns one concentration
  of one skill. Both recorders carry the system's `reflex-recorder` rule and its fields (size, recorded skill,
  recorded concentration), so the system gives their die; the General one's notes say how to set it.

## 0.9.0 — 2026-11-15

Requires sr2e 0.156.0 (citations).

### Added
- **Citations**: every catalog item (and vehicle) records the page it's printed on (`system.citation`), shown as a badge on its sheet (needs sr2e 0.156.0+). `npm run validate` now fails an entry without one.

## 0.8.0 — 2026-11-15

### Added
- The improved datajack carries its identity (Rigger 2 p.17: Perception dice while rigging; sr2e 0.154.0, Part 4b).

## 0.7.3 — 2026-10-23

### Fixed
- **Implants arrive installed.** Its 16 cyberware and 22 bioware items were stored as uninstalled
  spares: buying cyberware in play skipped the cybersurgery (sr2e 0.108+), and neither counted (Essence,
  Body Index) until someone ticked Installed. A spare is still possible: untick Installed. Re-import an
  item to pick this up.

## 0.7.2 — 2026-10-16

### Added
- **Icons for the last eight items on stock art:** ACTH Inhaler, Atropine, Cyanide,
  Hyper, Kamikaze, MAO, MAO Injector and the Ares Squirt. Every item in the module now
  has its own art.

## 0.7.1 — 2026-09-26
### Changed
- **Now requires sr2e 0.100.0**, for the substance tracking these flags drive.
- ACTH is flagged to switch on the adrenal pump, MAO and the MAO Injector as
  not stacking, and the Adrenal Pump as the pump, for the system's substance
  tracking. The Adrenal Pump's image is unchanged.
- MAO and the MAO Injector are flagged to limit an active adrenal pump
  (p.100), which the system now applies.

## 0.7.0 — 2026-09-25
### Changed
- **Now requires sr2e 0.99.0.** The drugs carry data for the system's Use a
  dose and its drug automation (Kamikaze absorption, Hyper overload and TN
  penalties, Atropine's skill penalties), which first shipped in 0.99.0.

### Added
- **Drugs and toxins** (Shadowtech p.95–100), in the Shadowtech Gear
  compendium: **ACTH Inhaler** (6 doses), **Atropine**, **Cyanide**, **Hyper**,
  **Kamikaze**, **MAO** and the **MAO Injector** (6 doses, no Stun), plus the
  **Ares Squirt** dart gun (p.92). All values were read from the rendered
  pages and the Equipment Table.
  - Each carries its data for the system's **Use a dose**: damage code,
    duration, addiction, tolerance and strength, plus notes for the GM.
  - Kamikaze and MAO carry their attribute and Initiative effects.
  - Kamikaze carries its 4-box absorption and is a stimulant (a second dose
    is overuse). Hyper carries its damage overload and TN penalties, and
    Atropine its skill TN penalties. The system automates all of them.
  - On an sr2e version without Use a dose, they install as ordinary gear.
- The printed first-edition codes (5D2, 4S2 …) use Staging 2, SR II's fixed
  staging, so they carry over unchanged (core p.277–278).
- `tools/gen-drugs.mjs` writes only these items and keeps any image already
  set, so re-running it never un-wires item art.

### Changed
- Dev notes: cultured bioware's ×4 price **is** applied by the system now,
  and a neural implant set to Cultured no longer double-counts.

## 0.6.1 — 2026-07-31

### Fixed
- **A Softlink couldn't run a LinguaSoft.** The system found chip readers by
  name ("chipjack", "datajack"). The Softlink now declares its access ports
  (sr2e 0.72.0's `accessPorts`), so it counts as a reader. Ports equal its Level;
  raise them with the Level.

## 0.6.0 — 2026-07-26

### Added
- Custom art for all 52 documents, replacing Foundry's stock icons: bioware as
  grown tissue in nutrient canisters, cyberware as machined chrome, and gear as
  medical and pharmaceutical kit.

### Fixed
- The README said sr2e 0.36.0 was required; it is 0.38.0 (bone lacing and
  articulation automation).
- Releases no longer package `.DS_Store` files.

## 0.5.0 — 2026-07-16
### Changed
- **Now requires sr2e 0.38.0.** Bone Lacing carries `unarmedPowerBonus` and
  Enhanced Articulation carries `activeSkillDice` — fields the system only added
  in 0.38.0, which automate the two rules those items had been describing in their
  notes without anything implementing them. On 0.37.0 the items would install and
  the automation would silently not exist.

## 0.4.1 — 2026-07-16
### Fixed
- **All 16 cyberware icons were broken.** They pointed at `icons/svg/chip.svg`,
  which isn't a Foundry core icon — it doesn't exist, so every entry in the
  Shadowtech Cyberware compendium rendered as a broken image. Now
  `icons/svg/upgrade.svg`, the same icon the system's own cyberware pack uses.
  Fixed in the generator. (Bioware and gear were unaffected — `biohazard.svg` and
  `item-bag.svg` are real.)

## 0.4.0 — 2026-07-16
### Changed
- **Now requires sr2e 0.37.0.** The Tactical Computer carries the system's new
  `isTacticalComputer` flag, which automates its Initiative bonus (rating added to
  Initiative, capped at the natural Reaction maximum — Shadowtech p.53). On 0.36.0
  the item would install and silently do nothing, so the minimum is raised rather
  than shipping a dead flag.

## 0.3.0 — 2026-07-15
### Added
- **Shadowtech Cyberware** compendium — 15 items from the Cybertechnology chapter
  (p.42–63): Bone Lacing (plastic/aluminum/titanium, with +Body and subdermal
  armor), Hydraulic Jack, Skillwire Plus, Softlink, improved Datajack, the three
  SPUs (Data Management / Input-Output / Math), Tactical Computer, and Senseware
  (Chemical Analyzer, Gas Spectrometer, Olfactory Booster, Orientation System) —
  correct essence/cost rating tables, effects, and page cites. (Only items not in
  the core sr2e cyberware pack.)
- **Shadowtech Gene-Tech & Chemistry** compendium — 14 gear items (p.74–89): Gene
  Therapy, Immunization, Leonization, the microbiologicals (Antibac, Binder,
  Zeta-Interferon), designer pathogens (Doom, Gamma-Anthrax), Myco-Protein, and the
  chemistry compounds (Carcerands, Dikote, DMSO, Oxygenated Flourocarbons, Ruthenium
  Polymers), each with description, table stats, Street Index, and page number.
- Requires **sr2e ≥ 0.36.0** (bioware type, Body Index, and cyber-implant armor).

## 0.2.0 — 2026-07-15
### Changed
- **Bioware now carries its full mechanical effect**, transcribed from the p.14–35
  descriptions: correct per-Level `attributeMods` (Suprathyroid +1 Body/Qui/Str/Rea,
  Cerebral Booster +Int, Tailored Pheromones +Cha, Muscle Augmentation +Str/+Qui,
  Synaptic Accelerator +Init dice, Enhanced Articulation +Reaction), **triggered**
  flags for the Adrenal Pump and Pain Editor (activate via the ⚡ on the sheet), and
  **Orthoskin subdermal armor** (per-rating Ballistic/Impact). Every item has flavor
  text and a page citation. Requires sr2e ≥ 0.36.0 (per-level scaling, triggers, armor).

## 0.1.0 — 2026-07-15
### Added
- **Shadowtech Bioware** compendium — 22 bioware implants (Shadowtech FASA7110
  p.14–35; stats from the table on p.118) as `bioware` items for the sr2e system:
  Platelet Factory, Symbiotes, Synthacardium, Orthoskin, Tailored Pheromones,
  Adrenal Pump, Suprathyroid Gland, Toxin Extractor, Pathogenic Defense, Nephritic
  Screen, Cerebral Booster, Damage Compensator, Mnemonic Enhancer, Pain Editor,
  Reflex Recorder, Synaptic Accelerator, Trauma Damper, Extended Volume, Toxin
  Exhaler, Tracheal Filter, Enhanced Articulation, Muscle Augmentation.
- Requires sr2e ≥ 0.36.0 (the bioware item type / Body Index mechanic).
- `validate` guards against derived fields (`actualBodyCost`) in source JSON and
  enforces sorted, unique bioware `ratingStats`.

### In progress
- `st-cyberware` (expanded cyberware) and `st-gear` (gene-tech, microbiologicals,
  industrial chemistry) packs are scaffolded but not yet populated.
