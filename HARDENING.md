<!-- markdownlint-disable -->

# Hardening Report: sudo-bot--action-pull-request-merge/v2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **sudo-bot--action-pull-request-merge/v2** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image uses a mutable tag rather than a SHA digest: `image: "docker://ghcr.io/sudo-bot/action-pull-request-merge:latest"`. Whoever controls that tag can change the image at any time. Pin it to a digest instead, e.g. ghcr.io/sudo-bot/action-pull-request-merge@sha256:<digest> # latest.

Locations:

- `action.yml:37`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://ghcr.io/sudo-bot/action-pull-request-merge:latest@sha256:5823f889428ed4db84e853000bd79ed23af0fb9b758d7b68457874b56a870597, keeping the docker:// scheme and the inline tag.

