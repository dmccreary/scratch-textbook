# Zensical migration TODO

Flagged during the MkDocs -> Zensical migration (see `docs/conversion-plan.md`
and `docs/fleet-rollout-status.md` in the `zensical-test` pilot repo for the
full runbook). Neither item below is a migration regression that needs an
agent-authored fix; both are left for the author's own judgment. This file is
excluded from the build via `exclude_docs: **/TODO.md`.

## 1. `glightbox` lightbox/zoom is silently dropped under Zensical

`mkdocs.yml` has the third-party `glightbox` plugin active. Under plain
MkDocs it wraps every image in an `<a class="glightbox">` link and loads
`glightbox.min.js`/`glightbox.min.css` so clicking an image opens a zoomable
overlay.

Under Zensical, the `<a class="glightbox">` markup still gets added to every
image, but the JS/CSS bundle is never included in the build output. The
practical effect: clicking any image (sim screenshots, the cover, the mascot
admonition poses) just navigates to the raw image file instead of opening an
overlay. This is a known class of regression across the wider Zensical
migration (confirmed separately in `hydroponics`, `learning-sciences`, and
`p5-textbook`) -- third-party plugins beyond the social-preview case can be
silently dropped with a real (not cosmetic) feature loss. Per the author's
standing call on this class, it is not a cutover blocker; flagging here
rather than chasing a fix.

A related, narrower wrinkle on top of the above: on the one *flat* (not
`index.md`-in-its-own-folder) page in this book that has raw `<img>` tags --
`docs/learning-graph/mascot-test.md` -- Zensical's glightbox-compatibility
layer computes one extra `../` for the 14 raw `<img src="...">` test-grid
images (verified by comparing the built HTML from both builders: MkDocs
keeps the author's already-correct `../../img/mascot/<pose>.png`; Zensical
emits `../../../img/mascot/<pose>.png`, one level too many). Since the JS
bundle is missing either way, this has no additional practical effect right
now, but it's the same "extra `../` on a flat page" bug class documented
during the wider rollout (`raspberry-pi-stem`). Not fixed here because the
author-written path is already correct for MkDocs; "fixing" it for Zensical
would break MkDocs.

## 2. Missing MicroSims-listing social-preview image

`docs/sims/index.md` has `image: sims/index-screen-image.png`, but that file
does not exist anywhere in the repo. This is a pre-existing content gap (the
file was never generated), not something the migration caused -- the same
`sims/index-screen-image.png` pattern has turned up in several other books in
this fleet. The page's `og:image`/`twitter:image` tags resolve to a URL that
will 404 until a real screenshot is added at that path.
