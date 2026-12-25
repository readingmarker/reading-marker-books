# Reading Marker Book Guides: Open Metadata

An open table of the books that have a full guide on [Reading Marker](https://readingmarker.com), with basic bibliographic facts and Reading Marker's own editorial fields: Editor's rating, age guidance, reading-list membership, series position and the length of each guide.

**Source:** Reading Marker, <https://readingmarker.com>  
**License:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

- Rows: 917 books (every `/books/<slug>` page in the site's sitemap on 2026-12-22)
- Updated 2026-12-24: publication years, title spellings, author names and age guidance corrected in 85 places (metadata only; same rows and columns)
- Books with a public Editor's rating: 227
- Books on at least one reading list: 73 (fantasy 17, romance 21, young adult 20, business & self-help 23)
- Files: `reading_marker_books.csv` (UTF-8, comma-separated, header row) and `reading_marker_books.json` (same rows under `books`, plus source, license, generated date and count)

## What is and is not included

Included: facts (title, author, first-publication year, Open Library work ID) and fields that Reading Marker itself creates and publishes on each page (Editor's rating, rubric, age guidance, reading lists, series fields, guide word count, page URL).

Not included: book covers, publisher descriptions, summaries, review text or any other copyrighted text. Covers shown on the site come from Open Library and are not part of this dataset.

## Columns

| Column | Type | Description |
|---|---|---|
| `slug` | string | Page identifier. The page lives at `https://readingmarker.com/books/<slug>`. Unique. |
| `title` | string | Book title as shown on the page. |
| `author` | string | Author name(s) as shown on the page. Multiple names are comma-separated. |
| `first_published` | integer or empty | First-publication year as recorded on the page (from Open Library). Empty when unknown. For translated or classic works this can reflect an edition rather than first publication; check before citing. |
| `kind` | string | Reading Marker's page type: `fiction`, `young-readers`, `practice` (practical nonfiction), `ideas` (ideas, history and science), `memoir`. |
| `reading_lists` | string | Semicolon-separated slugs of the Reading Marker reading lists the book appears on, e.g. `fantasy-books;young-adult-books`. Lists live at `https://readingmarker.com/reading-lists/<slug>`. Empty if none. |
| `genre_hub` | string | Display names of the same lists (Fantasy, Romance, Young Adult, Business and Self-Help), semicolon-separated. |
| `editors_rating` | float or empty | Reading Marker Editor's rating, 0-10, one decimal, exactly as shown on the page. Empty when the page shows no Editor's rating. |
| `rating_rubric` | string | Rubric used for the rating: `narrative` (fiction and memoir), `practice` (practical nonfiction) or `ideas` (ideas, history and science). Empty when not recorded. |
| `age_guidance` | string | Age guidance from the page's content guide, e.g. `12+`, `Adults`. Free text; not normalized. |
| `series_name` | string | Series name when the page marks the book as part of a series. |
| `series_position` | string | Position in the series as written on the page, e.g. `Book 1 of 7`. Free text. |
| `guide_word_count` | integer | Length of Reading Marker's guide for the book, in words. |
| `open_library_work` | string | Open Library work ID (e.g. `OL27482W`), for joining with Open Library data: `https://openlibrary.org/works/<id>`. |
| `page_url` | string | Canonical URL of the book's guide. |

## How the Editor's rating works

Each criterion is scored 1-10 and the rating is the weighted mean, rounded to one decimal. Rubrics and weights:

- **Narrative** (fiction, memoir): prose and craft 25%, story and character 20%, emotional impact 20%, readability 15%, originality 10%, staying power 10%
- **Practice** (practical nonfiction): insight 25%, evidence 20%, practical value 20%, clarity 15%, originality 10%, staying power 10%
- **Ideas** (history, science, ideas): insight 25%, evidence 25%, clarity 20%, originality 15%, staying power 15%

The full method is published at https://readingmarker.com/about. Ratings in this file were checked against the live pages (random sample of 25: 0 mismatches) on 2026-12-22.

## Known limitations

- `first_published` comes from catalog records and is wrong for a small number of books (for example, a few translated classics carry the year of a later edition). Treat it as a hint, not an authority.
- `age_guidance` is editorial free text and uses several styles (`Adults`, `Adult`, `Adults (18+)`).
- Ratings and list membership change as guides are revised. This is a snapshot.

## Citation

> Reading Marker (2026). *Reading Marker Book Guides: Open Metadata* [Data set]. https://readingmarker.com. Licensed under CC BY 4.0.

Attribution for reuse: "Source: Reading Marker, https://readingmarker.com". Questions and corrections: hello@readingmarker.com.
