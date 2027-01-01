# Releasing

Push an annotated `vX.Y.Z` tag on `main`: `.github/workflows/release.yml` builds, signs, notarizes and publishes it.

The tag's annotation is what users read in Sparkle and on GitHub, so write it in a file and tag with `git tag -a vX.Y.Z -F notes.txt`:

- `Carbon X.Y.Z`, then a blank line.
- What changes for the user, in plain text: one paragraph, or for several changes the name of each area (`Window`, `Webhook`) above its list.

Done when:

- `https://carbon.alexandrejoly.me/download` serves the new DMG, and `spctl -a -t open --context context:primary-signature -v <dmg>` accepts it;
- the appcast (`https://carbon.alexandrejoly.me/appcast.xml`) and `gh release list` show the new version.
