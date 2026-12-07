---
name: outputclass-generator
description: Generates and validates the outputclass and rev attributes that DITA topics need on their <title> tag, checking for collisions against a shared topic-identifier database. Use this whenever creating a new DITA/XML topic in a documentation repository, whenever a title tag is missing outputclass or rev, or whenever the user mentions outputclass, the rev attribute, or the publishing toolkit.
---

> Sanitized sample. Internal tool names, internal addresses, repository names, and access
> details have been removed or generalized.

# Outputclass generator

DITA topics carry two attributes on their first `<title>` tag:

```xml
<title outputclass="configure-the-thing" rev="20240924154229.448">Configure the Thing</title>
```

- `outputclass` is a unique, human-readable slug derived from the title. The online help uses
  it to identify the file, so it must never collide with another topic's.
- `rev` is a timestamp (`YYYYMMDDHHMMSS.mmm`) that records when the outputclass was assigned.

Writers have traditionally set these by hand, using a shared web tool. This skill generates and
validates the values locally against the same shared database, so the writer gets correct values
without leaving the editor. Use this skill for the product documentation it covers. For other
publications, use the team's existing web tool.

## Workflow

1. Get the topic's title (the exact text inside `<title>`) and the file's path relative to the
   repository root.
2. Run the helper script with the title and path. The script refreshes a local copy of the shared
   database before checking, so the duplicate check reflects the current state.
3. The script returns one JSON object. Act on its `status`:

   | status | meaning | what to do |
   |---|---|---|
   | `ok` | Valid and unique. | Show the writer the exact `outputclass` and `rev`, and the title-tag diff. Get approval before editing the file. |
   | `already_registered` | This file already has this outputclass in the database. | Nothing to do. Say so, and do not rewrite it. |
   | `existing_registration_mismatch` | This file is already in the database under a different outputclass. | Reuse the registered outputclass and timestamp instead of the new candidate. Writing a new value would register the file twice. Only rename the topic if the writer explicitly asks, because renames also need a redirect rule. |
   | `duplicate` | Another file already owns this outputclass. | Tell the writer which file owns it. Propose one or two more specific alternatives drawn from the title, then re-run the script with the new candidate to confirm it is free. Never pick a new slug without telling the writer why. |
   | `invalid` | Fails a basic rule: too long, starts with two digits, uses disallowed characters, or contains a preposition or article. | Explain the reason, adjust the title or choose a shorter candidate, and re-run the check. |
   | `db_error` | The database could not be read. | Report the message. Do not guess uniqueness. If the writer must proceed without a check, state that the result is unverified. |

4. After an `ok` result, edit the title tag, but show the diff and get explicit approval before
   writing. Insert both attributes on the first `<title>` element, and keep any attributes it
   already has:

   ```xml
   <!-- before -->
   <title>Configure the Thing</title>
   <!-- after -->
   <title outputclass="configure-the-thing" rev="20240924154229.448">Configure the Thing</title>
   ```

   If the tag already has other attributes, such as `id`, keep them and add `outputclass` and
   `rev` alongside.

## Why the rules work this way

- **Length, character, and word rules.** The validation rules match the shared web tool exactly,
  so a value this skill approves also passes the web tool's check, and the reverse holds. Do not
  loosen or change these rules locally.
- **Uniqueness is checked against the current database, not assumed.** Outputclasses share one
  namespace across the whole publication. Two unrelated topics with the same outputclass break file
  identification, so the check runs every time, not only at the start of a session.
- **The skill never writes to the database.** It reports a correct, checked value. A separate
  process updates the database.

## Troubleshooting

- If the script fails with an authentication error, the writer probably needs network access to
  the repository or a configured access key. Check with the team's documentation or support.
- If the script fails to start, check the Node.js version. The database reader needs a recent
  release. Run `node --version` to check.
