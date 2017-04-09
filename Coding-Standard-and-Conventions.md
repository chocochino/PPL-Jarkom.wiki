# Coding standard and convention

## Changelog
Date | Version | Description | Author
--- | --- | --- | ---
April 9th 2017 | 1.0 | Initial CSC | Steven Albert
April 9th 2017 | 1.1 | Simplification | Livia Lohanda

## Archiving
- All source code are stored in `src` folder.
- All documentation are stored in GitHub repo's wiki.
- Backup for documentation are stored in `documentation` folder, and not to be used unless docs in wiki are out-to-date or cannot be accessed.

## Source codes
- Source codes are all written in Java 8.
- Default IDE is Eclipse (min. Mars).
- Naming standard and spacing follows [Java's coding convention](http://www.oracle.com/technetwork/java/codeconvtoc-136057.html).
- Write Javadoc as needed.
- Importing should not use `*` signs, instead declare the specific class being imported.
- GUI are using Swing library.
- Client-server communication use `java.net` package.
- GUI implementation is written in different classes than module classes.

## Documentations
- Documentation are written in [GitHub-flavored Markdown (GFM)](https://guides.github.com/features/mastering-markdown/).
- Bullet points are written in `-` dash symbol.
- Italics are written with `_` underscore symbol.
- Bold are written with `*` asterisk symbol
- Insert space between `#` symbol and heading title
- Use ticks to emphasis words and one-line code attributes
- Use triple ticks to write any source code excerpts and sample formatting.

## Git commits
- Commit message should at least contain one line.
- If commit message needs more explanation, use this format  
  ```
  Commit summary
  <blank line>
  - Explanation one
  - Explanation two
  [x] Finished task
  [ ] Unfinished task
  ```
- Commit message are all written in **clear and brief** English.
- Multiple commits containing small, insignificant updates on its own, should be squashed into one significant commit.