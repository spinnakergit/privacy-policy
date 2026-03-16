# Privacy Policy

**Last updated:** March 16, 2026

## Overview

This privacy policy applies to applications developed by SpinnakerGit that integrate with third-party social media platforms (Pinterest, Facebook, Instagram, LinkedIn, etc.) through the Agent Zero plugin framework.

## Data Collection

Our applications collect only the minimum data necessary to provide the requested functionality:

- **Authentication credentials** (API tokens, OAuth tokens) — stored locally on your self-hosted Agent Zero instance, never transmitted to third parties beyond the respective platform APIs
- **Platform content** (posts, pins, messages) — accessed on-demand via platform APIs, cached temporarily in local memory only
- **Usage metadata** — basic operation counts for rate limiting purposes, stored locally

## Data Storage

- All data is stored **locally on your self-hosted instance**
- No data is transmitted to any server operated by us
- Credentials are stored with file-level permissions (mode 0600) and masked in API responses
- No analytics, tracking, or telemetry data is collected

## Data Sharing

We do not share, sell, or transmit any user data to third parties. All API calls go directly from your instance to the respective platform (Pinterest, Facebook, etc.).

## Data Retention

- Configuration data persists until you delete it from your instance
- Cached content is ephemeral and cleared on restart
- You can delete all data at any time by removing the plugin configuration

## Your Rights

Since all data is stored on your self-hosted instance, you have full control over your data at all times. You can view, modify, or delete any stored data directly.

## Contact

For questions about this privacy policy, please open an issue at [github.com/spinnakergit](https://github.com/spinnakergit).

## Changes

We may update this policy from time to time. Changes will be reflected in the "Last updated" date above.
