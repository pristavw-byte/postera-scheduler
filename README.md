# Postera — social media publishing and cross-posting

[Postera.su](https://postera.su) is a web service for planning, automating and cross-posting publications across connected social media accounts.

**Website:** https://postera.su  
**Language:** Russian (service interface and primary documentation)

## What the service is for

Postera helps creators, channel owners and teams reduce repetitive publishing work:

- plan and schedule posts;
- distribute content between connected social accounts;
- import content from RSS feeds;
- adapt publication text before sending it to a destination;
- monitor publication status and delivery history.

Available destinations and features depend on the connected platform, its API permissions and the user's account type. See [the integration overview](docs/integrations.md).

## How it works

1. A user creates a Postera account and a project.
2. The user connects supported social accounts or adds RSS sources.
3. The user configures a publication schedule or cross-posting route.
4. Postera processes the content and sends it to the selected destination.
5. The user can review delivery status in the service.

## Security and privacy

This public repository contains product documentation and illustrative material only. It does not contain the Postera production application, credentials, customer data, database snapshots, deployment configuration or internal administration tools.

Never publish access tokens, OAuth client secrets, bot tokens, webhook secrets, private keys, production environment files, database exports or personal data.

Read [SECURITY.md](SECURITY.md) before reporting a vulnerability.

## Links

- Product: https://postera.su
- Public documentation (GitHub Pages): https://pristavw-byte.github.io/postera-scheduler/
- Help and documentation: https://postera.su/help
- Security policy: [SECURITY.md](SECURITY.md)

## Repository scope

This repository is a public product-information and developer-orientation project. It is not the source distribution of the hosted Postera service and does not provide a self-hostable copy of the production platform.

The Postera name and hosted service remain the property of their respective owner. No open-source license is granted by this repository unless a separate LICENSE file is added.

[executed on device: mail.postera.su (a3026019-8a7a-42cd-a214-dd77a522585c)]