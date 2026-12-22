# The harbouR explorer

Package maintainer R. Heller ([ORCID
0000-0001-8006-9742](https://orcid.org/0000-0001-8006-9742))

![harbouR logo](figures/logo.svg)![harbouR logo](figures/logo-dark.svg)

The Zenodo DOI `10.5281/zenodo.21889936` is reserved for `harbouR` and
will resolve after publication.

[`hb_run_explorer()`](https://cttir.github.io/harbouR/reference/hb_run_explorer.md)
launches a Shiny app for working with a SeaTable base without writing
any R. Use the application to *inspect* the contents of a base and the
programmatic API
([`hb_read_table()`](https://cttir.github.io/harbouR/reference/hb_read_table.md),
[`hb_query()`](https://cttir.github.io/harbouR/reference/hb_query.md)
and related functions) to *process* the data.

The app and its UI dependencies (`shiny`, `bslib`, `reactable`) live in
`Suggests`, so the client itself stays headless. If something is
missing, the launcher names it. The Excel download also requires
`writexl`. If this package is missing, a message appears when a workbook
is requested.

## Open something

The application can be tested without a SeaTable account or a network
connection:

``` r

harbouR::hb_run_explorer()
```

Then choose **Use the example base** in the Source panel. It loads a
bundled `.dtable` holding a column of nearly every type harbouR
supports, so every panel has something to show.

The Source panel takes three kinds of input:

- **A `.dtable` file.** Drop in a SeaTable export and work entirely
  offline. Nothing leaves your machine.
- **A server.** A URL and an API token. The token field is never
  pre-filled from your environment, because a value passed to a password
  input is written into the page’s HTML.
- **The example base**, above.

By default, Shiny rejects uploads exceeding 5 MB. As an export
containing attachments often exceeds this limit, the explorer accepts
files of up to 1 GB while running. To specify a different limit, set the
`shiny.maxRequestSize` option in bytes before starting the application.
An explicitly specified value is retained:

``` r

options(shiny.maxRequestSize = 2 * 1024^3) # 2 GB
harbouR::hb_run_explorer()
```

An existing file can also be supplied to the application. Extract its
assets when opening the file, as in the Source panel. Otherwise, the
attachments in a `.dtable` download are omitted:

``` r

harbouR::hb_run_explorer(
  harbouR::hb_read_dtable("my-base.dtable", assets = "extract")
)
harbouR::hb_run_explorer(harbouR::hb_client())
```

## The panels

The left panel lists all tables in the base. Below each name, a coloured
segment represents each column and identifies the type of data it
contains. The *shape* of a table with sixty columns is thus apparent
before the table is opened. A table containing predominantly
measurements can be distinguished from one containing predominantly
text.

- **Data.** The table as a tibble, searchable and filterable.
  List-valued cells - attachments, multi-selects - are joined for
  display, because a cell shows one value. Set how many rows to read.
- **Schema.** Every column, the SeaTable type it holds, the R type
  harbouR reads it as, its four-character key, and whether it can be
  written. The colours match the bands in the rail.
- **Query.** A SeaTable SQL console. It needs a server: a `.dtable` is a
  file, not a database, and the panel says so rather than failing.
- **Export.** Download the base as `.dtable`, as an Excel workbook, or
  as zipped CSVs - or just the table you are looking at, as one CSV
  holding all of its rows, however many the Data panel shows, each cell
  written as the panel shows it. A `.dtable` of a base opened from a
  file keeps the base and the extracted attachments still available when
  downloaded. Missing attachments and symbolic links left out of the
  download produce a warning in the app; reopen the original file to
  restore its attachments. A live base has no file behind it, so its
  `.dtable` is rebuilt from the rows: it keeps the values, but not the
  column types, select options, attachments or views, and the app says
  so when you download it. The workbook and the zipped CSVs flatten
  whatever a cell cannot hold, which the app tells you about.

## Colour

The explorer retains its colourblind-safe, perceptually uniform viridis
palette independently of the package badge. Column types are grouped
into families comprising text, quantity, time, choice, attachment,
relationship and fields maintained by SeaTable. Each family is assigned
the same colour throughout the application, including the left panel and
the schema table.

## Next steps

- [`vignette("harbouR")`](https://cttir.github.io/harbouR/articles/harbouR.md) -
  the five-minute end-to-end story.
- [`vignette("column-types")`](https://cttir.github.io/harbouR/articles/column-types.md) -
  the coercion layer in detail.
