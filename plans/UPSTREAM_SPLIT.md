# Fork → upstream split plan

Base: `exult/exult` master @ `2d5a9a2` (2026-12-14). The fork's old base was `36996c6` (2026-07-04); upstream had moved 289 commits since.

Branch `claude/project-thread-tn0nh3` holds the fork's 18 commits replayed as 14 concept commits on top of upstream master. Each of the first 12 cherry-picks onto upstream master **on its own**, so each one can become its own PR.

Checked on Linux (gcc 13, SDL 3.2): the engine, tools and `ucc` build with no errors; the Keyring usecode compiles; `git clang-format` (v18; upstream CI uses v19) and `tools/format_usecode.py --check` are clean. **Not checked:** the MSVC build, Exult Studio (GTK isn't installed here), and any in-game behaviour.

## Tier 1 — bug fixes, send upstream first

Upstream's CONTRIBUTING asks for small, focused PRs, a note on how AI was used, and how each fix was tested. Danathar has been landing similar hardening work (e616137, b4ccb11, 68dd3c6), so check open PRs before sending these.

| Commit | What | Notes |
|---|---|---|
| Bound engine reads and writes… | 15 small OOB/overflow fixes (Gump, shapeid, jawbone, conversation, gamedat, usecode push, XMidi, VOC, FLI, 2xSaI, readnpcs, txtscroll, Newfile, DropDown, Stats, party clamp) | Could split further by subsystem (audio / video / usecode / gumps) if a reviewer asks |
| Bounds-check Serial_in/Serial_out | Studio↔engine protocol buffer bounds | Touches the Studio files too |
| Fix assorted logic errors | Sew schedule null derefs, playscene stoi, AudioChannel byte, U7file `<PATCH>` offset, ConfigSetting default, UTF-8 check, spellbook swap | Each is 1–5 lines |
| Exult Studio: delete[] / short filename | chunklst, studio.cc | Studio build not verified |
| Tools: overflows and null derefs | wuc, shp2pcx, exult_shp, ucxt, splitshp | |

## Tier 2 — behaviour changes, open a Discussion first

| Commit | Why it needs discussion |
|---|---|
| Gump_widget::get_rect anchor | Small, but it changes layout behaviour for widgets with a missing shape |
| Exult menu centering | Upstream switched the menu to a fixed 360×225 frame (97ab164, 76f3081). Replayed cleanly, but it **needs a visual check** |
| Unlimited Ammo cheat | New cheat option. Probably welcome, but it's a feature |
| Party limit 11 | Changes the `usecode.dat` save format (0xffff marker plus slot count). Old saves still load, but new saves won't load in an older Exult. Upstream will want to weigh in |
| Keyring: Enchant armour / Trinsic guards / Alagner key | Gameplay changes to the Keyring mod, which upstream ships. Ask the Keyring maintainers |

## Fork-only (keep at the tip of the fork)

- `[fork-only] VS toolset v145` and `.gitignore` entries (`blackgate/`, `graphify-out`, the generated Studio glade copy)
- `[fork-only] Claude/graphify notes and plans` (CLAUDE.md, .claude/settings.json, plans/)

## Dropped during the replay

- **Conversation text alignment (a525e60).** Upstream moved conversation faces and text onto their own 320×200 UI layer, with `config/video/ui` size and fill_mode options (1bb40d0 and later). The old `get_conv_rect` toggle no longer applies. If you still want left/top alignment, it should be rebuilt as a fill-mode option on the new layer.
- **useval.cc/h shared_ptr ClassRef.** Upstream fixed the same leak and undefined behaviour its own way (8cb6ff3).
- **Intrinsic table `<=` and "operands outside code segment" abort.** Both are already in upstream.
- **snapshots-android.yml signing check.** Upstream fixed it in b854173.
- **ci-android.yml and plans/*.md CRLF churn (282076a).** These were line-ending changes only.
- **Committed build outputs:** `data/shortcutbar.vga`, `data/shortcutbar_vga.h`, `msvcstuff/data/exult_studio.glade` (32k lines). Upstream already ignores the first two.

## Known follow-ups

- Party preview: `read_saveinfo` reads at most `EXULT_PARTY_MAX + 1` members, but `Newfile_gump` paints up to `party_size` from the file. Members past the read cap stay default-initialised. This is harmless, but worth tightening before the party-limit PR.
- The commit titles said "13", but the code sets `EXULT_PARTY_MAX` to 11.
