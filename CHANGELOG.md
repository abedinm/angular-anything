# Changelog

## Unreleased

- A refused target now says what is wrong with it: an unknown key, a missing `role`, an empty `name`, an `index` below 1, or a problem inside `within` (#49 by @RajGahoi, also proposed in #51 by @badrisatyam1-ctrl).
- `replay` and `gate` name the recording file that is not valid JSON, for example `03.json is not valid JSON at position 2 (line 1 column 3)`, and still print none of its text (#50 by @RajGahoi, with the typed lock read from #52 by @badrisatyam1-ctrl).
