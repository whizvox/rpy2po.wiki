Let's use this snippet as an example:

    # game/mods/sisterhood/script-ch1.rpy:275
    translate es sisterhood_ch1_sh_ch1_11abf1a2:
    
        # li "Hello, Hanako."
        li "Hola, Hanako."

There are several pieces of information that each translation entry contains:
* Source file: `game/mods/sisterhood/script-ch1.rpy`
* Source line number: `275`
* Language identifier: `es`
* Hash ID: `sisterhood_ch1_sh_ch1_11abf1a2`
* Original code: `li "Hello, Hanako."`
* Translated code: `li "Hola, Hanako."`

Converting this to a PO entry results in the following:

    #. Lilly speaking
    #: game/mods/sisterhood/script-ch1.rpy:275
    msgctxt "sisterhood_ch1_sh_ch1_11abf1a2"
    msgid "Hello, Hanako."
    msgstr "Hola, Hanako."

Notice how some information seemingly was left behind. Namely, the dialogue from each code snippet has been extracted and used as the `msgid` and `msgstr`. This information is stored in a separate file (in this case, `formats.es.json`) like so:

    "li \"[what]\"": [
        "sisterhood_ch1_sh_ch1_11abf1a2"
    ]

As you can see, the dialogue has been replaced by a `[what]` token, which is used as a format for both the original and translated snippets. When it comes time to reconstruct a Ren'Py translation file, the `[what]` token will be replaced by the dialogue. This ultimately ensures that the translator need not concern themselves with writing valid Ren'Py code. The only exception to this is when lines of dialogue include [Ren'Py style tags](https://www.renpy.org/doc/html/text.html#styling-and-text-tags), but that's much easier to deal with.

Now, what about that `#. Lilly speaking` line? Well, when exporting PO files, it is recommended you supply a **names map**. You can learn more about that [[here|Names-Map]]. A PO entry that includes a comment that starts with `#.` is known as a translator comment. This gives additional context to the translator. `rpy2po` automatically supplies this context by including the name of the speaker.