# Contribution guide

[简体中文](CONTRIBUTING.md) · [Back to home](README.md#english)

## Placement and naming

- Place an entry where a reader would look for it. Put language usage and language-specific coding rules in `languages/`. Put cross-language review, testing, and collaboration practices in `engineering/`. Use relative links for related entries in other sections.
- Place engine-specific guidance alongside general languages under `languages/`. Name those directories after the language and engine, for example `cpp-unreal/` and `csharp-unity/`.
- Use one `README.md` per directory, with Simplified Chinese and English sections in the same file. Describe each entry and subdirectory in both sections. English navigation can link directly to `README.md#english`. Update both sections of the parent README when adding, moving, or renaming content.
- Use lowercase, hyphenated entry names. Use `<name>.zh-CN.md` for Chinese and `<name>.en.md` for English. Link the counterparts and keep their examples and rules in sync. Both translations can link to the same standalone example source file.

## Minimum entry structure

- Add a Markdown comment after the title with matching `id` and `tags` in both versions, such as `<!-- id: cpp-pointer-null-checks | tags: cpp, null-safety -->`. Choose a repository-wide unique ID and keep it when translating or moving the entry.
- Describe when the entry applies, explain the main idea, and include at least one example or decision criterion. For a coding guideline, name what triggers it, what action is required, and how to handle failure.
- State relevant language, engine, runtime, or tool versions. Record how examples were verified, such as a documentation review, compilation, or execution. Link original third-party sources and check their licenses before reproducing content.

## Counting entries

Count one entry per ID and track bilingual coverage separately. README files, the contribution guide, and example source files are excluded from entry counts. The language index reports feature and coding guideline counts separately for each standard language and engine environment. Update both tables in the language README when adding or moving entries. The design structures index tracks entry counts and bilingual coverage by category. Keep both tables in the design structures README in sync when entries change.
