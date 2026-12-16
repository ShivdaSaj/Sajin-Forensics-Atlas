# Contributing to Forensics Atlas

Thank you for helping grow the atlas. Forensics Atlas lists digital forensics and incident response (DFIR) tools,
libraries, labs, CTFs and learning resources at **https://forensics.sajinshivdas.online**.

**All contributions go through the website's Contribute a tool form.** Every submission is reviewed before it is
published, and approved entries appear in their category on the live site.

**→ [Open the Contribute a tool form](https://forensics.sajinshivdas.online/#/contribute)**

![Filling in the Contribute a tool form](docs/demos/contribute.gif)

## Contents

- [What you can contribute](#what-you-can-contribute)
- [Before you submit](#before-you-submit)
- [How to submit, step by step](#how-to-submit-step-by-step)
- [Form fields](#form-fields)
- [Writing a good description](#writing-a-good-description)
- [Choosing a category](#choosing-a-category)
- [Project status](#project-status)
- [Updating or reporting an existing entry](#updating-or-reporting-an-existing-entry)
- [After you submit](#after-you-submit)
- [Privacy](#privacy)
- [Other ways to help](#other-ways-to-help)

## What you can contribute

- **Tools**: acquisition, imaging, memory, disk, network, mobile, cloud, timeline, artifact parsers and more.
- **Libraries** for building forensic tooling.
- **Learning resources**: courses, books, blogs, labs, CTFs and challenges.
- **Reference material**: datasets, file-system corpora, collections and related lists.

A good entry is clearly about digital forensics or incident response, has a working public page (a website or
a repository), and is useful to learners or practitioners. Open-source and free tools are especially welcome;
commercial tools can be submitted when they are widely used in the field.

Please don't submit: unrelated security tools, malware or tools whose main purpose is to cause harm, link
shorteners or download mirrors (link to the official page), or pages that need a sign-in to see what the tool is.

## Before you submit

1. **Search the site first.** Press `Ctrl K` (or `⌘ K`, or `/`) on any page and type the tool's name. The form
   also warns you if the link is already listed.
2. **Use the official link**: the project's repository or home page, starting with `https://`.
3. **Know where it fits**: skim [the categories](README.md#categories) or browse
   [Explore](https://forensics.sajinshivdas.online/#/explore) to pick the closest one.

## How to submit, step by step

1. Open the form in any of these ways:
   - **Contribute a tool** in the site's menu;
   - the **Suggest a tool** button at the top of any category page (the category is pre-selected);
   - a direct link: [`/#/contribute`](https://forensics.sajinshivdas.online/#/contribute), or with a category
     already chosen, for example
     [`/#/contribute?cat=memory-forensics`](https://forensics.sajinshivdas.online/#/contribute?cat=memory-forensics).
2. Fill in the required fields: **tool name**, **website or repository**, **category** and **what it does**.
3. Add the optional details if you know them: subgroup, project status, language, tags and notes.
4. Select **Send for review**.
5. Keep the **reference number** shown on the thank-you screen. Quote it if you need to follow up.

## Form fields

| Field | Required | Limits and tips |
| --- | --- | --- |
| Tool name | Yes | Up to 120 characters. Use the project's own name and capitalisation |
| Website or repository | Yes | A public `http://` or `https://` link to the official page. The form warns if it is already listed |
| Category | Yes | Pick the closest listed category, or **Suggest a new category…** and name it |
| Subgroup | When shown | Appears for categories that have subgroups, such as Forensic Libraries |
| What does it do? | Yes | 10 to 1,000 characters; one or two sentences, as it would appear in the list |
| Project status | No | Active (default), Unmaintained or Archived |
| Language / platform | No | Up to 60 characters, e.g. *Python*, *Rust*, *Windows*. Suggestions come from existing entries |
| Tags | No | Comma separated; up to 8 tags of up to 40 characters each, e.g. `evtx, windows, triage` |
| Your name | No | Up to 80 characters |
| Email | No | Only used if the reviewer has a question about this submission. Never published |
| Notes for the reviewer | No | Up to 1,000 characters: why it belongs, how you use it, anything that helps the review |

## Writing a good description

- Say **what it does and for what evidence**, in plain words: *"Parses Windows event log (EVTX) files into a
  searchable timeline."*
- Lead with the purpose, not the history or the author.
- Mention the platform or format when it matters (Windows, iOS, NTFS, PCAP, memory images).
- Avoid marketing language ("the best", "revolutionary") and avoid copying a long README.
- One or two sentences is ideal; the reviewer may shorten or edit it to match the list's style.

## Choosing a category

- Choose the category a practitioner would look in first. For example, a tool that extracts browser history
  belongs in **Internet Artifacts**, a Python package for reading disk images in **Forensic Libraries**.
- If a tool does several things, choose its main purpose; mention the rest in the description or tags.
- If nothing fits, choose **Suggest a new category…** and name it. The reviewer decides whether to create it or
  to place the tool in an existing category.

## Project status

| Status | Use it when |
| --- | --- |
| Active | The project is maintained (recent commits or releases) |
| Unmaintained | No activity for a long time, but it still works or is still referenced |
| Archived | The project is archived or retired and is listed for reference |

If you are unsure, leave it as **Active**; the reviewer checks it. The **Recommended** badge on the site is
chosen by the reviewer and can't be requested.

## Updating or reporting an existing entry

To report a broken link, a moved repository, a wrong description or a project that is no longer maintained,
submit the form for that tool with the **current** link and explain the change in **Notes for the reviewer**
(include the old link if it changed). If the form says the link is already listed, mention the tool's name and
the problem in the notes of a new submission using the correct link.

## After you submit

- Your submission goes into the review queue. Nothing appears on the site until it is approved.
- The reviewer may edit the name, description, category, status or tags so the entry matches the rest of the list.
- Approved tools appear in their category; check the category page or search for the name.
- Submissions that are duplicates, off-topic, broken or unsafe are not published.
- If you sent the same link twice while it is still waiting, you get the same reference number; there is no need
  to resend it.
- To prevent spam, each network can send a limited number of submissions per hour. If you see "Too many
  submissions", wait an hour and try again.

## Privacy

- Your name and email are optional. They are used only to ask about your submission, are never published, and
  are deleted 90 days after the submission is approved or rejected.
- The site has no accounts and no tracking cookies. See
  [Accessibility and privacy](README.md#accessibility-and-privacy).

## Other ways to help

- **Share the atlas** with students, colleagues and your DFIR community.
- **Problems with the website itself** (a page that doesn't load, a layout problem on your device, an
  accessibility issue): open a **[bug report](https://github.com/ShivdaSaj/Sajin-Forensics-Atlas/issues/new?template=bug_report.yml)**
  with the page link, what happened, what you expected, and your browser and device. Please don't post personal
  data or case details in issues.
- **Ideas for the website** (a new page, filter, view, toolkit, shortcut or accessibility improvement): open a
  **[feature request](https://github.com/ShivdaSaj/Sajin-Forensics-Atlas/issues/new?template=feature_request.yml)**
  describing the problem it solves and how it should work.
- **Tool suggestions** belong in the website form above, not in GitHub issues or pull requests, so that every
  suggestion is reviewed in one place.

By contributing you agree that your submission (the tool's name, link, description, category and tags) may be
edited and published on Forensics Atlas.
