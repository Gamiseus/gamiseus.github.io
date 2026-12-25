# Site changelog

What changed on the QuarterMaster site.

## 1.2.9

- a mod's page shows the pictures of a README that stands at the top of its repository

## 1.2.8

- the mod list names each mod's other recent releases and betas (from its last 10 releases), each checked by the safety scan and given its own checksum, so the launcher can install them
- a release listed before is checked again when the scan has changed, when the repository loses an allowance it was listed with, or when its file was uploaded again
- a release the scan holds that is not the mod's latest stays off the list, and the site's owner hears of it as with a latest one

## 1.2.7

- a Contributors page in the top bar thanks everyone who has helped build QuarterMaster, with each one's changes in a list that opens with a click
- the wiki can fold a long list away the same way

## 1.2.6

- the mod list names the QuarterMaster each listed release needs (its `min_qm` and `qm_features`, from the release's own files), so the launcher can tell before an import that a mod would be skipped

## 1.2.5

- a mod's summary in the list and on its page may be up to 200 characters; one taken from the mod's description ends at a whole word with "…" instead of stopping mid-word

## 1.2.4

- on wide screens the wiki's text sits in the middle of the page, with the sidebar to its left

## 1.2.3

- an older wiki address whose section has moved to another page goes to the page that has it now
- the modding wiki's sidebar and contents sort its pages into groups
- each group in the wiki's sidebar folds away; only the group of the page you are reading starts open
- the wiki's section lists leave out the page's name where a section's title repeats it

## 1.2.2

- the safety check reads a mod's text files as code whatever their extension, not only `.lua` and `.toml`
- patches written in the short form (`[[pattern]]`, `[[module]]`, ...) are read like the long form

## 1.2.1

- a mod whose id is not plain lowercase letters, digits, `_` or `-` is not listed

## 1.2.0

- a mod id stays with the repository that listed it first, so nobody else can publish under it
- every release of every listed mod goes through a safety check before it appears
- a release that does not pass is not listed; the version before it stays, with a note on its page
- one registration file can list several repositories
- registration pull requests are reviewed automatically, and merged when every check passes
- mod pages show what the mod can do

## 1.1.0

- the modding wiki: a page per part, a sidebar, coloured code, and the whole wiki on one page
- search over the wiki and the mods
- QuarterMaster's changelog
- the editor schemas, at fixed addresses
- the mod list is cards; a card shows the picture the mod's author chose
- wider pages
- the download button goes to QuarterMaster's releases
- the site checks for new mod releases every 15 minutes
- the updates page is gone; the feed (`updates.xml`) stays

## 1.0.0

- the mod list, a page per mod, and the mod index QuarterMaster's Browse tab reads
- registration by pull request; discovery by the `quartermaster-mod` topic