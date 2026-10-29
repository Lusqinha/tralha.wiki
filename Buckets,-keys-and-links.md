## Buckets and object keys

A bucket groups files that share rules. Names have 3 to 63 characters from `a-z`, `0-9` and `-`, with no hyphen at either end.

Each file is an object with a key such as `pr-128/login-before.png`. The namespace is flat: slashes have no special meaning to storage, but listings group keys by `/`, so they behave like folders. Keys cannot be empty, start with `/`, contain control characters or have `.` or `..` segments.

Uploading to an existing key replaces the object. Its links keep working and now serve the new content.

Every object records its size, a content type detected from the first bytes of the file, the sha256, optional free-form JSON metadata, creation and update times and the time of its last access.

Text documents (`text/*` and JSON up to 2 MB) are indexed for full-text search, together with their key, so a search for `login` also finds `notes/login.md`.

## API keys and scopes

A key looks like `trh_` followed by 43 random characters. Only its sha256 is stored, so the value is shown once, at creation.

A key carries one or more scopes in the form `bucket:permission`. The bucket part accepts glob patterns.

| Permission | Allows |
|---|---|
| `read` | list buckets and objects, read objects, search |
| `write` | upload and overwrite objects, create upload URLs |
| `delete` | delete objects |
| `share` | create, list and revoke public links |
| `admin` | everything, plus creating buckets, changing rules and settings and signing into the panel |

Examples: `*:read` reads every bucket, `pr-*:share` shares in any bucket whose name starts with `pr-`, and `*:admin` is a full administrator.

Keys can have an expiry (`tralha key create … --expires 90d`). Each successful use records the time and the client IP, which `tralha key list` shows next to the key's status. Revoking or expiring a key also invalidates panel sessions opened with it and upload URLs it created.

## Public links

A link is a random 22-character token stored in the database and served at `/p/<token>` on the public port. Links never expire unless an expiry is given, because an image in a merged pull request should keep working for as long as the PR exists.

Revoking a link deletes the token. The server stops serving it at once, although responses are cacheable for an hour, so a browser or GitHub's image proxy may keep showing a copy until then.

What a link returns depends on the file:

- Images, PDFs, video, plain text, CSV and JSON open in the browser.
- Markdown is rendered as a sanitized HTML page; add `?raw=1` for the source.
- HTML and any other type are sent as downloads.

Every response carries a sandbox Content-Security-Policy, `X-Content-Type-Options: nosniff` and `Referrer-Policy: no-referrer`. See [[Security model]].

## Public-read buckets

A bucket created with `--public` (visibility `public-read`) serves every object at `/b/<bucket>/<key>` without links. Use it for content that is meant to be public anyway, such as a project's images, and keep agent output in private buckets.

## Upload URLs

Binary files reach tralha in one of three ways:

1. `PUT /api/buckets/<bucket>/objects/<key>` with a key that can write.
2. The panel's upload button or drag and drop.
3. An upload URL, which is how agents send files.

An upload URL comes from `create_upload` (MCP) or `POST /api/buckets/<bucket>/uploads`. It points at `/upload/<token>` on the private port, accepts one `PUT` within 10 minutes and stores the body under the key chosen when the URL was created. The token is checked before the body is read, it is marked as used before the write so two concurrent requests cannot both succeed, and it stops working if the key that created it is revoked or loses write access.

Upload URLs are built from `TRALHA_API_URL`, so that variable must be an address the agent's machine can reach.
