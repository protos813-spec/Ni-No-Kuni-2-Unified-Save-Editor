# Ni-No-Kuni-2-Unified-Save-Editor
An all in one editor for Ni No Kuni 2 on Nintendo Switch.
# NNK2 Unified Save Editor v1

A reverse-engineered save editor for Ni no Kuni II: Revenant Kingdom.

This tool combines multiple working save-editing systems into one GUI application.
This tool is still pretty much in a testing phase whilst I get certain items added/fixed. This will currently not allow editing and may not allow Nazcaan Weapons/Equipment.
All functions work as intended. 
---

# Features

## 1. Save / Currency Editor

- Detects valid currency structures automatically
- Edit:
  - Guilders
  - King's Guilders
  - Tokens of Gratitude
- Includes max currency presets
- Uses validated packed 0x0C currency records

---

## 2. Stackables Editor

Supports:
- Consumables
- Food
- Materials
- Ingredients
- Status items
- New materials

Functions:
- Edit quantities
- Inject missing stackables
- Set all owned quantities
- Export stackables to TSV
- Extended stackable range support:
  - `0x3497 - 0xA000`

---

## 3. Stackable Repair

Repair tools for stale or broken inventory entries.

Functions:
- Purge item ID
- Purge + reinject item ID
- Slot diagnostics
- Marker validation

Useful when:
- an item exists in the save but not in-game
- duplicate records exist
- inventory corruption occurs

---

## 4. Equipment Mutator

Experimental equipment replacement system.

Functions:
- Mutate owned equipment into other equipment
- Same-category mutation support
- Paired equipment ID replacement

Works best when:
- replacing weapons with weapons
- replacing armor with armor
- replacing accessories with accessories

### WARNING

This is NOT true equipment injection.

Some mutations may corrupt saves.

---

## 5. Block Transplant

Copies known inventory/equipment regions from donor saves. Donor save not included at this time, I may do so at a later point.

Supported regions:
- Stackable block:
  - `0x3400 - 0x5700`
- Equipment block:
  - `0xA000 - 0x1B000`

Useful for:
- transferring inventories
- recovering damaged saves
- restoring equipment structures

---

## 6. Key Items / Outfits Inspector

Inspector/export system for:
- key items
- outfits
- special ownership flags

Current status:
- inspection/export only
- safe transfer not fully solved yet

---

# Requirements

- Python 3.10+

---

# Included Files

## Main Tool

```text
nnk2_unified_save_editor_v1.py
```

## Item Database

```text
item_ids_master.txt
```

## Equipment Database

```text
weapon_ids_master_clean_v3_confirmed_heuristic_experimental.txt
```

---

# Running the Tool

```bash
python nnk2_unified_save_editor_v1.py
```

---

# Recommended Workflow

1. BACK UP YOUR SAVE
2. Open your target save (`data.bin`)
3. Load:
   - `item_ids_master_deduped.txt`
   - `weapon_ids_master_clean_v3_confirmed_heuristic_experimental.txt`
4. Edit inventory/currency/equipment
5. Save As
6. Rename output to:

```text
data.bin
```

7. Test in-game

---

# Save Safety

## Safer Features

Generally stable:
- Currency editing
- Stackable quantity editing
- Stackable injection
- Purge/reinject
- TSV export

## Experimental Features

Higher corruption risk:
- Equipment mutation
- Cross-category mutation
- Donor block transplants
- Key item research

---

# Reverse Engineering Notes

Current known systems include:
- Packed currency records
- Stackable slot structures
- Marker validation
- Equipment pair structures
- Inventory block regions
- Donor transplant regions

Still unresolved:
- true equipment injection
- full key-item ownership structures
- outfit ownership reconstruction

---

# Disclaimer

This project edits binary save data directly.

You are responsible for:
- backing up saves
- testing changes
- avoiding corruption

Use at your own risk.

---

# Credits

Reverse engineering, tooling, database cleanup, and structure discovery by the project author and contributors from the NNK2 modding/research community.
