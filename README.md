# CSM - Medical

A medical system expansion for **Arma Reforger**, built on top of **ACE Medical Dev** (the ACE Anvil Dev Workshop builds). It adds a medic-only portable patient monitor, a hands-on injury sweep, wound reopening, realistic IV lines, drug overdose rules and a set of quality-of-life changes for medics.

> **Status: testing build.** Expect bugs, and please report anything odd. Several features are written but still being tested in game.

## Features

### Portable Patient Monitor
A live vitals monitor for medics. There's no item to place: carry a medical kit, look at a casualty and press **H**.

- Attach to a casualty within 3 m, switch to another casualty, or monitor yourself when nobody is in view
- A short **INITIALISING SENSORS** sequence (ECG leads, NIBP cuff, SpO2 probe, temp probe, signal check) before vitals appear
- Updates once per second, colour-coded green / amber / red using ACE Circulation's vital ranges
- Disconnects beyond 25 m, if the medic goes down or respawns, or if the medic drops their medical kit; shows **NO SIGNAL** if updates stop
- Rebindable under **Settings → Keybinds → CSM → Medical**; ignored while opening ACE's Ctrl+H medical menu

What it shows:

| Group | Values |
|---|---|
| Status | Vital state (stable → cardiac arrest), consciousness, CPR in progress |
| Circulation | Heart rate, NIBP systolic/diastolic, MAP, cardiac output, core temperature |
| Respiration | SpO2, respiratory rate, airway status, pneumothorax / tension pneumothorax |
| Blood | Blood volume, hemorrhage class, bleed rate |
| Neuro | Pain, brain damage, resilience |
| Treatment | Tourniquets per limb, IV lines per arm (running / paused / pulled out, ml left), active medications and dose count |

### Blood Sweep
A hold action on a casualty who is lying down (unconscious, dead or prone). When it finishes, you get a list of every injury found by body region, worst first:

- Bleeding by severity (Minor / Moderate / Severe, matching ACE and Check injuries, plus an **ARTERIAL** tier)
- Missing tourniquets on severe limb bleeds, and tourniquets in place
- Bandages, and wounds bleeding **through** a bandage
- IV lines that are blocked by a tourniquet or have been pulled out
- Possible fractures, and splints (when SplintACE is loaded)
- Airway problems and suspected pneumothorax
- Damage that isn't bleeding, and blood loss with no visible source

Anyone can sweep; medics with a medical kit sweep twice as fast. Only the sweeper sees the result, in a panel on the left of the screen. The result is a snapshot, so sweep again to catch new wounds.

### Wound reopening
Bandages don't always hold. A bandaged wound can start bleeding again a few minutes later, until it has healed. Bandages applied by a medic carrying a medical kit always hold. Minor wounds never reopen, and each wound can only reopen a limited number of times. Modelled on ACE3's wound reopening, adapted to how Reforger stores wounds.

### IV lines (saline)
Saline drips behave like real IV lines:

- **Moving the casualty stops the flow** (dragging, carrying, walking) until they're still. Riding in a vehicle doesn't count, so the drip keeps running during casevac. Paused time is added back, so the whole bag still goes in
- **Moving can pull the line out.** The rest of the bag is lost and the medic has to put up a new one
- **Pull-out warnings:** the casualty sees blood at the edges of the screen and gets a hint; the medic who put the bag up and whoever is carrying the casualty get a hint too
- **A tourniquet on the same arm stops the drip,** and you can't start a bag on an arm below a tourniquet

### Medication
- **Epinephrine overdose:** too much epinephrine in the blood risks an arrhythmia that puts the casualty into ACE's cardiac arrest (CPR revives as usual). One or two shots are safe; three or more close together carry a growing risk. Metoprolol lowers the risk by at most half, never to zero. Epinephrine given during CPR is safe until the revive. Arrhythmias are written to the casualty's ACE medication log
- **Medic-only metoprolol and naloxone:** only players carrying a medical kit can inject them. AI medics are never blocked

### Patient supplies
Medics use the casualty's own medical items first:

- Treat with your own item, and a matching item from the casualty's inventory replaces it in your medical kit
- Run out, and you can still treat with whatever the casualty carries
- Saline bags only match the same size, and drugs only match the same drug
- Works without NIRE - Medical Interface (RAMI)

### Faster medics
Anyone carrying a medical kit treats twice as fast, on others and on themselves, with every ACE Medical treatment (including RAMI and SplintACE treatments). Replaces the *Faster Medics* mod, without its XP award.

### 1500 ml saline bag
A 1.5 L saline bag for US and USSR, in the faction arsenals next to the stock 750 ml bag. It restores twice the blood and takes twice as long to run in.

### Field Manual
In-game Field Manual pages under **CSM → Patient Monitor** explaining how to use the monitor and read each group of vitals.

## Who counts as a medic

Anyone carrying a **medical kit** (medic bag) anywhere in their inventory. Pick up a downed medic's bag and you're a medic; drop it and you're not. Every faction's medical kit works, as does any modded kit built on the base game's medical kit. Server admins can also let characters spawned from a medic prefab count as medics without a bag.

The same rule decides who can use the monitor, who treats faster, who sweeps faster, whose bandages always hold, who uses casualties' supplies first, and who can inject metoprolol and naloxone.

## Requirements

| Mod | Workshop ID |
|---|---|
| ACE Core Dev | `65AD7D0D9941A380` |
| ACE Medical Core Dev | `6586079789278413` |
| ACE Medical Circulation Dev | `65AD7D4F994EA327` |
| ACE Medical Breathing Dev | `671F73D99978B4F2` |

Use the **Dev** builds; the regular ACE modules have different IDs and won't satisfy the dependencies.

## Compatibility

| Mod | Notes |
|---|---|
| **Faster Medics** | **Don't run both.** CSM - Medical replaces it, and Faster Medics overrides the game's healing code with outdated copies that break IV lines and drugs |
| NIRE - Medical Interface (RAMI) | Compatible; RAMI treatments get the same treatment speed, wound reopening and patient supplies behaviour |
| SplintACE | Optional; Blood Sweep shows "Splinted" when it's loaded |

## Server settings

Everything is configured in **`$profile:CSMY/CSMY_Medical.json`** on the server. The file is created with defaults on first start, and any missing sections or settings are added automatically on later starts without touching your existing values. Clients receive the server's values, so only the server's file matters. Restart the server or scenario after changing it.

| Section | What it controls |
|---|---|
| `PatientMonitor` | Attach and signal range, update rate, self-monitoring, medic prefabs, sensor setup time |
| `TreatmentSpeed` | Treatment time for medics and non-medics, on others and on themselves; AI |
| `BloodSweep` | Sweep times, distance, result display time, bleed thresholds, what gets reported |
| `WoundReopening` | Reopen chance, delays, minor-wound and healed thresholds, max reopens |
| `PatientSupplies` | Refill from casualty, use casualty's items when the medic has none, medic-only, AI |
| `IVLine` | Pausing when moved, movement speed, pull-out chance, vehicles, tourniquets, warnings |
| `Medication` | Overdose threshold and rate, metoprolol protection, medication log, medic-only drugs |

Most sections have a `DebugLog` option that writes details to the server log for testing. Turn these off on live servers.

## Multiplayer

Built for dedicated servers. Vitals, medic checks, wound reopening, IV lines and overdoses all run on the server; each player only receives what's meant for them (the monitor's medic, the sweeper, the players warned about a pulled-out line).

## Planned

- Scrolling ECG trace and vitals trend graphs
- Alarm tones on critical vitals and when an IV line comes out
- A physical monitor item
- Stitching wounds closed so they can't reopen
