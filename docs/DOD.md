# Definition of done — what is still open

The **live checklist**. Keep it short: when an item closes, tick it, write the *result* into whatever
long-form record you keep, and delete the detail from here. A session should be able to pick up the
work by reading this file alone.

## The standing schema gate — *parked*

**Parked 2026-11-11: the app has no database.** Room went in the strip (`optional-modules.md`), so
there is no `APP_SCHEMA_VERSION` to bump. The gate comes back, as written below, the day a feature
adds a table.

**An update must migrate an existing install without losing anything** (ADR-0001). This item does not
close. Whenever `APP_SCHEMA_VERSION` changes, all five hold before the release goes out:

1. `MIGRATION_x_y` written **and registered in** `APP_MIGRATIONS` for every step. A migration Room
   never runs is not a migration, and nothing about the build complains.
2. The exported `app/schemas/*/N.json` committed — every later migration is transcribed from it,
   never from the entity classes.
3. `SchemaGateTest` extended, so the **launch gate** is proven to let the upgrade through. Every
   migration test opens the database directly and walks past that gate; this assertion is the only
   thing standing in front of it.
4. A migration test proving the **rows survive** — read values back, do not merely assert nothing
   threw. `runMigrationsAndValidate` compares *shapes* and is blind to a table emptied by a cascading
   `DROP`.
5. **An actual upgrade watched on a phone**: install the previous build, put real data in it, install
   the new one over the top, confirm the app opens and the data is there.
   `./gradlew assembleDebug -PreleaseShapedDebug` is how to do this without touching a Play install —
   it is minified *and* `BuildConfig.DEBUG == false`, so migrations are registered rather than the
   destructive fallback. ⚠️ **Both halves are load-bearing**: a plain debug build takes the fallback
   and proves the opposite of what you wanted.

`scripts/schema-gate.py` enforces 1–3 mechanically in CI. Items 4 and 5 are yours.

## Before the first upload

- [x] **Delete what the app does not need.** Room, backup export/restore and reminders went 2026-11-11;
      photos and the tip stay.
- [x] **Decide `minSdk` deliberately, before launch.** Kept at 26 (owner, 2026-11-12).
- [x] **Regenerate the feature graphic** once the listing copy is written:
      `python3 art/make-feature-graphic.py`. Done 2026-11-17 with the arrow mark, English and Polish,
      taglines from the listing's short descriptions; `play-metadata.py` uploads them with the listing.
- [x] **Replace the placeholder domain.** Items deleted 2026-11-11; the home screen is an empty
      **Score an end** screen.
