# DSGN 107 — Digital Illustration

The student site. **Nothing in `docs/` is edited by hand.**

The source of truth is the course design folder:

```
_0 2026/DSGN Program/program-graphic-design/03_courses/DSGN-107/
  01_design/   glossary · rubrics · assessments · readings-and-viewings
  02_source/   week-01 … week-07 · assets
```

Change the markdown, then:

```bash
python3 build.py
```

`docs/` is regenerated and GitHub Pages serves it. Point it at another folder with `DSGN107_COURSE=/path/to/course`.

---

## What is published, and what is not

**Published** — `01-lesson` · `04-lab` · `05-assignment` · `student-files/*` · the ON SCREEN layer of `02-slides` · glossary · competency rubric · project brief · both project rubrics · the review list.

**Withheld** — `00-week-outline` · `03-demo` · `06-instructor-guide` · the SAY, INTERACTION and WATCH FOR layers of every slide · course specification · course outline · assessment evidence · module plans · time on task · the instructor guide for the project · the *Selecting the material* briefs in readings and viewings.

**Every link is resolved against the published set.** A link to a withheld file is unwrapped to plain text rather than left dangling, and tracking links are dropped — so nothing in `docs/` points at material students should not have.

---

## Two things that bite

**`assets/` holds instructor sheets as well as images.** Answer keys, the walkthrough schedule, the fallback contact list. **Only image files are copied into `docs/`.** Everything students receive goes through `collect()`, where publishing is an explicit decision — never by being in a folder that gets copied.

*This was a real leak on the first build: the sorting-set answer key and the walkthrough schedule's "earlier state you will ask for" column both reached `docs/`. The second one would have destroyed week 7's assessment, which depends entirely on students not knowing which state gets asked for.*

**Screen copy is a blockquote. Unquoted text in an ON SCREEN block is a stage direction** and is dropped. Writing `> Blank.` publishes the word "Blank." to students; writing `Blank.` does not.

---

## Assets

Specified in `02_source/course-assets.md`, 28 of them. A slide names its file in the `Selected` field:

```
| **Selected** | `assets/04-2-reduction-failure-set.svg` |
```

An asset that does not exist yet resolves to a **"Shown in class."** placeholder rather than a broken image — so the deck names what is missing instead of faking it. **5 render; 14 are placeholders.**
