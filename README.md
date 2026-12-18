# Lensmor

Global B2B trade show intelligence for sales, marketing, and GTM teams in Google Antigravity.

## Overview

The **Lensmor** plugin connects Antigravity to Lensmor's trade show, exhibitor, company, and redacted contact intelligence platform. Discover relevant trade shows, analyze exhibitor lists and cross-event overlap, prioritize target accounts matching your ICP, map buying committees, draft tailored pre-show outreach, and export selected records to your connected destinations with explicit approval.

## Prerequisites

- A **Lensmor account** ([lensmor.com](https://www.lensmor.com/)).
- Sign in via OAuth when prompted the first time the `lensmor` MCP server connects.
- Available actions depend on your Lensmor workspace permissions, data coverage, and connected integrations. Any credit-consuming unlock requires an explicit quote and separate user confirmation in Lensmor.

## Installation

Install from this public GitHub repository with the Antigravity CLI:

```sh
agy plugin install https://github.com/LensmorOfficial/lensmor-antigravity-plugin
```

Complete the Lensmor OAuth sign-in when prompted. The plugin connects to the hosted Lensmor MCP service; no backend deployment or API key is required.

See [Antigravity plugin installation](https://antigravity.google/docs/plugins/) for other supported installation methods.

## What's Included

### MCP Server (`mcp_config.json`)
- **`lensmor`** (`https://platform.lensmor.com/mcp`): Remote Streamable HTTP MCP server with OAuth authentication.

### Skills (24)
- `annual-event-portfolio-planner`
- `competitor-exhibitor-footprint`
- `cross-event-audience-overlap-analyzer`
- `event-account-prioritizer`
- `event-attendee-list-finder`
- `event-audience-coverage-analyzer`
- `event-buying-committee-mapper`
- `event-fit-scorer`
- `event-outreach-personalizer`
- `event-prospect-list-enricher`
- `exhibitor-category-gap-analysis`
- `exhibitor-company-enricher`
- `exhibitor-list-extractor`
- `exhibitor-prospect-finder`
- `lookalike-event-prospect-finder`
- `manage-contact-actions`
- `multi-event-buying-signal-scorer`
- `pre-event-meeting-list-builder`
- `regional-event-prospect-finder`
- `research-events`
- `research-exhibitors`
- `research-people`
- `sponsor-prospect-finder`
- `target-contact-event-footprint`

## Example Prompts

- *"Find relevant trade shows and exhibitors for my target market."*
- *"Research a company and show redacted contact summaries."*
- *"Compare an event audience before I select prospects."*

## Support & Legal

- **Documentation & Support**: https://help.lensmor.com/en
- **Website**: https://www.lensmor.com/
- **Privacy Policy**: https://www.lensmor.com/privacy
- **Terms of Service**: https://www.lensmor.com/terms