- [x] **Rewrite `scripts/edge-to-edge.py`'s SCENES** against your screens. Rewritten in the strip;
      all 10 legs green on a dispatched run of `6b0ca73`, 2026-11-12
      ([run](https://github.com/maks-sredniawa/archery-scorer/actions/runs/43167927367)).
- [x] **Make the artifact allowlists yours.** All four `aab-*.py` scripts passed on a local
      `bundleRelease` of `6b0ca73`, 2026-11-12: three permissions (two from Play Billing, one from
      AndroidX), no features, no orientation locks, Polish complete.
- [x] **Choose the palette.** Range green, chosen 2026-11-11 (`phase-0.md` section 4).
- [x] **Make the support address work both ways.** `archery-scorer.support@maksforge.com`: *Send mail as*
      confirmed and the signature set, 2026-11-12; the listing and IARC use the same address. The
      non-Gmail spam check is not needed: the domain is the owner's own (owner, 2026-11-17).
- [x] **Write the listing.** `docs/store-listing.md`, English and Polish, category *Sports*, 2026-11-12.
- [ ] **Capture the screenshots** with `scripts/screenshots.py` from a release-shaped build, in every
      listing language, into `art/play-screenshots/`. Play wants at least two before the first review.
- [x] **Put the app on maksforge.com.** In development on the home page and the profile README,
      icon included, 2026-11-12.
- [x] **Write the privacy policy.** Live at `maksforge.com/archery-scorer/privacy-policy`, 2026-11-12.
- [x] **Answer the Console's App content pages and write [`play-app-content.md`](play-app-content.md).**
      All ten declarations answered 2026-11-12, each dated in that file.
- [x] **`LICENSE` and `README.md`.** Source-available kept (owner, 2026-11-12).
- [x] **The upload keystore**, created and backed up 2026-11-12, and its four `UPLOAD_*` secrets
      set the same day: *The upload key* in `RELEASING.md`.
- [x] **Set up the GitHub repository.** Ruleset and rebase-only merges in place; the release-please
      PAT was set 2026-11-12 and expires around 2027-11-12.
- [x] **Create the service account and set `PLAY_SERVICE_ACCOUNT_JSON`**, 2026-11-12:
      `archery-scorer-play-ci` in its own Cloud project `archery-scorer-play`, invited with no
      account permissions, the two app permissions on this app only, and no expiry date.
- [x] **Plan the closed test.** Recruiting testers is not a concern for this app (owner, 2026-11-12);
      the testers and the Console-made first closed release are in [`RELEASING.md`](RELEASING.md).
- [x] **Decide the `applicationId` deliberately.** `com.maksforge.archeryscorer`, fixed by the Play
      entry created 2026-11-12 (default listing language en-US, free).

## The tip — open until Play and a phone have proved it

ADR-0007. The code is in; these are the parts only Play and a phone can prove. The steps are
*Selling the tip* in [`RELEASING.md`](RELEASING.md).

- [x] **Keep it or delete it, before the first upload.** Kept (owner, 2026-11-11).
- [x] **A build with billing on internal testing, then the four products created and active.** 0.2.0 on
      internal 2026-11-12; `tip_small`, `tip_medium`, `tip_large`, `tip_xlarge` active 2026-11-13, purchase
      option `tip`, multi-quantity on, Poland at exactly 5.00 / 10.00 / 20.00 / 50.00 PLN.
- [x] **The tip reaches Play's purchase sheet.** On the `play-api36` emulator, 2026-11-13, installed from
      the internal track as a licence tester: all four prices loaded, and the small tip opened Play's
      sheet with the quantity picker and the test card. No purchase was made: the buy-and-buy-again
      check is unnecessary (owner, 2026-11-13).
- [x] **The debug build shows no tip section and no card.** Read on the emulators, 2026-11-17: no tip
      section in Help and feedback on `pixel-api36` or `urgent-api26`, so `.debug` got no `offers`. The
      card rests on the code: it needs `offers` too, and `tipAskDue` waits on ends nothing counts yet.
- [x] **Content rating with *digital purchases* Yes.** Submitted that way 2026-11-12; Brazil 14+.

## Before the next upload

Re-declarations a change owes Play, written down the day the change merges and ticked when the
Console matches. A new permission, foreground service or data type is a Console change that waits in
*Publishing overview* for *Send for review* with the upload that needs it. Empty most of the time.

## After the closed test

- [ ] **The production-access application is in, with its answers recorded verbatim** in
      [`play-app-content.md`](play-app-content.md). Until it is granted the production track does not
      exist. The app this template was extracted from waited one day; that is one datapoint, not a
      promise. **If it comes back rejected, read the reason before changing any artifact.** Changing
      the build first leaves you arguing the reason against a different build.
- [ ] **Add the production countries in the Console** — *Test and release → Production → Countries /
      regions*. A new app's production track targets none, the API cannot add them, and a dry run
      does not catch it ([`RELEASING.md`](RELEASING.md)).
- [ ] **Decide the first production number.** release-please never jumps to `1.0.0` by itself (with
      the major at 0 even `feat!:` bumps the minor), so it takes a `Release-As: 1.0.0` footer
      ([`RELEASING.md`](RELEASING.md)), or a deliberate decision to stay on 0.x. In order: production
      access granted, *then* that version's release notes in every locale on an ordinary branch (never
      on release-please's own, which it force-pushes), *then* the AAB and the listing go up together.
- [ ] **Turn on the weekly CI run once the app is live on Play.** Add under `on:` in
      `.github/workflows/ci.yml`:

      ```yaml
      schedule:
        - cron: '47 1 * * 0'
      ```

      Until then edge-to-edge runs only from the Run workflow button. GitHub's schedule is
      best-effort: a week with no run is not a green week.

## Standing checks that never close

- [ ] **Every release: run the artifact checks on the built AAB**, not on the source.
      `aab-permissions.py` is the one that finds what a *dependency* merged into your manifest —
      a permission you never declared, or a `uses-feature` that quietly filters the app off devices.
- [ ] **Every release: read the release notes gate's output** rather than trusting it passed.
- [ ] **Every Play declaration: confirm Data safety still holds** against
      [`play-app-content.md`](play-app-content.md), and write the date of the re-read here.
- [ ] **Every dependency bump: re-run `licensee`.** The build fails on an unallowed licence, which is
      the point — but the fix is two things, the allowlist *and* the bundled text.
- [ ] **Test the release-shaped build on a device.** A missing R8 keep rule does not crash; it makes
      a feature silently stop working.
