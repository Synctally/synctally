# Synctally

**Free self-hosted local media outcomes intelligence for Plex and Seerr.**

Synctally connects requests, arrivals, recorded watching, device downloads and
later outcomes. It helps people running self-hosted media servers see what happened
next
without sending household media activity to the Synctally website.

> **Active private beta.** The app is free, registration is free, and any
> registered Member may apply. Applications are owner reviewed and access is not
> guaranteed.
> Public beta timing is TBC.

- [Explore Synctally](https://synctally.eu/)
- [Apply for the free private beta](https://synctally.eu/beta)
- [Join the community](https://synctally.eu/community)

![Synctally private beta overview](assets/synctally-social.png)

## See what happened next

**Ask -> Arrive -> Watch -> Download -> What happened next?**

Media server events usually live in separate tools. Synctally connects the
available local records while keeping confirmed facts, qualified interpretations
and unknowns visibly separate.

Current private-beta work includes:

- Following polling-only Seerr requests through approval and Plex availability.
- Showing live Plex playback, stream quality, bandwidth and server conversions.
- Distinguishing download queue intent from supported transfer completion
  evidence.
- Connecting later recorded plays with request and download context without
  claiming that one event caused another.
- Keeping source identity visible across multiple Plex profiles and Seerr
  connections.
- Running locally through Docker or Unraid with read-only media source access.

![Watching workspace with a paused Plex session](assets/synctally-watching.jpg)

## Current connections

- **Plex:** Current media server source for watching, availability, health and
  supported download evidence.
- **Seerr:** Optional polling-only request source, explicitly mapped to a
  registered Plex profile.

Synctally is designed for a broader self-hosted media-server category, but this
page lists only integrations that are currently implemented and publicly
disclosed.

## Self-hosted and local-first

The Synctally application runs on your own Docker or Unraid infrastructure.
Household media activity stays with the self-hosted application. The Synctally
website manages accounts, community participation and authorised beta access, but
it does not receive your Plex database, Plex logs, Seerr request records or
household viewing activity.

Source connections are read-only. Synctally keeps evidence boundaries visible and
does not claim that incomplete records prove an outcome.

- [Read the trust model](https://synctally.eu/trust)
- [Review privacy](https://synctally.eu/privacy)
- [Read the security policy](https://synctally.eu/security)

## Join the private beta

The current private beta is free and intended for approved Docker and Unraid
testers. Create a free registered account, submit an application, and wait for
owner review. Approved testers receive the current installation instructions and
registry access in the gated Tester workspace.

There is no public package or GitHub download at present.

- [Apply for the free private beta](https://synctally.eu/beta)
- [See the Docker and Unraid plan](https://synctally.eu/download)

## Help, feedback and security

- [Public community](https://synctally.eu/community) for discussion and
  questions.
- [Install Help](https://synctally.eu/community/install-help) for Docker and
  Unraid guidance.
- [Feature Ideas](https://synctally.eu/community/feature-requests) for public
  suggestions.
- [Tester workspace](https://synctally.eu/beta/community) for authorised
  private-beta findings.
- [Security reporting](https://synctally.eu/security) for private vulnerability
  disclosure.
- [Public roadmap](https://synctally.eu/roadmap) for current product states and
  decisions.

GitHub Issues in this repository are limited to errors in this public repository,
broken links and accessibility problems. Do not post private-beta findings,
security reports, tokens, logs, addresses or personal data in a public issue.

## Repository and licence

This repository contains public product information and selected public media. It
does not contain the Synctally application source.

Synctally is proprietary and not open source. The application is free to use under
the published [End User Licence Agreement](https://synctally.eu/eula). Website and
account use are governed by the [Terms of Service](https://synctally.eu/terms).

Plex, Seerr, Docker and Unraid are referenced only to describe compatibility.
Synctally is not endorsed by or affiliated with their respective owners.

Star this repository if you would like to follow Synctally's public progress.
