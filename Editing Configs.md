# Editing Configs

This page teaches you **everything you need before touching a single setting** — even if you have never edited a config file in your life. Read it once, then use the per-file pages ([[Config Reference]] lists them all) to change specific settings.

DME-WAR stores almost all of its settings in **JSON files** on the server. Changing a number in one of these files changes how the mod behaves — no coding required.

---

## 1. What is a JSON file?

A `.json` file is just a **text file** with a strict format for storing settings. You open it with any text editor (Notepad works, but a better one is recommended — see below). It looks like this:

```json
{
    "Boss_Time_Between": 2700,
    "Bosses_Max_Concurrent": 1,
    "DEBUG": 0
}
```

Every setting is a **`"Name": value`** pair. That's it. You find the setting you want, change its value, save the file.

### The value types you'll see

| Type | Looks like | Meaning |
|------|-----------|---------|
| **Number** | `2700`, `0.5`, `-10` | A plain number. Decimals use a **dot** (`0.5`), never a comma. |
| **Text (string)** | `"Tagilla"` | Always wrapped in **double quotes** `" "`. |
| **True/false (boolean)** | `true` or `false` | Yes/no switches. **In DME-WAR most switches are numbers `1` (on) / `0` (off)** instead — the file will show you which. |
| **List (array)** | `[ "AK74", "M4A1" ]` | Several values in square brackets `[ ]`, separated by commas. |
| **Group (object)** | `{ "Count": 1 }` | A block in curly braces `{ }` that holds more settings. |

---

## 2. The 5 golden rules of JSON (break one and the file won't load)

JSON is picky. If you make one of these mistakes, the server ignores the file (or regenerates it, wiping your changes). Check every edit against this list:

1. **Text needs double quotes.** `"EAST"` is correct. `EAST` or `'EAST'` is broken.
2. **Separate items with a comma — but NOT after the last one.**
   ```json
   {
       "A": 1,
       "B": 2      ← no comma after the LAST item
   }
   ```
   A comma after the last item (a "trailing comma") is the **#1 most common mistake**.
3. **Every `{` needs a matching `}`, every `[` needs a matching `]`.** Don't delete a bracket by accident.
4. **Decimals use a dot.** `0.5` ✅ — `0,5` ❌ (a comma turns it into two broken values).
5. **Don't rename the settings.** Only change the **value** (the part after the `:`). If you change `"Boss_Time_Between"` to `"boss time"`, the game no longer recognizes it.

> **Comments are NOT allowed in real JSON.** The example blocks in this wiki sometimes add `← notes` for teaching — do **not** type those into the actual file.

---

## 3. Where the files live

Almost all DME-WAR configs are under your server's **profile folder**, in a fixed sub-path. In file locations you'll see this written as `$profile:DeadmansEcho/War/...`. On a real server that `$profile:` is your server's profile directory, for example:

```
...\ServerProfile\DeadmansEcho\War\POIs.json
...\ServerProfile\DeadmansEcho\War\Boss\boss_config.json
```

Each config page in this wiki tells you the exact path at the top. Sub-mods (Secure Container, Startscreen, Virtual Storage) use their own folders — see [[Config Sub-Mods]].

> **The files don't exist until the server has started once.** DME-WAR **auto-creates** every config with sensible defaults on first boot. So: start the server once, stop it, *then* edit the files.

---

## 4. How to edit safely — the routine

Follow this every single time. It takes 30 seconds and saves you hours:

1. **Stop the server** (or at least know that live edits won't apply until restart — see step 6).
2. **Make a backup copy** of the file first. Right-click → Copy → Paste, so you have `boss_config.json` **and** `boss_config - Copy.json`. If your edit breaks something, you rename the copy back.
3. **Open the file in a proper editor.** Notepad works, but **Notepad++**, **VS Code**, or **Visual Studio Code** highlight errors and make brackets/quotes visible. Strongly recommended for beginners.
4. **Change only the value you want.** Leave everything else alone.
5. **Save the file** (keep the `.json` extension — don't let it become `boss_config.json.txt`).
6. **Restart the server** so the change loads. *(A few configs support live hot-reload via the admin tool — the relevant page says so. When in doubt: restart.)*
7. **Check the server log** on the next start. If DME-WAR couldn't read your file, it prints a warning (and may fall back to defaults). If your change didn't take effect, the log usually tells you why.

---

## 5. Validate before you start the server

Before restarting, paste your whole file into a **free online JSON validator** (search "JSON validator" — e.g. jsonlint.com). It instantly tells you *which line* has a missing comma or quote. This catches 99% of mistakes before they reach the server.

A good editor like VS Code also underlines JSON errors in **red** as you type — if you see red squiggles, fix them before saving.

---

## 6. Applying changes & what "defaults" mean

- **When does a change take effect?** After the next **server restart**, unless a page explicitly says the file hot-reloads.
- **"Default" in the tables** is the value the file ships with (what you get on first boot). If you delete a setting, DME-WAR fills it back in with this default on the next load — so you can't permanently break the file by removing a line, but you also can't rely on a missing line meaning "off". Set it explicitly.
- **Schema version:** some files have a `"Version"` number at the top. **Don't change it by hand.** DME-WAR uses it to auto-upgrade old files; lowering it can wipe data.

---

## 7. If something goes wrong

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| Your changes vanished after restart | The file had a JSON error, so the server rejected it and rewrote defaults | Restore your backup, run it through a validator, fix the flagged line |
| Server log warns "failed to load / parse `<file>`" | Trailing comma, missing quote, or unmatched bracket | Validate the file, fix the exact line |
| A number does nothing | You edited the wrong file, or the change needs a restart | Confirm the path on the config page; restart |
| File keeps resetting | You're editing while the server is running and it overwrites on save | Stop the server, then edit |

See also [[Troubleshooting]] for mod-specific issues.

---

## 8. Do-not-edit files

Some JSON files are **runtime state**, not settings — the server writes them constantly (zone ownership, faction points, cooldowns). Editing those by hand while the server runs will be overwritten or cause corruption. They are listed on [[Config State Files]] with what each one holds and how to safely reset it (delete-to-reset while the server is **off**).

---

**Related:** [[Config Reference]], [[Server Setup]], [[Troubleshooting]]
