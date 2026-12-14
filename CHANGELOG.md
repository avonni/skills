# Changelog

All notable changes to the Avonni skills are documented in this file. Versions follow the rules in [`CONTRIBUTING.md`](CONTRIBUTING.md#versioning).

## 1.1.3 - 2026-12-14

### avonni-experience-components 1.1.2

#### Fixed

-   Flows opened with Open Flow Dialog or Open Flow Panel didn't load on the published site when they weren't also on a page of the site. The plan and the summary now tell the user to add each flow to a page of the site, then publish.

## 1.1.2 - 2026-12-01

### avonni-architect 1.0.1

#### Fixed

-   Install command suggested for missing skills: `npx skills avonni/skills` failed with an unknown command error, replaced by `npx skills add avonni/skills`.

### avonni-dynamic-components 1.1.1

#### Fixed

-   Install command suggested when the avonni-architect skill is missing: `npx skills avonni/skills` failed with an unknown command error, replaced by `npx skills add avonni/skills`.

### avonni-experience-components 1.1.1

#### Fixed

-   Install command suggested when the avonni-architect skill is missing: `npx skills avonni/skills` failed with an unknown command error, replaced by `npx skills add avonni/skills`.

### avonni-flow-components 1.1.2

#### Fixed

-   Install command suggested when the avonni-architect skill is missing: `npx skills avonni/skills` failed with an unknown command error, replaced by `npx skills add avonni/skills`.

## 1.1.1 - 2026-11-17

### avonni-flow-components 1.1.1

#### Fixed

-   Malformed Chart query and variable data sources, rejected by Salesforce on deploy.
-   Malformed collection property names, with an extra `Serialized` suffix.

## 1.1.0 - 2026-11-09

### avonni-dynamic-components 1.1.0

#### Added

-   Variable types for date literals and date functions.
-   `DISTANCE()` and `FORMULA()` conditions in the filter example.

#### Fixed

-   Reading a component decodes `&apos;` and numeric entities such as `&#x27;`, which Salesforce writes for apostrophes. They were kept as text and saved back double-escaped.

### avonni-experience-components 1.1.0

#### Added

-   Distance filters, orders by distance and formula filters in queries.

### avonni-flow-components 1.1.0

#### Added

-   Orders by distance in queries.

## 1.0.0 - 2026-10-21

First release as a Claude Code and Codex plugin, and the baseline for the versioning rules. Earlier changes weren't versioned consistently, so they aren't listed.

Skill versions:

-   avonni-architect 1.0.0
-   avonni-dynamic-components 1.0.1
-   avonni-experience-components 1.0.0
-   avonni-flow-components 1.0.0
-   avonni-lwc-components 1.0.0
