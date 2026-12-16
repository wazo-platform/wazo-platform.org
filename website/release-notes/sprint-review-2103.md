---
title: Wazo Platform 21.03 Released
date: 2021-03-08 16:00
authors: wazoplatform
category: Wazo Platform
tags: [wazo-platform, development]
slug: release-review-2103
status: published
---

Hello Wazo Platform community!

Here is a short review of the Wazo Platform 21.03 release.

## New features in this release

- **Call Recording**: it is now possible to record calls that are coming from and going to a queue or a group.
- **Call Recording**: API to delete multiple recordings, useful to purge recordings automatically.

## Technical features

- **Asterisk**: Asterisk has been upgraded to 18.2.2. See the [Asterisk release announcement](https://www.asterisk.org/asterisk-news/asterisk-16-16-2-17-9-3-18-2-2-and-16-8-cert7-now-available-security/)
- **Database**: call-logs have been moved to their own database, to facilitate usage of distributed architecture.

## Ongoing features

- **Call Recording**: we are working to improve the Wazo Platform API to easily get call recordings.

For more details about the aforementioned topics, please see the roadmap linked below.

See you at the next sprint review!

<!-- truncate -->

## Resources

- [Install Wazo Platform](https://wazo-platform.org/use-cases)
- [Upgrade Wazo and Wazo Platform](/uc-doc/upgrade/). Be sure to read the [breaking changes](/uc-doc/upgrade/archives/upgrade_notes#21-03)

Sources:

- [Upgrade notes](/uc-doc/upgrade/archives/upgrade_notes#21-03)
- [Wazo Platform 21.03 Changelog](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D21.03)

## Discussion

Comments or questions in [this forum post](https://wazo-platform.discourse.group/t/blog-wazo-platform-21-03-released).
