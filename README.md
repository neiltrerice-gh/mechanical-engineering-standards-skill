# Mechanical Engineering Standards Skill

Version control for the `engineering-standards` Claude skill and the standards PDFs it was built from.

## Contents

| Path | What it is |
| --- | --- |
| `skill/SKILL.md` | The skill itself, as saved to claude.ai. Holds the compact indexes and the rules for answering. |
| `skill/references/<standard>/index.md` | Detailed clause and page index for each standard. |
| `skill/references/_template/index.md` | Template for indexing a new standard. |
| `standards/` | Current source PDFs: MIL-STD-810H Change 1, 461H, 1472H, 1474E (+ Notice 2), 889D (+ Notice 1), NATO AECTP-100/230/240/300/400/600 and STANAG 4370/4866/4867 covers. |
| `standards/superseded/` | Earlier editions kept for reference (MIL-STD-810H base, 2019). Not used by the skill. |

The PDFs are committed as ordinary git files (largest is about 35 MB, under GitHub's 100 MB limit). Every new revision of a PDF adds its full size to the repo history, so replace PDFs only when the standard actually changes.

## Updating the skill

1. Edit `skill/SKILL.md` and/or the relevant `skill/references/<standard>/index.md`.
2. Commit with a message that says what changed (for example `810H: re-index Method 514.8 page offsets`).
3. To load the change into Claude, either paste the new `SKILL.md` into the skill on claude.ai, or build the zip bundle and upload it:

   ```sh
   rm -rf build && mkdir -p build/engineering-standards
   cp -r skill/. build/engineering-standards/
   (cd build && zip -r ../engineering-standards.zip engineering-standards)
   ```

## Updating a standard

1. **New revision or change notice:** move the old PDF into `standards/superseded/` with `git mv` (rename it so the edition is clear, e.g. `MIL-STD-810H_base_2019.pdf`), then add the new PDF to `standards/`.
2. Re-check the page offsets and clause numbers in the matching `skill/references/<standard>/index.md` and in `SKILL.md`.
3. Commit the PDF change and the skill change together, so one commit shows which edition the skill was indexed against.

## Adding a new standard

1. Add the PDF to `standards/`. Check the cover's distribution statement first.
2. Copy `skill/references/_template/` to `skill/references/<new-standard>/` and fill in `index.md`.
3. Add the standard to the registry in `SKILL.md`.
4. Commit everything together.
