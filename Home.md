Welcome to my GitHub pages wiki!

This wiki will cover guidelines, tips, tricks, problems & solutions I encountered in the context of creating my GitHub pages,
blogs, actions etc.

The main purpose is to move more technical aspects away from other repo's like /OEIS which are rather dedicated to the more specific goal of providing content directly related to [the official OEIS](http://OEIS.org).

Also, you're here for help with creating GitHub pages, which may be messy (e.g., page titles with HTML but HTML is forbidden and/or escaped in `page.title` because they are also used in several kinds of "Tables of Contents").
Soooo, **are you sure there isn't a better solution**, for example creating pages in a wiki instead?

Indeed, we decided true GitHub pages should maybe be reserved for content that really **must** be displayed as a plain HTML page (for running JavaScript etc) and/or other files that must be available for direct download from anywhere else on the world.

## More about GitHub pages: (UNDER CONSTRUCTION -- Cleanup required!)

You came here for **details, tips & tricks for creating GitHub pages**.
You will find some below, but **don't forget (again!!)** that we now prefer **other ways of publishing content** (for OEIS or other) here on GitHub:
* On [this wiki](.) or another one, _e.g._ [the one of the /OEIS repo](/m-f-h/OEIS/wiki): better readable, easier to create, edit, link to & manage than Jekyll pages or posts.
* True GitHub pages should be reserved for HTML pages, assets & code (`.py` & `.gp` files) which require to be displayed as a web page (with JavaScript) or downloaded "as is".
* For most other content, the wiki is the better option for many good reasons.
* That said, don't forget that [you also have **a blog** here, at m-f-h.github.io/](https://m-f-h.github.io/OEIS/).
  To create a post,

Now, about the files in this and other repos wher "pages" is activated:
- `.html` files will be published verbatim on [https://m-f-h.github.io/OEIS/](https://m-f-h.github.io/OEIS/).
- `.py` files are also published but won't be shown in the Table of Contents, nor displayed un the browser, but directly downloaded.
- `.md` files will by formatted to html through Jekyll, using [_layouts/default.html](https://github.com/m-f-h/OEIS/blob/main/_layouts/default.html)
- They **must not have ':'** in the filename.
- They may have a YAML header (or not).
  - The YAML header my have entries `title: ...`, `permalink: ...`, `mathjax: true`, or any other (standard or custom) entry.
  - These parameters are available in the templates such as `_layouts/default.html` as `page.title`, `page.permalink`, ...
  - If the YAML header has `permalink: /short/` or `permalink: name.html`, it makes the page available as `https://m-f-h.github.io/OEIS/short` 
    or `https://m-f-h.github.io/OEIS/name.html`, respectively.
  - If the header does not contain `title:...`,
    then `page.title` is inferred from the first "header line" (`# Title` or `## Subtitle`) in the body.
    (More precisely, the `# Title` is stripped of HTML such as links, italics and superscripts, which do work in `# Title`:
    - see for example [this page](/A035014/) which has "[A035014](...oeis.org/...) *et al.*: blah..." in its title.)
    - The reason is that they `htmlencode` the `{{page.title}}`.
    - For the same reason, you **can not use any HTML** (`<i>`, `<sup>`, ...) in `title: ...`.
      It would be shown verbatim in the `<h1>{{page.title}}</h1>`.
  - The standard layout prints `<h1>{{page.title}}</h1>` **in addition** to any `# Title` in the body.
  - Thus, if `title:...` is omitted in the header and `page.title` is inferred from `# Title` (or `## Subtitle`) in the body,
    this **title is printed twice!**
     NOTE TO MYSELF: **I must implement a `hide_title: true` option.**
     BUT, I don't know yet in which file (of the `minima` theme I use) the `{{page.title}}` appears.
    I have only made a local copy of `_layouts/default.html`, which has `{{ content }}`. The `{{page.title}}` must be somewhere inside that.
    Maybe some `page.html` or so...
  but it looks fine in the "Tables of Contents".
  - If `title: ...` is given in the header, it will be used in the pages' "Tables of Contents",
    **and** it will appear on the web page as an < H1 > title,
    possibly **in addition** to a title given `# Title` in the body. (So it looks weird if both are given.
    Rather use a different `## Subtitle` in the body, if `title:...` is given.
  - If `title:` isn't given, the `# ...` will be used in the website's "Table of Contents" (part of which is displayed on the bottom of each page).
  - If neither `title:...` not `#...` is given, the filename will be used as page title and in the Table of Contents
  - Don't use HTML (like < i >, < sup >, ...) in `title:...`, it will appear correctly in the table of contents,
    but "escaped" and visible verbatim on the web page.
    Better use `# Title with HTML` in the first line of the body. Also math typeset with $...$ (cf. below) in `# Title...` appears nicely,
    but only on pages that have MathJax enabled.

   
  - The YAML header can have `mathjax: true` in order to use $ ... $ and $$ ... $$ for math formatting.
    - This will work fine in `# Title`, but not(double-check!) in `title: ...`
    - for can't be used Such math is not nicely displayed in the `title:`
      (where HTML entities are "escaped", so < i >, < sup >, ... will be visible),
 

- The YAML header can have `mathjax: true` in order to use $ ... $ and $$ ... $$ for math formatting.
- This can't be used Such math is not nicely displayed in the `title:` (where HTML entities are "escaped", so < i >, < sup >, ... will be visible),
  but it looks fine in the "Tables of Contents".

