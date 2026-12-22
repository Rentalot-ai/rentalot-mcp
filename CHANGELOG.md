# Changelog

All notable changes to @rentalot/mcp-server will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.4.0] - 2026-12-21

### Fixed

- create_contact now shows its parameters to AI assistants; before, clients were shown an empty list.
- send_draft no longer offers a replacement subject or body: the API ignored them and sent the stored draft. create_draft no longer offers a subject, which was dropped too; set it with update_draft.

### Changed

- Webhook tools support contact.created, contact.deleted, event.created, event.cancelled, event.deleted and showing.deleted; list limits go up to 200 on plans that allow it.
- send_draft tells assistants never to retry when a message may already have been delivered.

### Added

- create_showing accepts an idempotencyKey, so a repeated request books once.

## [0.3.0] - 2026-09-30

### Fixed

- Align MCP property and contact schemas with the canonical CRM API contract
- Expose update_property fields in the public MCP schema

### Changed

- Document development-only trial eligibility and account-wide quota recovery
- Align property tools with canonical propertyType and exact Studio filters
- Align Makefile test target with Vitest

### Added

- Property create/update tools accept nullable unitNumber (max 50 characters), and property tool docs describe unitNumber and read-only buildingId responses.

## [0.2.2] - 2026-04-08

### Changed

- Rename publicChatEnabled to prescreeningEnabled in update_settings tool (backward-compatible)

## [0.2.1] - 2026-03-26

### Added

- Add imageUrls parameter to create_property tool (1–20 URI array)

## [0.2.0] - 2026-03-25

### Added

- Add role and language fields to contact schemas
- Draft tools now support 'subject' field for email drafts on create_draft, update_draft, and send_draft
- Property tools: 13 new fields on create/update (amenities, leaseMinMonths, depositAmount, squareFootage, etc.) and 4 new list filters (minBathrooms, availableBefore, petFriendly, hasParking)
- Settings tool: full coverage of all agent preferences (28 fields) and email notification preferences (10 fields)
- GitHub Actions CI with lint, typecheck, test, build, and changelog validation
- GitHub Actions release workflow with chlog-powered release notes

### Changed

- Migrate API error responses to RFC 9457 format
- Add webhook secret rotation endpoint
- Disable GitLab CI in favor of GitHub Actions

### Fixed

- Session enum drift: status filter now accepts 'draft' (was 'cancelled'), reviewStatus accepts 'pending_review' (was 'pending')
- Removed invalid 'status' filter from list_properties (not supported by API)
- CI test job now uses vitest instead of bun test runner
- Fix schema drift test — align path param names ({id} not {propertyId}) and regenerate OpenAPI fixture with 8 previously missing endpoints

## [0.1.0] - 2026-03-25

### Added

- Initial MCP server exposing 37 Rentalot API tools
- Property, contact, showing, conversation, and session management tools
- Property image management (list, upload, confirm, delete, reorder)
- Property image import from external URLs
- Settings and webhook subscription tools
- Showing availability check
- Conversation keyword search
- Workflow CRUD tools
- MCP resource with full API reference documentation

### Changed

- Migrate project to Bun for improved performance
- Add CI for lint, typecheck, build, and test

[Unreleased]: https://github.com/Rentalot-ai/rentalot-mcp/compare/v0.4.0...HEAD
[0.4.0]: https://github.com/Rentalot-ai/rentalot-mcp/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/Rentalot-ai/rentalot-mcp/compare/v0.2.2...v0.3.0
[0.2.2]: https://github.com/Rentalot-ai/rentalot-mcp/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/Rentalot-ai/rentalot-mcp/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/Rentalot-ai/rentalot-mcp/compare/v0.1.0...v0.2.0
