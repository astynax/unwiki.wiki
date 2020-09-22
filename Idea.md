# UnWiki - simplistic information management tool.

- Whole structure mimics file/folder structure
- Every folder have an index page that contains either
  - List of files & subfolders and optional handcrafted content
  - Custom page

Index pages contain a gallery of files with names and/or text from `descript.ion` file.

Folder can have a `meta.toml` with full description and other customizations.

*Site generator* processes each file with markup (`.md`, `.org`, ...) using *page generator* that produces HTML. For each folder *site generator* calls an *index generator* (default or custom) that produces an index page. *Site generator* should check hyperlink consistency.

### Defaults

Any folder with non-markup files should be viewable as default index page until some customization will be applied. Such behavior will make possible to have "Galleries" of screenshots and such stuff.

Any markup page should have basic navigation (breadcrumbs). So you can just drop `.md`-file somewhere and it will be integrated at least into indexed folder hierarchy.