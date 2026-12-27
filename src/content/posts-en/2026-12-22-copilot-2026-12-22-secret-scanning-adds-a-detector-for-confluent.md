---
title: "Secret scanning adds detectors for Confluent, CrowdStrike, GoDaddy, Anthropic and Baseten"
description: "Between December 22 and 26, 2026, GitHub secret scanning added new detectors for Confluent, CrowdStrike, GoDaddy, Anthropic, Baseten and more, and turned on push protection by default for several secret types."
pubDate: 2026-12-22
category: copilot
type: news
tags: [GitHub, Secret Scanning, Push Protection, Anthropic, Security]
source: https://blog.github.com/changelog/2026-12-22-secret-scanning-adds-a-detector-for-confluent/
draft: false
importance: low
---

GitHub published three secret scanning updates between December 22 and December 26, 2026. Each adds a small set of detectors; this article combines them.

## December 22: Confluent

- New detector for Confluent Cloud API secrets (`confluent_cloud_api_secret`).
- Push protection blocks commits containing this secret type by default, in repositories with secret scanning enabled, including free public repositories.

## December 23: CrowdStrike and GoDaddy

New detectors:

- CrowdStrike CIDs (`crowdstrike_cid`)
- CrowdStrike Falcon tokens (`crowdstrike_falcon`)
- GoDaddy personal access tokens (`godaddy_personal_access_token`)

With push protection enabled, these secret types are now blocked by default:

- Buildkite user access tokens (`buildkite_user_access_token`)
- Cloudflare access service tokens (`cloudflare_access_service_token`)
- Docker Swarm unlock keys (`docker_swarm_unlock_key`)
- Firebase Cloud Messaging server keys (`firebase_cloud_messaging_server_key`)
- Flickr API keys (`flickr_api_key`)
- GitLab pipeline trigger tokens (`gitlab_pipeline_trigger_token`)
- Siemens code tokens (`siemens_code_token`)

Source: [changelog, Dec 23](https://blog.github.com/changelog/2026-12-23-secret-scanning-adds-crowdstrike-and-godaddy-detectors/)

## December 26: Anthropic, Baseten and others

New detectors:

- Anthropic OAuth access tokens (`anthropic_oauth_access_token`)
- Anthropic OAuth client secrets (`anthropic_oauth_client_secret`)
- Anthropic OAuth refresh tokens (`anthropic_oauth_refresh_token`)
- Baseten API keys (`baseten_api_key`)
- LogicMonitor SCIM tokens (`logicmonitor_scim_token`)
- STONE PAGAMENTOS S.A. Transactional PRD API keys (`transactional_prd_api_key`)

Push protection blocks the three Anthropic OAuth secret types by default. When a Baseten API key is found in a public repository, GitHub reports it to Baseten through the secret scanning partnership program so it can be revoked or rotated.

Source: [changelog, Dec 26](https://blog.github.com/changelog/2026-12-26-secret-scanning-adds-anthropic-and-baseten-detectors/)

## Alert types and availability

"Partner" alerts notify the secret's issuer when a secret is found in a public repository, through the partnership program. "User" alerts notify you when a secret is found in your repository. The updates are free for public repositories and require GitHub Secret Protection for organization-owned private and internal repositories.
