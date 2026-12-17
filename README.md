# terratutor-library

Free book collections for the Library in TerraTutor, the tutoring app by TerraByte Solutions LLC.
There is no code here: each collection ships as a file on a
[release](https://github.com/TerraByte-Dev/terratutor-library/releases), and the list of
collections is signed.

## Collections

| Release | Collection | Books | Grade bands | Size |
|---|---|---|---|---|
| [2026-11-16](https://github.com/TerraByte-Dev/terratutor-library/releases/tag/2026-11-16) | Core reading: classic books (`terratutor-core-reading` 1.0.0) | 170 | K-2, 3-5, 6-8, 9-12 | 25.5 MB |

## What a release holds

| File | What it is |
|---|---|
| `index.json` | Every collection: id, version, book count, grade bands, licence, the release tag that holds its zip, its size and its sha256. |
| `index.json.sig` | Ed25519 signature over `index.json`'s exact bytes (64 raw bytes). |
| `<id>-<version>.zip` | One collection. It is attached only to the release where it is new or changed. |

TerraTutor reads `index.json` from the latest release and ignores it unless the signature verifies
against the public key built into the app. It installs a zip only when the zip's size and sha256
match the signed list.

## Licence

The book texts are in the public domain in the United States; some come from the CC0 editions by
[Standard Ebooks](https://standardebooks.org). Front and back matter are left out and the text of
each book is unchanged. Collected by TerraByte Solutions LLC for TerraTutor's free-reading shelf,
for use in the United States.
