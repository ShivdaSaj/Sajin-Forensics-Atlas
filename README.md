# Forensics Atlas

**The field guide to digital forensics tooling.** A visual, searchable atlas of 519 digital forensics and
incident response (DFIR) tools, libraries, labs, CTFs and learning resources in 36 categories, organised by
investigation phase so learners know where to start and professionals find the right tool fast.

**Live site: https://forensics.sajinshivdas.online**

![Forensics Atlas home page with the evidence lens](docs/demos/hero.gif)

This repository is the public guide to the website: what it offers, how to use every page and option, and where
the content comes from. The site's source code is not published here.

---

## Contents

- [What's new](#whats-new)
- [At a glance](#at-a-glance)
- [Home](#home)
  - [The evidence lens](#the-evidence-lens)
- [Explore the atlas](#explore-the-atlas)
- [Tool details](#tool-details)
- [Search everything (command palette)](#search-everything-command-palette)
- [Learning path](#learning-path)
- [Scenario toolkits](#scenario-toolkits)
- [Saved shortlist](#saved-shortlist)
- [Template library](#template-library)
- [NIST Catalog](#nist-catalog)
- [Contribute a tool](#contribute-a-tool)
- [Themes](#themes)
- [Phone and tablet](#phone-and-tablet)
- [Categories](#categories)
- [Shareable links](#shareable-links)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Accessibility and privacy](#accessibility-and-privacy)
- [FAQ](#faq)
- [License](#license)

---

## What's new

- **NIST tools in every category** (December 2026): all 256 tools from NIST's Computer Forensics Tools & Techniques
  Catalog are now regular atlas entries, filed under the atlas's own categories, bringing the atlas to 519 entries.
  Two categories are new: **Media Sanitization** and **Search & Hash Analysis**. [See how](#nist-tools-in-the-atlas).
- **NIST Catalog** (December 2026): a new **NIST Catalog** tab that brings NIST's Computer Forensics Tools &
  Techniques Catalog into the atlas: 256 tools across 41 forensic functionalities, searchable by what they do and
  by technical parameters. [See the NIST Catalog](#nist-catalog).
- **Template library** (December 2026): a new **Templates** tab with 22 digital forensics templates: evidence
  and submission forms, chain-of-custody forms, incident handling worksheets, a report template and reference
  guides, with 40 checked download links. [See the template library](#template-library).
- **The evidence lens** (December 2026): the home page hero is now an animated magnifier. Real tool and artifact
  names drift as particle dust, and a moving lens brings them into focus and names the tool under it.
  [See how it works](#the-evidence-lens).
- **Contribute a tool**: suggest a tool, library or resource from any page; every submission is reviewed before
  it is published. See the [contributing guide](CONTRIBUTING.md).
- The list keeps growing: 519 entries in 36 categories, 8 recommended picks.

## At a glance

| | |
| --- | --- |
| **Entries** | 519 tools, libraries and resources (219 open source, 8 recommended picks; 243 added from NIST's catalog) |
| **Categories** | 36, grouped into Tools, Learn, Resources and Develop |
| **Investigation lifecycle** | Prepare → Identify → Acquire → Preserve → Examine → Analyze → Report |
| **Templates** | 22 forensic templates with 40 download links from their publishers |
| **NIST Catalog** | 256 tools and techniques in 41 forensic functionalities, from NIST's catalog |
| **Pages** | Home, Explore, Learn, Toolkits, Templates, NIST Catalog, Saved, plus the Contribute a tool pop-up |
| **Filters** | Category, maintenance status, experience level, free-text search, sort |
| **Themes** | 7 colour themes with a light/dark toggle |
| **Works on** | Desktop, tablet and phone; keyboard friendly; no sign-up, no tracking cookies |

## Home

The home page is the starting point:

- **The evidence lens**: an animated magnifier over a field of real tool names (see below).
- **Hero search**: type a term (for example *memory*, *registry*, *iOS*) and jump straight to matching tools.
- **Popular shortcuts** to the most-used categories: Memory Forensics, Mobile Forensics, Windows Artifacts,
  CTFs and Challenges, Network Forensics.
- **Live counters**: entries, categories, recommended picks and open-source projects.
- **Two ways in**: *I'm learning* (a guided path) and *I'm a practitioner* (task-based toolkits).

![Searching from the home page](docs/demos/search.gif)

<sub>Type a term in the hero search and press Enter: Explore opens with the matching tools.</sub>

### The evidence lens

The right side of the hero is an "evidence field": names of real tools from the atlas (Autopsy, Volatility,
plaso, Wireshark and more) and common forensic artifacts (`$MFT`, `Amcache.hve`, `NTUSER.DAT`, file-header bytes
such as `MZ 90 00`) drift as particle dust. A magnifying lens moves across the field, and wherever it passes the
dust clears and the names appear sharp and slightly magnified, like evidence coming into focus.

![The evidence lens following the pointer](docs/demos/lens.gif)

<sub>Move the pointer over the field: the lens follows, clears the dust and names the tool under the crosshair.</sub>

| What you do | What happens |
| --- | --- |
| Nothing | The lens drifts slowly across the field on its own |
| Move the mouse over the hero | The lens follows your pointer with a smooth, springy motion, then drifts again when you stop |
| Tap the field (phone or tablet) | The lens moves to where you tapped |
| Read the **Lens · identified** panel | It names the tool under the lens and its category; click it to open that tool |

Details:

- The lens has a crosshair, a glowing rim and a slowly rotating ring of tick marks labelled
  *EXAMINING · EVIDENCE · 1.12×*, with a faint colour fringe at its edge.
- It follows the site's theme, including the light themes and High Contrast.
- If your system asks for **reduced motion**, the dust stays still and the lens only moves when you point at it.
- It pauses when the hero is scrolled out of view or the tab is in the background, so it doesn't use power while
  you aren't looking at it.
- It is decorative: the same tools are all reachable from search, Explore and the category pages.

- **Investigation lifecycle**: every category is mapped to a phase of an investigation. Pick a phase to see the
  categories and tools that belong to it.

![Choosing investigation phases](docs/demos/lifecycle.gif)

<sub>Select a phase to see what it covers and the categories that support it.</sub>

## Explore the atlas

`#/explore` lists every entry. The sidebar holds the categories (with entry counts); the main area shows the
results as cards.

![Using Explore: category, filters, list view and sort](docs/demos/explore.gif)

<sub>Pick a category (its banner lists its functions in the NIST Catalog), combine the Active and Advanced filters, switch to the list view and back, sort A → Z, then open the NIST Catalog filtered to the category's function.</sub>

Options on this page:

| Option | What it does |
| --- | --- |
| **Category** (sidebar) | Show one category. Subcategories are indented under their parent |
| **Filter box** | Narrow results by name, description, tag or language |
| **Maintenance status** | Any · Recommended · Active · Unmaintained · Archived |
| **Experience level** | Any · Beginner · Intermediate · Advanced |
| **Sort** | Relevance · A → Z · Status |
| **Grid / list** | Switch between cards and a compact list |
| **Save** (bookmark icon) | Add the entry to your shortlist |

Each category page opens with a banner that explains the category, its experience level, its investigation
phase and how many entries it has, plus a **Suggest a tool** button. Categories that match functions in NIST's
catalog also show an **In the NIST Catalog** row: one button per function with its tool count (for example Disk
Imaging on the Imaging page, or Drone Forensics on Mobile Forensics), each opening the
[NIST Catalog](#nist-catalog) filtered to that function. The list layout fits more entries on
screen. Filters combine and are kept in the address, so a filtered view can be bookmarked or shared.

**Status badges**

| Badge | Meaning |
| --- | --- |
| Recommended | A standout tool, a good first choice |
| Active | Maintained project |
| Unmaintained | No recent activity; test carefully before relying on it |
| Archived | Kept for reference; the project is no longer developed |

## Tool details

Click any entry to open its details panel without leaving the page:

- name, description, status, experience level and investigation phase;
- website, repository and category;
- for tools from NIST's catalog, links to the tool's page and similar tools in the **NIST Catalog** tab;
- GitHub badges where available (stars, last commit, licence, top language);
- notes such as "No commits for 2+ years";
- **Visit project**, **Save** and **Copy link** (a direct link to this tool);
- **More in this category**: related tools to compare.

![Opening a tool's details](docs/demos/tool-details.gif)

<sub>Open a tool, check its GitHub badges, save it, copy its link, jump to a related tool, then press Esc.</sub>

Press `Esc` or click outside the panel to close it.

## Search everything (command palette)

Press `Ctrl K` (or `⌘ K` on a Mac), or `/`, or click **Search 519 tools…** in the top bar, from any page. The search
box covers the whole atlas, all 519 tools and resources in 36 categories, and says so ("Search 519 tools & resources
in 36 categories…"). The counts come from the live list, so they stay current as entries are added.

- **Before you type**, it lists all 36 categories, grouped as in Explore (Tools, Learn, Resources, Develop), with
  their entry counts.
- **As you type**, results cover every entry's name, description, category, language and tags (for example
  *NIST CFTT* or *media sanitization*), plus matching categories, tools from the [NIST Catalog](#nist-catalog), and a
  "Search the NIST catalog" shortcut.
- Use `↑` `↓` to move, `Enter` to open and `Esc` to close.

![Searching with the command palette](docs/demos/command-palette.gif)

<sub>Click Search 519 tools…, scroll all 36 categories, search a tag (media sanitization), then type a name, pick a result with the arrow keys and press Enter to open it.</sub>

## Learning path

`#/learn` takes a newcomer from zero to investigator in five steps:

1. **Foundations**
2. **Build your lab**
3. **Core acquisition skills**
4. **Artifact analysis**
5. **Practise & prove it**

Each step links the right tools and resources, and the page also lists CTFs and challenges, books, blogs and a
glossary of common DFIR terms.

![Scrolling the learning path](docs/demos/learning-path.gif)

<sub>The five steps, each with the tools and resources to use.</sub>

## Scenario toolkits

`#/toolkits` gives ordered tool chains for common investigations, from triage to report:

- Windows intrusion triage
- Memory-first investigation
- Disk examination
- Mobile device extraction
- Network intrusion
- macOS investigation
- Document & image authenticity
- Enterprise IR at scale

Each toolkit can be saved to your shortlist in one click.

![Saving a toolkit](docs/demos/toolkits.gif)

<sub>Save a whole toolkit in one click; its tools appear under Saved.</sub>

## Saved shortlist

Bookmark tools anywhere on the site and find them under **Saved** (the menu shows how many). Use it to build a
kit for a case, a course or a lab.

- **Copy as Markdown**: export the shortlist as a Markdown list to paste into notes, a report or a README.
- **Clear**: empty the list.

The shortlist is stored only in your browser; nothing is sent to a server and no account is needed.

![Building and exporting a shortlist](docs/demos/saved.gif)

<sub>Bookmark tools, open Saved and copy the list as Markdown.</sub>

## Template library

The **Templates** tab collects ready-to-use paperwork for digital forensic work in one place:

- **Evidence and submission forms** from forensic labs and agencies (for example DSU's Madison Cyber Labs and the
  Texas DPS crime lab).
- **Chain-of-custody forms** from NIST, SANS and Forensic Focus.
- **Incident handling worksheets**: the SANS incident handling forms, the MS-ISAC worksheet and the NIJ sample
  worksheets.
- **Template packs** such as Evidence First (forms A0–A4) and Zekastra (forms F-01–F-09).
- **A master digital evidence form and an examination report template** that you can copy and fill in.
- **Reference guides**: the SWGDE model SOP for computer forensics, NIST IR 8387 on evidence preservation and
  INTERPOL's guidelines for first responders.

How to use it:

- **Find a template**: search by name or field, or filter by pack, type (form, pack, worksheet, report, guide
  and more) and **access**: free download, free to read online, account needed, paid or link not verified.
- **Open a template** to see what it records, section by section, and which template packs include it.
- **Downloads**: each template lists its official files (PDF, Word or web form) with a badge for the access
  level, the licence and the date the links were last checked. Files open on the publisher's own site; the atlas
  links to them rather than copying them.
- **Copy Markdown / Download .md**: take the template's fields with you as a Markdown checklist.
- **Coverage matrix and gap analysis**: further down the tab, see which sections each form includes, what the
  three template packs add, the sections no form covers, and recommendations for a complete evidence form.

![Filtering the template library and opening a template's downloads](docs/demos/templates.gif)

<sub>Browse the coverage matrix and the gaps and recommendations, then filter to free downloads, search for incident handling forms and open the SANS set's downloads.</sub>

## NIST Catalog

The **NIST Catalog** tab lets you search the
NIST Computer Forensics Tools & Techniques Catalog (NIST CFTT), run by NIST's Computer Forensics
Tool Testing (CFTT) program with DHS, without leaving the atlas. It answers the question "which tools can do *this*?":
NIST describes 41 forensic functionalities (disk imaging, deleted file recovery, mobile acquisition, memory capture,
drone forensics and more), each with technical parameters such as supported interfaces, image formats or hash
algorithms, and lists the tools whose developers reported them.

- **Search by functionality**: choose a functionality from the sidebar (grouped into acquisition, memory and live
  response, recovery and search, systems and applications, mobile and IoT, images and video, and suites), then
  **refine by technical parameters**. A tool must match at least one option you pick in a parameter, and every parameter
  you use; each option shows how many tools report it.
- **Search everything**: type a tool, developer, file format, device or app (for example *WhatsApp*, *E01* or
  *APFS*); matching functionalities are suggested too.
- **Filters**: host operating system, tools that list a test report, and tools that are also in the atlas.
  Sort by name, most recently updated or most functionalities.
- **Tool pages**: version, release date, host OS, links to the developer's site and test reports, and
  the parameters reported for each functionality, with an **Open in the atlas** button when the tool is also listed
  here.
- **Taxonomy**: every functionality's parameters and options, with tool counts, searchable.
- **Coverage & gaps**: how many tools cover each functionality, which have one tool or none, options no tool reports,
  and how current the entries are.
- **Share and export**: the address bar keeps your functionality, parameters and search, so a link reopens the same
  results; copy the results as Markdown or download them as CSV.
- The **command palette** (`Ctrl K`) finds NIST catalog tools too.

![Searching the NIST Catalog by functionality and parameters](docs/demos/nist-catalog.gif)

<sub>Choose Disk Imaging, require E01 images and SHA2-256 hashing, search for a tool and open its page, jump to its atlas entry, and use the entry's NIST Catalog link to return to the filtered catalog.</sub>

The tab shows a snapshot of NIST's catalog, refreshed from time to time; the date is shown on the page. As NIST notes,
tool information is provided by each developer, a listing does not mean a tool has been tested, and the order of
results is not a recommendation. Tool developers submit and update their entries with NIST.

### NIST tools in the atlas

Every tool from the NIST catalog is also a regular atlas entry, so it shows up in **Explore**, search, the command
palette and your **Saved** list like any other tool. The atlas's own categories stay the main structure; each NIST
tool is filed under the one that fits it best, based on the functions NIST lists for it:

- Mobile, drone, GPS, vehicle and smartwatch tools → **Mobile Forensics**; write blockers and forensic copy tools →
  **Acquisition**; disk imagers → **Imaging**; browser, email, chat, social media and cloud tools → **Internet
  Artifacts**; password recovery → **Decryption**; deleted-file recovery and carving → **Carving**; image and video
  analysis → **Picture Analysis**; full forensic suites → **Frameworks**.
- Two new categories hold what had no home before: **Media Sanitization** (drive and mobile erasers) and
  **Search & Hash Analysis** (string search and hashing tools).
- Each entry says which NIST functions it is listed for, with the version and release date the developer reported,
  and links to the developer's site and any test report the developer supplied. Every entry carries a **NIST CFTT**
  tag: search *NIST CFTT* in Explore or the command palette to list them all.
- Open any of these entries and its details panel has a **NIST Catalog** row: a link to the tool's page in the NIST
  Catalog tab (its technical parameters), and a button for each NIST function it is listed for, which opens the
  catalog's search filtered to that function, so you can compare similar tools without leaving the site.
- The category pages work the same way: each one lists its NIST functions in an **In the NIST Catalog** row. A
  function with no tools (Smartwatch Extraction/Analysis, for now) shows 0, a gap in NIST's catalog.
- Tools the atlas already had (Autopsy, The Sleuth Kit, PhotoRec, Velociraptor and others) were not duplicated.

### Reusable as a skill

The NIST Catalog feature is also packaged as a reusable Claude skill, **nist-tool-catalog**, so the same searchable
catalog can be added to another website. It bundles:

- the catalog page as a dependency-free script with its own themable styles: search by functionality and technical
  parameters, tool pages, taxonomy, and coverage and gaps, working inside a site's router or standalone;
- a ready snapshot of the catalog data, and scripts to refresh it from NIST that stop if NIST's page layout changes;
- a data test, a runnable demo page and integration notes, including how to badge a site's own entries that are also in
  the catalog.

The skill is maintained in the site's private repository and is not published here.

## Contribute a tool

Know a tool, library or resource that belongs in the atlas? Open **Contribute a tool** from the menu, from the
**Suggest a tool** button on any category (the category is then pre-selected), or with a direct
link such as `#/contribute?cat=memory-forensics`.

The form matches the atlas itself:

| Field | Notes |
| --- | --- |
| Tool name, website or repository | Required. Shows a warning if the link is already listed |
| Category | Required. Grouped as in Explore, with entry counts and a short description; or **Suggest a new category** |
| Subgroup | Shown for categories that have subgroups, such as Forensic Libraries |
| What does it do? | Required. One or two sentences, as it would appear in the list |
| Project status | Active, Unmaintained or Archived |
| Language / platform | With suggestions from existing entries |
| Tags | Comma separated |
| About you | Optional name and email, used only if there is a question about the submission. Never published |
| Notes | Anything else that helps the review |

After sending you get a **reference number**. Every submission is reviewed before it is published; approved
tools appear in their category.

Read the **[contributing guide](CONTRIBUTING.md)** for what to submit, field limits, how to write a good
description and how to report a broken or outdated entry.

![Filling in the Contribute a tool form](docs/demos/contribute.gif)

<sub>Open the form from a category (it is pre-selected), see the warning for a link that is already listed, and fill in the details. This recording was cancelled, not sent.</sub>

## Themes

Choose the look with the theme button in the header (it switches between the site's light and dark themes). The
site offers seven themes, all designed for readability:

![Switching themes](docs/demos/themes.gif)

<sub>The light/dark button, then each of the seven themes.</sub>

Midnight · Daylight · Ember · Terminal · Deep Ocean · Paper · High Contrast

Your choice is remembered in your browser. The site also follows your system's *reduce motion* setting.

## Phone and tablet

Every page works down to phone width: a compact menu, the evidence lens below the hero text, swipeable category
chips, single-column cards, and a full-screen Contribute form.

![Using the site on a phone](docs/demos/phone.gif)

<sub>Open the menu, go to Explore, pick a category (with its NIST Catalog row), open a tool, tap Drone Forensics to see those tools in the NIST Catalog, then open the Contribute form.</sub>

## Categories

| Group | Categories (entries) |
| --- | --- |
| **Tools** | Tool Directories (2), Distributions (6), Frameworks (40), Live Forensics (10), IOC Scanner (5), Acquisition (45), Imaging (26), Media Sanitization (18), Carving (17), Search & Hash Analysis (7), Memory Forensics (16), Network Forensics (10), Windows Artifacts (15), NTFS/MFT Processing (8), OS X Forensics (7), Mobile Forensics (44), Docker Forensics (2), Internet Artifacts (34), Timeline Analysis (5), Disk image handling (4), Decryption (19), Management (4), Picture Analysis (21), Metadata Forensics (7), Steganography (7) |
| **Learn** | Learn Forensics (1), CTFs and Challenges (11) |
| **Resources** | Collections (3), Web (3), Blogs (5), Books (3), File System Corpora (2), Other (4), Labs (1), Related Awesome Lists (13) |
| **Develop** | Forensic Libraries (94) |

Counts reflect the list at the time of writing; the live site always shows the current numbers.

## Shareable links

Every view has its own address, so you can bookmark or share exactly what you see:

| Link | Opens |
| --- | --- |
| `/#/` | Home |
| `/#/explore` | All entries |
| `/#/explore/memory-forensics` | One category |
| `/#/explore?status=recommended&level=Beginner` | Filtered results |
| `/#/t/<tool-id>` | A tool's details panel (use **Copy link** in the panel) |
| `/#/learn` · `/#/toolkits` · `/#/saved` | Learning path, toolkits, shortlist |
| `/#/contribute` · `/#/contribute?cat=<category-id>` | Contribute a tool, optionally with a category pre-selected |

## Keyboard shortcuts

| Keys | Action |
| --- | --- |
| `Ctrl K`, `⌘ K` or `/` | Open search |
| `↑` `↓`, `Enter` | Move through and open search results |
| `Esc` | Close search, the tool panel or the Contribute form |
| `Tab` / `Shift Tab` | Move between links, filters and buttons |

## Accessibility and privacy

- Keyboard accessible throughout, with visible focus and labelled controls.
- A High Contrast theme, readable light themes and support for reduced motion.
- No account, no ads and no tracking cookies. Saved tools and your theme choice stay in your own browser.
- Project logos come from GitHub and the badges from shields.io, so your browser loads those images from them.
- Contribute a tool asks for a name and email only optionally; they are used only for questions about that
  submission and are never published.
- Served over HTTPS with strict security headers.

## FAQ

**Is it free?** Yes. There is no sign-up and nothing to install.

**How do I suggest a missing tool or report a broken link?** Use **Contribute a tool** on the site. For a
broken or outdated entry, submit it with a note explaining what changed.

**How often is the list updated?** The site follows various curated list and approved community
submissions; new entries appear as soon as they are published.

**Are the templates free?** Most are. Each template shows its access level; a few need an account or are sold
by their publisher, and the atlas says so before you click.

**What is the NIST Catalog tab?** A searchable copy of NIST's Computer Forensics Tools & Techniques Catalog,
so you can find tools by forensic function and technical parameters. Its data comes from NIST and tool developers;
the rest of the atlas is curated separately.

**Where are my saved tools stored?** Only in your browser. Clearing site data or switching browsers starts a new
list, so use **Copy as Markdown** to keep a copy.

## License

Released under the [MIT License](LICENSE).

---

© Sajin Shivdas. Site: [forensics.sajinshivdas.online](https://forensics.sajinshivdas.online) ·
GitHub: [@ShivdaSaj](https://github.com/ShivdaSaj)
