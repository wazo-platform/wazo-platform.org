---
title: Upgrade notes
sidebar_position: 1
---

## 26.12 {#26-12}

- `wazo-webhookd` no longer delivers webhooks to non-public or stack addresses. To keep such
  subscriptions, list their hosts in the new `http_callback_allowed_hosts` option. See the
  [`wazo-webhookd` changelog](https://github.com/wazo-platform/wazo-webhookd/blob/master/CHANGELOG.md#2612).
- `wazo` directory sources no longer include sub-tenant users. To keep them, set
  `extra_search_params: {recurse: true}` on the source. See the
  [`wazo-dird` changelog](https://github.com/wazo-platform/wazo-dird/blob/master/CHANGELOG.md#2612).

## 26.11 {#26-11}

- The deprecated `subscribe_to_event_names` and `unsubscribe_from_event_names` methods of the
  `wazo-webhookd` bus consumer have been removed. Custom `wazo-webhookd` plugins must use
  `subscribe` and `unsubscribe` instead. See the
  [`wazo-webhookd` changelog](https://github.com/wazo-platform/wazo-webhookd/blob/master/CHANGELOG.md#2611).

## 26.10 {#26-10}

## 26.09 {#26-09}

- `wazo-upgrade` now installs the new version of `/etc/nginx/sites-available/wazo` instead of
  stopping on an interactive prompt when the file was modified locally. The previous file is kept as
  `/etc/nginx/sites-available/wazo.dpkg-old`, and custom TLS certificate paths (e.g. certbot) are
  restored automatically. Other local changes (e.g. a custom `server_name`, rate limiting or
  redirect blocks) are not restored: `wazo-check-conffiles` reports the file at the end of the
  upgrade, and these changes must be merged back manually.
- The `--http-worker` flag of `wazo-auth` (26.08) and the `rest_api.reuse_port` setting it required
  have been removed; if set in `/etc/wazo-auth/conf.d/`, the latter is now ignored. Extra processes
  are started with the `wazo-auth-worker@<port>` systemd units and declared in the nginx upstream,
  as described in the [performance documentation](/uc-doc/system/performance).
- Wazo services now reach `wazo-auth` through nginx (`http://localhost/api/auth`) instead of
  `localhost:9497`. Internal requests are logged in `/var/log/nginx/wazo-internal.access.log`, and
  nginx being on that path, the services can no longer authenticate each other while it is stopped.

## 26.08 {#26-08}

- The `-c` flag of `wazo-plugind-cli` is no longer needed and is deprecated. It will be removed in a
  future version.
- REST API worker threads of Wazo services now scale with demand: new `rest_api.min_threads` setting
  (threads kept ready at all times), and `rest_api.max_threads` is now a ceiling instead of a fixed
  thread count. Custom `max_threads` values are automatically renamed to `min_threads`, so tuned
  systems keep the same number of always-ready threads. See the
  [performance documentation](/uc-doc/system/performance) for details.
- CDRs now indicate when an unanswered call was redirected to a voicemail: `call_status` is reported
  as `voicemail` (instead of `unknown`), and `destination_details` carries a `voicemail` type with
  the voicemail's `id` and `name`. The other `destination_*` fields are unchanged (they still
  describe the dialed user). This applies to calls placed after the upgrade only; existing CDRs are
  not backfilled.

## 26.07 {#26-07}

- The `wazo-chatd` per-user identity endpoints (`/users/{user_uuid}/identities`) have been removed
  and replaced with a tenant-scoped `/identities` set. The `/users/me/identities` endpoint is
  unaffected.

## 26.06 {#26-06}

- Fixed a critical security issue in wazo-webhookd.

## 26.05 {#26-05}

- The `-c` flag of `wazo-agentd-cli` is no longer needed and is deprecated. It will be removed in a
  future version.
- When an agent logs in and has no previously logged in queues, the login flow now automatically
  logs the agent into all queues assigned to them, emitting the usual queue login bus events.
- When an agent logs off from their last remaining logged in queue, the agent now logs off entirely.

## 26.04 {#26-04}

Consult the
[26.04 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2026.04)
for more information.

## 26.03 {#26-03}

Consult the
[26.03 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2026.03)
for more information.

## 26.02 {#26-02}

- **Agent login/logoff behavior has changed.** Queue memberships are now persisted across agent
  login/logout cycles instead of being rebuilt from scratch. Logging in or logging off an agent
  (e.g. directly from a phone) will no longer reactivate queues. Agents logged out before the
  upgrade will have their queue associations cleared; they will need to manually re-activate their
  queues using the per-queue login/logoff API.

Consult the
[26.02 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2026.02)
for more information.

## 26.01 {#26-01}

Consult the
[26.01 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2026.01)
for more information.

## 25.17 {#25-17}

Consult the
[25.17 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2025.17)
for more information.

## 25.16 {#25-16}

Consult the
[25.16 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2025.16)
for more information.

## 25.15 {#25-15}

- **Debian has been upgraded from version 11 (Bullseye) to 12 (Bookworm).** Please see the following
  detailed upgrade notes for more information:

  - [Debian 12 (Bookworm) Upgrade Notes](/uc-doc/upgrade/upgrade_notes_details/25-15/bookworm)

- As part of the upgrade to Debian 12, many packages will be updated, notably this includes
  PostgreSQL from 13 to 15 and Python from 3.9 to 3.11, so be sure to check for compatibility and
  changes if there are any custom scripts or plugins.

Consult the
[25.15 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2025.15)
for more information.

## 25.14 {#25-14}

Consult the
[25.14 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2025.14)
for more information.

## 25.13 {#25-13}

Consult the
[25.13 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2025.13)
for more information.

## 25.12 {#25-12}

Consult the
[25.12 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2025.12)
for more information.

## 25.11 {#25-11}

Consult the
[25.11 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2025.11)
for more information.

## 25.10 {#25-10}

Consult the
[25.10 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2025.10)
for more information.

## 25.09 {#25-09}

Consult the
[25.09 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2025.09)
for more information.

## 25.08 {#25-08}

- The value of the `ignore_forward` option of ring groups (not exposed before 25.08 and not
  effective before 25.04) is migrated (switched) from the previous default of `1` (true) to the new
  default of `0` (false) to preserve pre-25.04 behavior; this option may be changed per ring group
  through the new `ignore_forward` field in the `/groups` wazo-confd API; see API reference and ring
  group documentation for more information on this option.

Consult the
[25.08 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2025.08)
for more information.

## 25.07 {#25-07}

- A new feature has been added in the API: blocklisting incoming calls. See
  [the documentation](/uc-doc/administration/blocklist) for more details. In order for this feature
  to work correctly, the tenant country must be set in the
  [Localization API](/documentation/api/configuration.html#tag/localization/operation/update_localization).

Consult the
[25.07 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2025.07)
for more information.

## 25.06 {#25-06}

Consult the
[25.06 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2025.06)
for more information.

## 25.05 {#25-05}

Consult the
[25.05 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2025.05)
for more information.

## 25.04 {#25-04}

Consult the
[25.04 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2025.04)
for more information.

## 25.03 {#25-03}

- The configuration section names in the confbridge configuration file have been changed to use the
  prefix `wazo_` instead of `xivo_`. If you manually modified these configuration sections in
  `/etc/asterisk/confbridge.d/*.conf` you MUST use the new names.
- The following channel variables have been renamed. If you used them in a subroutine you MUST use
  the new name to maintain a working dialplan in the future. The old names have been kept for
  retrocompatibility, so your dialplan should keep working for the moment. Deprecation messages will
  appear in the Asterisk CLI if you try to modify those variables. Support for the old variables may
  be removed in any later release.

  - `XIVO_CID_REWRITTEN` -> `WAZO_CID_REWRITTEN`
  - `XIVO_GROUPTIMEOUT` -> `WAZO_GROUPTIMEOUT`
  - `XIVO_HANGUPRINGTIME` -> `WAZO_HANGUPRINGTIME`
  - `XIVO_MAILBOX` -> `WAZO_MAILBOX`
  - `XIVO_MAILBOX_CONTEXT` -> `WAZO_MAILBOX_CONTEXT`
  - `XIVO_MAILBOX_LANGUAGE` -> `WAZO_MAILBOX_LANGUAGE`
  - `XIVO_MAILBOX_OPTIONS` -> `WAZO_MAILBOX_OPTIONS`
  - `XIVO_REAL_CONTEXT` -> `WAZO_REAL_CONTEXT`
  - `XIVO_REAL_NUMBER` -> `WAZO_REAL_NUMBER`
  - `XIVO_USEREMAIL` -> `WAZO_USEREMAIL`

- The global dialplan variables in `/etc/xivo/asterisk/xivo_globals.conf` have been renamed from
  `XIVO_FWD_` to `WAZO_FWD_`.

Consult the
[25.03 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2025.03)
for more information.

## 25.02 {#25-02}

- The required ACL suffix for the `wazo-auth` service has been updated to align with the
  [Wazo Standard](/uc-doc/api_sdk/rest_api/acl/#syntax). The new suffix is `.update`, replacing the
  previous `.edit` suffix. While the old suffix remains functional, it is now deprecated. Policies
  stored in the database have been migrated automatically, but any custom configuration files will
  need to be updated manually.
- Ring groups and Queues now have the `dtmf_record_toggle_enabled` option. If a call reaches a group
  or a queue and the callee uses `*3` to start or stop the recording, the group or queue setting
  will be checked instead of the user's configuration option. All existing groups and queues now
  have the recording option enabled to avoid breaking existing installations using `*3` for queued
  calls. If this is not desired you should disable this new option on you group or queue. This
  change impacts the callee's ability to do `*3` only, not the caller.

Consult the
[25.02 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2025.02)
for more information.

## 25.01 {#25-01}

- The embedded API documentation (`https://<wazo-ip>/api`) has been removed. You can access the same
  documentation via the [API Console](https://wazo-platform.org/documentation) on the Wazo platform
  website, using your `<wazo-ip>` for local API access.

Consult the
[25.01 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2025.01)
for more information.

## 24.17 {#24-17}

Consult the
[24.17 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2024.17)
for more information.

## 24.16 {#24-16}

Consult the
[24.16 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2024.16)
for more information.

## 24.15 {#24-15}

Consult the
[24.15 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2024.15)
for more information.

## 24.14 {#24-14}

- The `xivo-fix-paths-rights` upgrade script has been removed from the `pre-start.d` script
  collection. The core of the changes that this script does has been included in the asterisk
  packaging. If you have any issues with file permissions, it is still possible to run it manually
  by executing `xivo-fix-paths-rights`.

Consult the
[24.14 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2024.14)
for more information.

## 24.13 {#24-13}

Consult the
[24.13 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2024.13)
for more information.

## 24.12 {#24-12}

Consult the
[24.12 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2024.12)
for more information.

## 24.11 {#24-11}

- Wazo services logs are no longer captured by `rsyslog` and written in `/var/log/daemon.log` and
  `/var/log/syslog`.

Consult the
[24.11 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2024.11)
for more information.

## 24.10 {#24-10}

- The default authentication method has been changed from `default` to `native` for `external_api`
  users. If you relied on an `external_api` user using `saml` or `ldap` authentication you will need
  to update that user's authentication method to the desired value.
- The Calls API is now tenant-aware for read operations. API calls from the root tenant now require
  the `recurse` argument.

Consult the
[24.10 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2024.10)
for more information.

## 24.09 {#24-09}

- New restriction in place which prevents a user from creating too many tokens simultaneously. By
  default, the limit is set to 100, but can be modified in wazo-auth configuration files. If a user
  tries to create more than the allowed limit, an error will be returned.

Consult the
[24.09 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2024.09)
for more information.

## 24.08 {#24-08}

- Users and tenants now have `authentication_method` and `default_authentication_method` fields.
  Tenants using LDAP authentication MUST set their administrative user accounts to use
  `authentication_method: native` and set their tenant to use `default_authentication_method: ldap`.
- Calls will be hung up automatically after 10 hours.

Consult the
[24.08 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2024.08)
for more information.

## 24.07 {#24-07}

- `wazo-webhookd` now supports Firebase Cloud Messaging v1 API. The current mobile notifications
  configuration using FCM must be migrated to the new credentials before June 2024, using the
  `fcm_service_account_info` field of `wazo-auth` `/0.1/external/mobile/config`. The contents of
  this field must be the contents of the JSON file provided by Google in their
  [migration documentation](https://firebase.google.com/docs/cloud-messaging/migrate-v1#provide-credentials-manually).
  Please note that the `fcm_sender_id` field is still necessary, only `fcm_api_key` is deprecated.

Consult the
[24.07 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2024.07)
for more information.

## 24.06 {#24-06}

Consult the
[24.06 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2024.06)
for more information.

## 24.05 {#24-05}

- Asterisk version has been updated:

  - [Asterisk 20 to 21 Upgrade Notes](/uc-doc/upgrade/upgrade_notes_details/24-05/asterisk_21)

Consult the
[24.05 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2024.05)
for more information.

## 24.04 {#24-04}

Consult the
[24.04 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2024.04)
for more information.

## 24.03 {#24-03}

Consult the
[24.03 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%20%3D%20WAZO%20AND%20fixVersion%20%3D%2024.03)
for more information.

## 24.02 {#24-02}

- `xivo-bus` has been renamed to `wazo-bus`. We've added a compatibility layer to avoid breaking
  custom development depending on `xivo-bus`. We recommend to upgrade to `wazo-bus` as soon as
  possible since `xivo-bus` will be removed completely in a future version.

- The global parking lot with default extension 700 has been removed. If you need the parking lot
  feature, you need to create one first.
- Any leftover function key to parking lots remaining from 18.03 have been deleted, since they were
  unusable in the later versions.

- Python module for provisioning plugins has been renamed from `provd` to `wazo_provd`. For any
  custom provisioning plugin development, we recommend to upgrade to `wazo_provd` as soon as
  possible since `provd` name will be removed completely in a future version.

- The following channel variables have been renamed. If you used them in a subroutine you MUST use
  the new name to maintain a working dialplan in the future. The old names have been kept for
  retrocompatibility, so your dialplan should keep working for the moment. Deprecation messages will
  appear in the Asterisk CLI if you try to modify those variables. Support for the old variables may
  be removed in any later release.

  - `XIVO_CALLOPTIONS` -> `WAZO_CALLOPTIONS`
  - `XIVO_CALLORIGIN` -> `WAZO_CALLORIGIN`
  - `XIVO_DSTID` -> `WAZO_DSTID`
  - `XIVO_DSTNUM` -> `WAZO_DSTNUM`
  - `XIVO_DST_EXTEN_ID` -> `WAZO_DST_EXTEN_ID`
  - `XIVO_INTERFACE` -> `WAZO_INTERFACE`
  - `XIVO_GROUPNAME` -> `WAZO_GROUPNAME`
  - `XIVO_GROUPOPTIONS` -> `WAZO_GROUPOPTIONS`
  - `XIVO_PICKEDUP` -> `WAZO_PICKEDUP`
  - `XIVO_QUEUENAME` -> `WAZO_QUEUENAME`
  - `XIVO_QUEUEOPTIONS` -> `WAZO_QUEUEOPTIONS`
  - `XIVO_RINGSECONDS` -> `WAZO_RINGSECONDS`
  - `XIVO_MOBILEPHONENUMBER` -> `WAZO_MOBILEPHONENUMBER`
  - `XIVO_SRCNUM` -> `WAZO_SRCNUM`
  - `XIVO_FROMGROUP` -> `WAZO_FROMGROUP`
  - `XIVO_FROMQUEUE` -> `WAZO_FROMQUEUE`
  - `XIVO_ENABLEDND` -> `WAZO_ENABLEDND`
  - `XIVO_ENABLEUNC` -> `WAZO_ENABLEUNC`

- The following dialplan context have been renamed. If you used them in your dialplan you MUST use
  the new name. The old names have been kept for retrocompatibility, so your dialplan should keep
  working for the moment. Deprecation messages will appear in the Asterisk CLI until all usage of
  these contexts have been removed. Support for the old contexts may be removed in any later
  release.

  - `xivo-verbose` -> `wazo-verbose`
  - `xivo-subroutine` -> `wazo-subroutine`
  - `xivo-global-subroutine` -> `wazo-global-subroutine`
  - `xivo-fwd-subroutine` -> `wazo-fwd-subroutine`

- The following global variables have been renamed. The new names MUST be used. If you used them in
  your dialplan you MUST use the new name to maintain a working dialplan in the future. The old
  names have been kept for retrocompatibility, so your dialplan should keep working for the moment.
  Support for the old variables may be removed in any later release.

  - `XIVO_AGID_IP` -> `WAZO_AGID_IP`
  - `XIVO_USERID` -> `WAZO_USERID`
  - `XIVO_USERUUID` -> `WAZO_USERUUID`

- If you modified the `*3` feature extension to toggle call recording, you MUST manually update you
  extension definition to use the `WAZO_AGID_IP` variable instead of `XIVO_AGID_IP`.

Consult the
[24.02 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D24.02)
for more information.

## 24.01 {#24-01}

- `xivo-certs` has been renamed to `wazo-certs`. You may need to update custom configuration to
  point to the new path `/usr/share/wazo-certs/server.{key,cert}`.
- `xivo-sync` has been renamed to `wazo-sync`. You must use the new name when configuring high
  availability.

Consult the
[24.01 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D24.01)
for more information.

## 23.17 {#23-17}

Consult the
[23.17 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D23.17)
for more information.

## 23.16 {#23-16}

- wazo-provd is now proxied by NGINX service. Since it should not be impactful, you may want to be
  careful if you have a custom setup.

- The following wazo-provd configuration options have been renamed:

  - `ip` / `external_ip` --> `advertised_host`
  - `http_port` --> `advertised_http_port`
  - `base_external_url` --> `advertised_http_url`
  - `num_http_proxies` --> `http_proxied_trusted_proxies_count`

Consult the
[23.16 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D23.16)
for more information.

## 23.15 {#23-15}

Consult the
[23.15 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D23.15)
for more information.

## 23.14 {#23-14}

- Directory sources of type `phonebook` that are configured to an invalid phonebook will be deleted.

Consult the
[23.14 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D23.14)
for more information.

## 23.13 {#23-13}

- `wazo-provd` now listens on TCP port 18667 locally and is exposed on TCP port 8667 through
  `nginx`. If you are using any other port than TCP 8667 for provisioning, you may need to change
  the configuration of `wazo-provd` or `nginx`.

Consult the
[23.13 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D23.13)
for more information.

## 23.12 {#23-12}

Consult the
[23.12 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D23.12)
for more information.

## 23.11 {#23-11}

- The existing phonebook API from wazo-dird (using `/tenant/<tenant_name>/phonebook` as base url and
  `<phonebook_id>` as resource identifier) is being deprecated in favour of new API (using
  `/phonebooks` as base url) and will be removed in a future release.

- Added required field `phonebook_uuid` to phonebook source resource (`/backend/phonebook/sources`).
  This attribute should point to a valid existing phonebook. Existing phonebook sources created
  without this attribute may be deleted by a database migration in a future release.

Consult the
[23.11 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D23.11)
for more information.

## 23.10 {#23-10}

Consult the
[23.10 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D23.10)
for more information.

## 23.09 {#23-09}

Consult the
[23.09 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D23.09)
for more information.

## 23.08 {#23-08}

- Music on hold files are now validated to avoid issues with asterisk. The validation occurs only if
  the music class is of mode `files`. The validation ensures that only WAV files in mono, 8kHz/16kHz
  sample rate and a bit depth of no more than 16 bits can be uploaded. The invalid files are going
  to be migrated to the `/var/lib/asterisk/moh/.invalid` directory and removed from the MOH class.

Consult the
[23.08 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D23.08)
for more information.

## 23.07 {#23-07}

Consult the
[23.07 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D23.07)
for more information.

## 23.06 {#23-06}

- **Debian has been upgraded from version 10 (Buster) to 11 (Bullseye).** Please see the following
  detailed upgrade notes for more information:

  - [Debian 11 (Bullseye) Upgrade Notes](/uc-doc/upgrade/upgrade_notes_details/23-06/bullseye)

- As part of the upgrade to Debian 11, many packages will be updated, notably this includes
  PostgreSQL from 11 to 13 and Python from 3.7 to 3.9, so be sure to check for compatibility and
  changes if there are any custom scripts or plugins.
- The `i386` (32 bit) architecture (deprecated since 20.16) has been dropped from our mirror.

Consult the
[23.06 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D23.06)
for more information.

## 23.05 {#23-05}

Consult the
[23.05 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D23.05)
for more information.

## 23.04 {#23-04}

- Asterisk version has been updated:

  - [Asterisk 19 to 20 Upgrade Notes](/uc-doc/upgrade/upgrade_notes_details/23-04/asterisk_20)

Consult the
[23.04 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D23.04)
for more information.

## 23.03 {#23-03}

Consult the
[23.03 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D23.03)
for more information.

## 23.02 {#23-02}

- This version introduces the removal of various deprecated classes in the bus library:

  - `Marshaller`, `PublishingQueue`, `FailFastPublisher`, `LongLivedPublisher`, `BaseEvent`,
    `ResourceConfigEvent` and `ArbitraryEvent` have been removed

  If you have custom scripts still relying on `ArbitraryEvent`, you should update your code to use
  either `ServiceEvent`, `TenantEvent` or `UserEvent` instead. For more details and examples, please
  see our [blog article about Wazo Platform events](/blog/new-events-documentation).

- `dahdi-linux-modules` is not supported anymore. Any custom installation using wazo packages must
  be removed manually:

  - Remove `/etc/wazo-confgend/conf.d/chan_dahdi.yml`
  - Remove `chan_dahdi.so` from `/etc/asterisk/modules.conf`
  - `apt purge wazo-asterisk-extra-modules`
  - Remove `/usr/share/wazo-upgrade/pre-start.d/upgrade-dahdi-linux-modules.sh`

- `wazo-auth` usernames and e-mail addresses are now case insensitive. If any duplicate is found
  during the upgrade, they will be prefixed by `duplicateXX`, where `XX` is the occurrence number.

Consult the
[23.02 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D23.02)
for more information.

## 23.01 {#23-01}

- All Wazo clients are now only compatible with Python 3 (the version included in the current
  distro). So, if you have any custom python scripts written in Python 2, you must upgrade them to
  Python 3. The Python 3 version of most wazo packages are suffixed with `-python3`and can be
  installed with `apt`. eg. `apt install wazo-provd-client-python3`

- All Wazo components are now only compatible with Python 3 (the version included in the current
  distro) and only no longer provide any Python 2 builds. If you have any custom scripts or
  libraries that extend wazo components, and they are written in Python 2, you may need to update
  them. For wazo libraries that had separate packages for Python 2 and 3 you may need to install the
  Python 3 version. They are usually suffixed by `-python3`.

- Support for the `b` `Dial` option in the XIVO_CALLOPTIONS in subroutine has been deprecated since
  21.01 in favor of `wazo-add-pre-dial-hook`. Automatic conversion of the `b` option to the new
  pre-dial-hook system is now removed, and any remaining legacy configurations will now need to be
  updated accordingly. See [pre-dial handlers](/uc-doc/api_sdk/subroutine) and
  [21.01 release notes](.#21.01) for more details.

- Bus configuration changes for all services (excluding wazo-auth). If you use custom configuration,
  you might have to review these settings

  - key `exchange_name` now defaults to `wazo-headers` instead of `xivo`
  - key `exchange_type` has been removed (recent versions have migrated to headers routing and is no
    longer configurable)

Consult the
[23.01 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D23.01)
for more information.

## 22.17 {#22-17}

- A new database index is being added on call logs. This operation can be time-consuming on systems
  with many existing call logs.

  For systems with millions of existing call logs, the index can be created manually while the
  system is running to avoid downtime using the following command:
  `sudo -u postgres psql asterisk -c "create index if not exists call_logd_call_log_participant__idx__call_log_id on call_logd_call_log_participant (call_log_id)"`

- `consul` has been removed from wazo dependency by default. If you rely on this component, make
  sure to follow steps before upgrade:

  - Mark this package as manually installed: `apt-mark manual consul`
  - Enable service discovery for each service. An example can be found in `config.yml` of the
    service

Consult the
[22.17 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D22.17)
for more information.

## 22.16 {#22-16}

- `wazo-provd` now uses Python 3. The latest version of all plugins have been updated to use Python
  3 as well. The default plugin repository has been changed from
  `https://provd.wazo.community/plugins/1/stable` (python 2) to
  `https://provd.wazo.community/plugins/2/stable` (python 3). This change should be automatic, but
  if you are using a custom URL it will need to be updated to one containing Python 3 compatible
  plugins. If you happen to have devices using a plugin that is no longer provided by us, it will
  not be possible to use it anymore without manual intervention. See the
  [detailed upgrade notes](/uc-doc/upgrade/upgrade_notes_details/22-16/provd_plugins_python3) for
  more information.

- There is a behaviour change to the room API from `wazo-chatd`. There can only be one room for the
  same participants. For example, Bob and Alice can only have one chat room with each other. To
  leave time to migrate, creating another room will return the same room instead of raising a 409
  error. However, this behaviour will change in the future.

  - **Important**: To implement this change with existing chat rooms, all rooms with the same set of
    users have been merged together.

- `xivo-berofos` CLI and `bntools` package have been removed and are not supported anymore

Consult the
[22.16 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D22.16)
for more information.

## 22.15 {#22-15}

- The SIP template `webrtc_video` was merged into the SIP template `webrtc`. If you modified the
  template `webrtc_video` prior to the migration to 22.15, the `webrtc_video` template has been left
  in place, though all references from other templates will be moved to `webrtc` instead. You will
  have to either move your SIP template custom config to `webrtc` or restore the references from
  other SIP templates.

Consult the
[22.15 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D22.15)
for more information.

## 22.14 {#22-14}

Consult the
[22.14 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D22.14)
for more information.

## 22.13 {#22-13}

Consult the
[22.13 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D22.13)
for more information.

## 22.12 {#22-12}

Consult the
[22.12 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D22.12)
for more information.

## 22.11 {#22-11}

Consult the
[22.11 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D22.11)
for more information.

## 22.10 {#22-10}

- Asterisk version has been updated:
  - [Asterisk 18 to 19 Upgrade Notes](/uc-doc/upgrade/upgrade_notes_details/22-10/asterisk_19)
- Backup directory has been moved from `/var/backups/xivo` to `/var/backups/wazo`
- `xivo-backup` script has been renamed to `wazo-backup`. `xivo-backup` is now deprecated and will
  be removed in future version.
- Admin users of a tenant are now part of an admin group (one group per tenant). The admin
  permissions policy has been moved to the new admin group, instead of each individual admin user.
  New admin users are expected to be placed into this group.

Consult the
[22.10 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D22.10)
for more information.

## 22.09 {#22-09}

- Webhooks are now tenant-aware

  - Webhooks defined in a tenant will only trigger on events originating from within that tenant.
  - Webhooks defined in the master tenant will trigger on events from all tenants.

- All HTTP URLs on port 80 have been redirected to HTTPS on port 443, including the following URLs:

  - GET http://wazo.example.com/
  - GET http://wazo.example.com/api

  This does not impact HTTP requests made by physical phones, using ports 8667 for provisioning and
  9498 for directories and some phone key features.

Consult the
[22.09 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D22.09)
for more information.

## 22.08 {#22-08}

Consult the
[22.08 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D22.08)
for more information.

## 22.07 {#22-07}

- Port 5040 from asterisk is now disabled by default. If custom development need it, add
  configuration file:

  - Example: `/etc/asterisk/http.d/50-custom.conf`

  ```ini
  [general](+)
  tlsenable=yes
  tlsbindaddr=127.0.0.1:5040
  tlscertfile=/usr/share/xivo-certs/server.crt
  tlsprivatekey=/usr/share/xivo-certs/server.key
  ```

Consult the
[22.07 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D22.07)
for more information.

## 22.06 {#22-06}

Consult the
[22.06 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D22.06)
for more information.

## 22.05 {#22-05}

Consult the
[22.05 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D22.05)
for more information.

## 22.04 {#22-04}

Consult the
[22.04 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D22.04)
for more information.

## 22.03 {#22-03}

Consult the
[22.03 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D22.03)
for more information.

## 22.02 {#22-02}

Consult the
[22.02 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D22.02)
for more information.

## 22.01 {#22-01}

Consult the
[22.01 Tickets](https://wazo-dev.atlassian.net/issues/?jql=project%3DWAZO%20AND%20fixVersion%3D22.01)
for more information.

## Archives

See our [old upgrade notes](/uc-doc/upgrade/archives/upgrade_notes)
