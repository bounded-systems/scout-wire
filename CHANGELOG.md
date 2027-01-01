# Changelog

## 0.4.0 — 2026-08-21

### Minor

- Relicense from PolyForm-Noncommercial-1.0.0 to MIT. Versions up to and including 0.3.0 stay under PolyForm. No API change.

## 0.3.0 — 2026-07-22

### Minor

- Extend the read surface for Front Desk board reads: `ProjectItemOutput` gains `contentId` + `itemId` (node ids), `createdAt`, and `isPrivate`, and tightens `state` to `OPEN`/`CLOSED`/`MERGED`; new org verbs `repos`, `orgOpenWork`, and `orgMergedPrs`.

