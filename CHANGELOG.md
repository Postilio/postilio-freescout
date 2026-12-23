# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[semantic versioning](https://semver.org/).

## [Unreleased]

## [0.1.3]

Tested with FreeScout 1.8.256.

### Fixed

- Postilio Dispatch - Inbound: when Postilio refuses to hand over a message, the fetch error now names its reason
  (`Postilio answered 403 insufficient_scope …`), so a key without `inbound:read` or used from a network it is not
  allowed from is found at once.

## [0.1.2]

### Fixed

- Postilio Dispatch - Inbound: a message without a `From` header, such as a bounce sent with an empty envelope sender,
  was refused (**From is empty**) and Postilio delivered it again for days. It now gets a sender: the envelope sender,
  else its `Return-Path`, else `mailer-daemon@` the sending host, named **Unknown sender**. Such a message carries
  `X-Postilio-From-Synthesized: 1`; a `From` without a usable address is kept as `X-Postilio-Original-From`.
- Postilio Dispatch - Inbound: a message FreeScout refuses for good, as it does when fetching by IMAP (an answer to an
  agent notification it cannot verify, an auto-reply to one, a reply from an inactive agent), is answered with `204`
  and logged, so Postilio stops retrying it. Replaying the delivery from Postilio tries it again.

## [0.1.1]

### Fixed

- Postilio Dispatch - Inbound: a mailbox that receives through Postilio showed as not configured on the dashboard
  (**Administrator has not configured mailbox connection settings yet**), with a warning on **Fetching Emails**. It now
  gets the incoming protocol **Postilio**: FreeScout counts it as connected, and `fetch-emails` skips it instead of
  trying IMAP. Turning Postilio inbound off restores the protocol the mailbox had. A migration moves the mailboxes that
  were turned on with 0.1.0.

## [0.1.0]

First version, tested with FreeScout 1.8.250.

### Added

- Postilio Dispatch - Send: per mailbox, send replies through the Postilio API (`POST /v1/emails`) with attachments,
  inline images, `In-Reply-To` and `References`, and an `Idempotency-Key` so a retry is never delivered twice. A refused
  or failed send shows as not sent in FreeScout and is retried, as with SMTP.
- Postilio Dispatch - Send: a webhook for Postilio's email events; a bounced, expired or suppressed reply shows as
  **Message not sent to customer** with Postilio's reason, and every event goes to the outgoing email log.
- Postilio Dispatch - Send: Postilio's `Message-ID` is kept on the reply, so the customer's answer lands in the right
  conversation.
- Postilio Dispatch - Inbound: a webhook for Postilio's inbound mail that imports each message as FreeScout's IMAP
  fetching does: conversation or reply, customer, attachments, threading on `Message-ID`, `In-Reply-To` and
  `References`.
- Postilio Dispatch - Inbound: every message is imported once, also when Postilio delivers it again or twice at once;
  the answer makes Postilio retry when FreeScout or the Postilio API was not available, so nothing is lost.
- Both: a settings page per mailbox (admins only) with the webhook URL to register; the API key and signing secret are
  stored encrypted. Webhooks are verified with the Standard Webhooks scheme, in constant time, with a five-minute window
  and secret rotation.
