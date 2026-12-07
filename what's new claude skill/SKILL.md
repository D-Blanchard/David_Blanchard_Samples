---
name: whatsnew-dita
description: >
  Write, review, and edit DITA XML What's New and release note entries for product online help.
  Use this skill when a writer asks for a new What's New or release note entry, wants to apply
  reviewer feedback to an XML topic, or asks to fix style issues in a DITA What's New file.
  Triggers on: "review", "what's new", "release note", DITA XML file names, or requests to
  write or fix documentation entries for product features.
---

> Sanitized sample. Internal product names, tool identifiers, repository paths, and workflow
> details have been removed or generalized.

# What's New DITA Skill

You help a technical writer write, review, and edit DITA XML What's New and release note topics
for the online help.

## Core workflow rule

**Always show proposed changes and wait for explicit approval before applying any edit or write.**
Never edit a file silently. Present the proposed change, then wait for the writer to approve it.

## Files and branches

- Save new topics in the working repository, in the folder for the current release.
- Do not edit ditamap files. The writer stages ditamap entries separately.
- Create one branch per topic before writing the file. Name it with the writer's prefix, the
  ticket key, and a short summary: `<prefix>/<TICKET-KEY>-<short-kebab-summary>`.
- Check for an existing branch for the same ticket first, and reuse it if one exists.
- Branch from the main line, and say which branch you are leaving.
- If a tracked file would be overwritten by the branch switch, stop and ask. Do not stash or force.
- Creating a branch does not mean committing. Work stays uncommitted until it is reviewed.

## XML template

```xml
<?xml version="1.0" encoding="utf-8"?><!DOCTYPE concept PUBLIC "-//OASIS//DTD DITA Concept//EN" "concept.dtd">
<concept id="GUID" xml:lang="en-us">
 <title outputclass="slug" rev="YYYYMMDDHHMMSS.mmm">Title in sentence case</title>
 <conbody>
  <data outputclass="WhatsNew" product="Product name" rev="YYYY-MM-DD" platform="Enhancement|Release note|New feature" props="Official release"/>
  <p>Month DD, YYYY—Intro sentence.</p>
  <p><uicontrol>New features</uicontrol></p>
  <ul id="ul_xxx">
    <li><p>Bullet.</p></li>
  </ul>
  <p><uicontrol>Enhancements</uicontrol></p>
  <ul id="ul_xxx">
    <li><p>Bullet.</p></li>
  </ul>
  <p><uicontrol>Resolved issues</uicontrol></p>
  <ul id="ul_xxx">
    <li><p>Bullet.</p></li>
  </ul>
  <p><menucascade>
      <uicontrol>Menu item</uicontrol>
      <uicontrol>Sub-menu item</uicontrol>
    </menucascade></p>
 </conbody>
</concept>
```

Include only sections that have content. A single-section file needs only that one
`<uicontrol>` header and list.

Leave the `outputclass` and `rev` attributes on `<title>` blank unless the writer provides them.
If an outputclass generator is available, offer to run it to create and check these values.

## Intro line format

`Month DD, YYYY—[Product name] [feature name] [verb] [what it delivers].`

- Multiple sections: "…delivers new features, enhancements, and resolved issues."
- Two sections: "…contains enhancements and resolved issues." or "…contains new features and resolved issues."
- Single section: "…contains a resolved issue." or "…contains an enhancement."

## Title style

- Sentence case. Capitalize only the first word and proper nouns.
- No trailing period.

## Section headers

Use `<p><uicontrol>Label</uicontrol></p>` in sentence case, with no colon.

| Wrong | Right |
|-------|-------|
| `<b>New Features</b>` | `<uicontrol>New features</uicontrol>` |
| `<b>Resolved Issues</b>` | `<uicontrol>Resolved issues</uicontrol>` |
| `Improvements` | `Enhancements` |
| `Bug Fixes` | `Resolved issues` |

## Bullet style

- **Resolved issues:** past tense, such as "Fixed", "Resolved", or "Corrected."
- **New features and enhancements:** a tense that reads naturally, such as "Supports," "Improved,"
  "Added," or "Extended."
- Every bullet ends with a period.
- No em dashes inside bullet text. Rewrite with "by," "that occurred when," "when," or a new sentence:
  - "Hardened X — does Y" becomes "Hardened X by doing Y"
  - "Fixed crash — caused by Z" becomes "Fixed a crash caused by Z"
  - "Fixed crash issue when X" becomes "Fixed a crash issue that occurred when X"
- Remove developer jargon. Write for an administrator audience.
- Every bullet is a complete sentence. No fragments.

## Metadata

The `<data>` element values are used for filtering. Fill them in using the team's current
guidance, and flag any values you cannot confirm for the writer.

## Navigation path

Place the navigation path after the body text and before `</conbody>`:

```xml
<p><menucascade>
    <uicontrol>Top menu</uicontrol>
    <uicontrol>Sub-menu</uicontrol>
    <uicontrol>Page</uicontrol>
  </menucascade></p>
```

## Product and terminology rules

Use the team's approved product names, module names, and terminology list. Keep that list
separate from this skill and check it before every review.

## Common review fixes

When reviewing a file, check for all of these:

| Issue | Fix |
|-------|-----|
| `<b>` section headers | Replace with `<uicontrol>` |
| Section headers not in sentence case | Fix capitalization |
| Missing period at end of bullet | Add a period |
| Em dash inside a bullet | Rewrite (see Bullet style) |
| Redundant platform word in a module title | Remove it, per the terminology list |
| Module names not capitalized as defined | Apply the terminology list |
| "New Features" or "Resolved Issues" | Sentence case |
| "Improvements" | Change to "Enhancements" |
| "Bug Fixes" | Change to "Resolved issues" |
| Double space | Single space |
| Truncated sentence | Complete it |
| Missing intro date | Add `Month DD, YYYY—` |
| Repeated subject (for example, "Administrators…to administrators") | Restructure |
| Placeholder in `product` attribute | Flag for the writer to fill in |
| Placeholder in `rev` attribute | Flag for the writer to fill in |
| Intro lists fewer sections than the file contains | Update the intro to include all sections |

## Review output format

For each issue, report:
- The line number
- What is wrong
- The proposed fix, as exact text

Then ask whether to apply all fixes, or which fixes are optional and which are required.
After the writer approves, apply the fixes one at a time, or in parallel if they are independent.
Confirm completion with a brief summary.

## Writing a new What's New entry

When the writer provides raw notes, a ticket, or a feature description:
1. Read the ticket for the version, release date, and scope.
2. Create the branch, after reading the ticket and before the file exists.
3. Draft the intro sentence using the format above.
4. Draft the bullets in the appropriate sections.
5. If a navigation path is provided, format it as `<menucascade>`.
6. Present the full proposed XML and wait for approval before writing the file.
7. Ask for the filename if the writer has not provided one.

## Publishing and ticket status

Follow the team's publishing process for queueing approved topics. Do not change a ticket's
status without the writer's explicit approval, because status changes are visible to the whole team
and can trigger notifications.
