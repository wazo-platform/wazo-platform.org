---
title: Wazo Platform 26.12 Released
date: 2026-12-14T10:00:00
authors: wazoplatform
category: Wazo Platform
tags: [wazo-platform, development]
slug: release-review-2612
status: published
---

Hello Wazo Platform community!

Here is a short review of the Wazo Platform 26.12 release.

## Security

- **wazo-webhookd**: callbacks to non-public hosts are now refused for every
  subscription. Operators can allow specific local networks in the
  configuration
- **wazo-confd**: association endpoints are limited to the caller's tenants, and
  config generation sanitizes its input
- **wazo-sysconfd**: HA configuration input is now sanitized

## Bug Fixes

- **call recording**: the transferred leg is now recorded after an attended
  transfer, whether to a user or to a call group
- **call recording**: recordings no longer sound frequency-shifted when the call
  is bridged to legs with different sample rates (e.g. G722, then opus)
- **wazo-calld**: events keep being processed during `res_pjsip` reloads

## Performance

- **wazo-calld**: mobile pushes and PSTN fallback no longer query wazo-confd on
  every push. wazo-agid now sends the user's data in the push event
- **wazo-dird**: directory lookups and contact listings for the `wazo` source
  are answered from a cache of users, so far fewer requests reach wazo-confd
- **wazo-confd**: `GET /lines` uses less memory
- **wazo-chatd**: listing a user's rooms no longer reads every room membership

See you at the next release review!

## Resources

- [Install Wazo Platform](/use-cases)
- [Upgrade Wazo and Wazo Platform](/uc-doc/upgrade/). Be sure to read the
  [breaking changes](/uc-doc/upgrade/upgrade_notes#26-12)

<!-- truncate -->

Sources:

- [Upgrade notes](/uc-doc/upgrade/upgrade_notes#26-12)

## Discussion

Comments or questions in
[this forum post](https://wazo-platform.discourse.group/t/blog-wazo-platform-26-12-released).
