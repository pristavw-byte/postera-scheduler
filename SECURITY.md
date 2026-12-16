# Security policy

## Scope

This repository contains public-facing product documentation only. The hosted Postera service is operated separately.

## Reporting a vulnerability

Please do not publish exploitable details, credentials, personal data or production URLs containing secrets in public issues. Report suspected security problems privately through the contact channel published on https://postera.su.

Include a concise description, impact and safe reproduction steps. Allow the maintainers reasonable time to investigate before public disclosure.

## Secret handling

Never commit:
- .env files or environment dumps;
- OAuth client secrets, API keys, bot tokens or access/refresh tokens;
- signing, encryption or SSH private keys;
- database files, backups, logs or customer exports;
- webhook signing secrets or production configuration.

This repository is documentation-only. Security statements about the hosted service should be verified against current public service documentation; this repository is not an audit or certification.

[executed on device: mail.postera.su (a3026019-8a7a-42cd-a214-dd77a522585c)]