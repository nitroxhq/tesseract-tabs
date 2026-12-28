<p align="center">
  <img src="src/assets/logos/tesseract-tabs-padded.png" alt="tesseract tab manager logo" width="120" height="120" />
</p> 

# tesseract tab manager
a file manager for your browser tabs. the cure for tab ocd.
> maybe tesstab for short

<p align="center">
  <img src="src/assets/@insp/tab-manager-ui.png" alt="tesstab old ui" />
</p>

*this is the old wip ui; updated ui concept/plan coming soon*


## why?
1) my tab management is hell and ive needed a fix for a while. 
    i came up with the idea for this extension around spring 2026 and have returned to it dec 2026 because i'm tired of my [tesseract](https://github.com/nitroxhq/tesseract)-less workflow of exporting tabs i wanna close to text and storing it in obsidian or a cloud-syncable, saas app like google docs or capacities or something.
2) it's a good, small-medium sized project (hopefully) i can ship to hack club in a (hopefully) reasonable amount of time while learning more about implementation of browser extension functionality via javascript and making a web app that uses ui and technical dependencies without becoming bloated.

## features
(part 1 - very basic)
- view all your tabs in a compact, detail-rich list that supports multiselect with `shift` and `ctrl` for taking quick bulk actions - without manually scrolling through your tab bar and selecting groups of tabs a section at a time.
- export schema similar to [this one](https://chromewebstore.google.com/detail/copy-urls/efkmnflmpgiklkehhoeiibnmdfffmmjk?hl=en&pli=1) and the custom schema i've built for my manual tex-based tab exports - to make the tab export process much simpler

(part 1.5 - basic)
- detect zen browser spaces as well as essentials and pinned tabs and account for them in text-export schema

(part 2 - main)
- multiple file-manager-style views for your tabs
- a preview pane with tab metadata at a glance
- the ability to use a custom schema for your tab exports 
- support for ai, manual, and automated (rule-based) sorting of tabs into tab groups both in the manager UI and in exports - irrespective of tab group support from your browser
    - ai would at least mainly require an api key from a provider
- support for detecting tab groups from the browser

(part 3 - later)
- switch main export ux to allow for exporting to note/text/link saving/web capture applications, such as [tesseract](https://github.com/nitroxhq/tesseract), and especially object/link focused ones such as raindrop, mymind, sublime, karakeep, linkwarden, capacities, and tana writer.
- improve support for and integration with tesseract for tab exports 
    - such as integrating with tesseract's object + tag sysems (upon logging into tesseract account + sync method)
    - and pivot to being more of a companion app for tesseract that also works with other tools besides tesseract

## installation

coming soon lol

## ai disclosure

uhh idk none yet - planning ig?
