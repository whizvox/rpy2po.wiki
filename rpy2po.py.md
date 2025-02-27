In the root of the project directory, `rpy2po.py` is supplied as a command-line tool.

# General Usage

`rpy2po.py` has 5 general modes of operation:

* [Export a PO or POT file](#export-a-po-or-pot-file)
* [Export Ren'Py translation files](#export-renpy-translation-files)
* [Generate an example names map file](#generate-an-example-names-map-file)
* [Verify a PO file against a POT file](#verify-a-po-file-against-a-pot-file)
* [Merge a PO file with a POT file](#merge-a-po-file-with-a-pot-file)

## Export a PO or POT File

This is achieved by running the following:

    python rpy2po.py --export=(po|pot) --project=<dir> --lang=<lang> [--lang=<lang>...] [--filter=<filter>...] [--names=<file>] [--dest=<dir>]

If the `export` argument is not specified, the tool defaults to exporting PO files. This will generate 2 files per language: `<lang>.po` and `formats.<lang>.json`. *(work-in-progress)*

## Export Ren'Py Translation Files

This is achieved by running the following:

    python rpy2po.py --export=rpy --lang=<lang> [--lang=<lang>...] [--project=<dir>] [--dest=<dir>] [--stage]

If `--stage` is present, the `project` argument is ignored, and all translation files will be put in `./export/<lang>`. If `--stage` is absent, then the `project` argument is required and will overwrite any conflicting files in `<project dir>/game/tl/<lang>`.

## Generate an Example Names Map File

This is achieved by running the following:

    python rpy2po.py --gennames

A file will be created at `./char_names.json`.

## Verify a PO File Against a POT File

This is achieved by running the following:

    python rpy2po.py --verify=<pot file> --lang=<lang> [--lang=<lang>...] [--dest=<dir>]

This will check if all entries in the POT and PO files are in the same order, and each entry has the same `msgctxt`, `msgid`, and occurrence(s).

## Merge a PO File with a POT File

This is achieved by running the following:

    python rpy2po.py --merge=<pot file> --lang=<lang> [--lang=<lang>...] [--dest=<dir>]

This will overwrite the targeted PO files!

# Arguments

* `--gennames`: Generates an example of a character name map in `char_names.json`. If this is specified, all other
arguments are ignored.
* `--project=<dir>`: (**Required**) The root directory of the Ren'Py project
* `--lang=<lang>`: (**Required**) The language to process. Can supply multiple languages (e.g. `--lang=en --lang=fr`)
* `--export=po|pot|rpy`: (**Default**: `po`) Whether to read Ren'Py files and export to a PO/POT file
(`--export=po|pot`), or to read from a PO file and export Ren'Py translation files (`--export=rpy`)
* `--filter=<filter>`: (**Default**: `**/*.rpy`) A file filter for input files. Only used when `--export=po`. Can supply
multiple filters (e.g. `--filter=script-*.rpy --filter=definitions.rpy`)
* `--dest=<dir>`: (**Default**: `./export`) The directory to output exported PO/POT files if `--export=po|pot`. If
`--export=rpy`, this is instead used as the location of the PO files.
* `--names=<file>`: (**Default**: `char_names.json`) Path to a JSON file containing a mapping of character variable
names to normal character names. Only
used when `--export=po`
* `--stage`: If supplied, exported `.rpy` files will be put in a local `staging` directory rather than in the project
directory. Only used when `--export=rpy`