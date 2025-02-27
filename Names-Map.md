A **names map** is essentially a mapping of Ren'Py character variable names to translator-friendly character names. Let's use the following Ren'Py translation entry as an example:

    # game/mods/sisterhood/script-ch1.rpy:275
    translate es sisterhood_ch1_sh_ch1_11abf1a2:

        # li "Hello, Hanako."
        li "Hola, Hanako."

If you're not familiar with the codebase from which this is derived from, it's not entirely clear who is speaking. The character variable name, `li`, gives a pretty strong hint, but it would be much more convenient if the translator could see exactly who is saying this line.

This is where the names map helps us out. In usage, it is a JSON file that looks like this:

    {
        "li": "Lilly",
        "ha":" Hanako",
        "hi": "Hisao",
        "n": "Narrator (NVL)"
    }

As you can see, it's a pretty simple format. The Ren'Py variable name is the key, and the character name is the value. When exporting PO or POT files, the speaker name is added as a translator comment:

    #. Lilly speaking
    #: game/mods/sisterhood/script-ch1.rpy:275
    msgctxt "sisterhood_ch1_sh_ch1_11abf1a2"
    msgid "Hello, Hanako."
    msgstr "Hola, Hanako."

Because the variable name is `li`, `Lilly` is used as the character name.

You can also generate an example of a names map by running the following command in the project root directory:

    python rpy2po.py --gennames

This will create a new file at `./char_names.py`.