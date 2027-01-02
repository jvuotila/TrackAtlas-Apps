# Changelog

## 1.6.3

- Support local schema-2 Digiroad and overview packages, including the
  reconciled whole-road display and condition references. Retain schema-1
  compatibility and the existing explicit update and rollback lifecycle.
- Support independent, owner-initiated nationwide pavement works and
  surface-change downloads directly from Väylävirasto, with bounded
  validation and preservation of the previous snapshot on failure.
- Provide conservative display-only condition estimates from compatible
  locally installed sources; never change measured values or routing.
- Retain the pinned upstream Valhalla image, app slug, existing settings,
  graph selection and backup-excluded map cache. No map data is bundled.
- Use matching TrackAtlas integration code (PR #140 or later compatible
  revision). HAOS acceptance and public data-distribution approval remain
  separate from this software release.

## 1.6.2

- Support the optional national 32 m Maanmittauslaitos hillshade package.
- Support signed map catalog v2, compatible release selection, update
  discovery, and explicit verified downloads and rollback.
- Preserve the existing map cache, routing graph, app slug and country
  selection during a software-only update.
- Use matching TrackAtlas integration code for the new features. No map
  archives or published catalog are bundled with the software.
- Development release candidate for HAOS validation; public map data
  distribution and full RP02 production acceptance remain pending.
