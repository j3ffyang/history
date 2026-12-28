# AGENTS.md

## Project

Write articles in Chinese. Topics include the Five Dynasties and Ten Kingdoms, silk, *Dream of the Red Chamber*, and Chinese classical literature.

## Working rules

Follow the global working rules, including approval before changes and explicit authorization for commits and pushes. This file adds repository-specific rules.

- **Verify facts before publishing.** For contested claims, interpretations, or attributions, use at least two independent, reliable sources. For other historical or literary facts, use at least one independent, reliable source. One verified primary text suffices for an established fact about its contents.
- **Sources.** Examples include primary-text archives (Wikisource), academic institutions (kaogu.cn, cssn.cn), academic presses (Zhonghua Book Company), and referenced Wikipedia entries. Exclude Weibo, WeChat, Toutiao, Douyin/TikTok, and personal blogs as evidence.
- **Unresolved claims.** Omit unverifiable or contradictory claims from the article. Record them under "待核实" in `docs/YYMMDD-corrections-by-citation.md`. Create this file only when needed. See `docs/260808-corrections-by-citation.md`.
- **Verbatim-quote fidelity.** When the original supports a claim, quote it with its chapter or source and edition. Preserve the cited text's pronouns, historical usage, variant characters, and punctuation, including `他` and `馀`. Apply the article's quotation-mark convention only to quotation delimiters. If editions differ, identify the variant.
- **Chapter references.** For 章回体 novels, put the full 回目 after each chapter number in the bibliography. Use the cited edition's heading. Include both parts in the link text: `[第五十二回　俏平儿情掩虾须镯　勇晴雯病补雀金裘](URL)`. If that edition lacks a title, cite the number and state the omission. Never borrow a title from another edition. In the body, the number alone suffices.
- **Separate interpretation from fact.** Label allegorical, 索隐 (hidden-meaning), autobiographical, or family↔state readings as the *reader's interpretation*. Attribute each reading to a named school or scholar (e.g. 蔡元培's 索隐 school, 胡适's 考证/自传 school). Never state such a reading as the text's or author's explicit meaning. Where useful, cite the work's own boundary statements (e.g. 《红楼梦》第一回 "无朝代年纪可考" / "将真事隐去") as the limit. Verifiable textual facts (chapter numbers, quotations, dates) are still asserted as facts, with evidence.

## Filename conventions

Use `YYMMDD-slug` for all filenames in `docs/` and `imgs/`. Use a six-digit date, a hyphen, and a lowercase slug. Omit spaces and times from the date.

- **Articles** — `docs/<YYMMDD>-<slug>.md`, e.g. `260604-five-dynasties-ten-kingdoms-article-zh-hans.md`.
- **Images** — `imgs/<YYMMDD>-<slug>.<ext>`. Use the article's `YYMMDD` prefix for its images.
- **Screenshots / captures with no meaningful name** — keep the capture time as the slug, e.g. `260604-074056.png`.
- **Renaming** — after renaming a file, update all image and document links to it.

## Repository layout

- `docs/` — keep articles and corrections here. Use the final filename for drafts without a `-draft` suffix. Keep drafts, outlines, and skeletons untracked unless the user explicitly names them for a commit. Keep scratch files and backups outside `docs/`.
- `imgs/` — article images (see "Filename conventions").
- `README.md` — maintain the index by hand. Update it when adding, moving, or removing articles. Only index articles already in Git or included in the same commit. Omit untracked drafts.

## Chinese article pairs

- For paired editions, use `docs/<YYMMDD-slug>-zh-hans.md` as the source. Generate `docs/<YYMMDD-slug>-zh-hant.md` from it.
- Link each edition to the other directly below the title. By default, share the Simplified infographic. Index only the Simplified edition.
- Before committing changes to either edition, verify the pair with the `simplified-to-traditional` skill. Resolve any drift before committing the pair.

## Conventions

- Keep `docs/` and `imgs/` as sibling directories. Reference images as `../imgs/<file>`.
- **Author's prose.** Use modern Simplified Chinese for new originals. Preserve the script of existing originals. In Simplified prose, correct unintended variants such as 嬤/嬷, 與/与, and 歸/归. Exclude inline quotations, block quotations, and source titles from this conversion.
- **Prose wrapping.** Write each paragraph on one line. Never split a CJK word across lines. Preserve the structure of lists, code spans, and headings.
- **Quotation marks.** Use straight ASCII double quotes (`"`) for article quotations. Reserve corner brackets (「 」) for corrections/校勘 documents.
- **Bold + quoted terms.** Keep quotation marks, `《》`, and brackets outside `**`. Use `"**term**"` to prevent literal asterisks in CommonMark.
- This directory is a separate git repository with two remotes on `main`: `j3ffyang` and `negtivspace` — push to both. It is a standalone repo at `~/pool/git/history/`: it is not a submodule, and no parent repo pins it.
