# Changelog

## 0.78.1

- Add optional `topic_id` to mailbox compose and thread message reply requests.

## 0.78.0

- Sending a WhatsApp interactive message now offers the `call_permission_request` and `voice_call` types, to ask a contact for permission to call them or to send a button that calls your number.

## 0.77.0

- Add optional `topic_id` support on email sends, SMTP configs, and preferences, plus `email.topic_unsubscribed`, `email.topic.created`, `email.topic.updated`, `email.topic.archived`, and `email.topic.restored` events on the webhook trigger.

## 0.76.2

- Add `is_prefetched` to the `email.opened` webhook event so you can filter known automated pixel fetches without calling the events API. The field is `true` for automated loads such as Apple Mail Privacy Protection or Gmail pre-display prefetching, `false` when not identified as automated (including standard Gmail image-proxy opens), and `null` when unclassified. `false` does not prove a person opened the message, and events recorded before the field existed omit it on retry or replay.

## 0.76.1

- Voice leg responses now report `dialer_attempt_invalid` in `rejection_reason` when the dialer attempt is invalid and `dialer_outside_window` when local calling hours prevent the call.

## 0.76.0

- Add `topic_unsubscribed` and `topic_not_subscribed` as email `rejection_reason` values on email events, email recipients, and `email.rejected` webhook events.
- The Voice Get Leg and List Legs operations return `suppressed` in `rejection_reason` when an outbound call is refused because the number must not be called.

## 0.75.1

- Clarify that an activated eSIM can have an unknown service end when its supplier lifetime is unspecified.

## 0.75.0

- Tag-statistics operations report HTTP 422 error messages and remediation text when a requested tag-value period has incomplete coverage.

## 0.74.1

- Verify operation help now distinguishes passcode checks from Flash Call checks.

## 0.74.0

- Expose eSIM balance check time and confirmed unavailability separately from the last measurement.
- Documents the contacts quota refusal E10034.

## 0.73.0

- Add the `amb.invitation.sent`, `amb.invitation.send_failed`, `amb.invitation.rejected`, `amb.invitation.accepted`, and `amb.invitation.declined` webhook event types to the Bird trigger node.
- **Breaking:** Adding a Competitive Insights watched brand through the generic API call action (**Make an API call** in Make, an HTTP Request node using the Bird credential in n8n) now starts a recurring charge, monthly by default, to your organization's wallet for each brand your plan does not include, and returns 402 when the wallet cannot pay the first billing period. Bird periodically buys back eligible paused brands in any of your organization's workspaces once the wallet can pay, so check the paused brands list in the dashboard and remove the ones you no longer want before topping up and retrying, and review scenarios and workflows that add brands.
- **Breaking:** Competitive Insights report reads through the generic API call action (**Make an API call** in Make, an HTTP Request node using the Bird credential in n8n) are now charged to your organization's wallet once a watched brand's monthly included requests are used, and return 402 when the wallet cannot pay; repeating the same request from the same workspace within 24 hours of a paid answer, while its watched brands are unchanged, returns that answer for free unless it sets `refresh`. Review scenarios and workflows that poll these reports.
- **Breaking:** Removing an active Competitive Insights watched brand, including one your plan includes, through the generic API call action (**Make an API call** in Make, an HTTP Request node using the Bird credential in n8n) now keeps it, still counting toward your organization's watched-brand limit, until its current billing period ends, so adding a different brand straight after can fail with the brand-limit error; a paused brand, or one you started watching before watched brands were paid, is still removed at once.
- Recognize the Competitive Insights spend-cap error (E24007) by its code when classifying API errors.
- The Competitive Insights brand-limit error (E10017) now explains which watched brands count toward the limit and when a removed or paused brand frees its slot.

## 0.72.1

- The Bird Trigger's `email.rejected` event now says the API stopped sending the email, and no longer lists content as a cause.

## 0.72.0

- Add the `amb.payment.updated` webhook event type for Apple Pay requests in Apple Messages conversations. Each event has the payment's new status and version, so you can learn whether the customer paid.
- Update the Bird node description to reflect all supported channels and resources, and clarify the Bird API credential help and 403 error text.

## 0.71.0

- Add the `voice_call.transcript_completed` webhook event for settled call transcripts.

## 0.70.0

- Add the `engagement` filter to listing email messages, to return only messages where a recipient opened, clicked, or unsubscribed.

## 0.69.1

- Regenerated API types include the Click-to-WhatsApp `referral` on WhatsApp messages and events. No operation changes.

## 0.69.0

- Add `no_route_cause` to voice legs when Bird can confirm why a call returned `no_route_found`.
- The available-number capability filter now suggests MMS alongside SMS and Voice.

## 0.68.0

- Add an Include Receiving option to Share DNS Records, which adds the domain's MX records to the email while receiving is enabled.

## 0.67.0

- Add `broadcast_id` to each event the list events operation for an email message returns, so you can attribute opens and clicks to their broadcast. It is null for a send outside a broadcast.

## 0.66.0

- The Send WhatsApp message operation takes a File ID for an image, video, audio, sticker or document, in place of a URL: the ID of a file uploaded to Bird from the same sending number.

## 0.65.0

- Add `insufficient_quality_or_bid` as a WhatsApp message `last_error.code` (`error.code` on its events), reported instead of `undeliverable`. WhatsApp reports it when it did not deliver a marketing message because of the template's quality or, for a template with a maximum price, its bid.
- The Update a voice number description no longer says that binding a sequence with recording needs preview access, and the Create a voice call description says how to look up the call's sequence run.

## 0.64.0

- Add `uifn` to the number type options of the operations that list your numbers, for universal international freephone numbers (+800). Searching available numbers does not offer it, because Bird assigns these numbers and does not sell them.

## 0.63.0

- Listing SMS messages gains a `messaging_profile_id` filter for the messages sent or received under one messaging profile.

## 0.62.0

- Add `ownership_requirements` to available numbers: the operation and parameters that return the ownership form for the number's country and number type, so you can read it before you buy. Numbers with no form to read omit it.
- Add `ownership` to number orders: once an order is completed, creating or reading it can report the bought number's ownership status and next steps, the same object the number itself reports. When it is empty, no report is available, which does not mean the number needs no paperwork; when a completed order omits it, read the order again.

## 0.61.0

- Add the Email Stats `By Brand` operation (`GET /v1/email/stats/brands`).
- **Breaking:** WhatsApp maximum-price inputs are narrower. A template language's `optimization_spec.bid_amount` accepts at most 50000 per 1,000 deliveries (0.50 per delivery), country overrides and a send's `bid_multiplier` accept 0.1 to 2, and a send is refused when its multiplier takes the recipient country's maximum price above 0.50 per delivery. Requests outside these ranges that were accepted before now return 422; lower the value to stay within them.
- Clarify recovery guidance for calls blocked by number ownership or activation checks.

## 0.60.0

- Add a `number_id` filter to number order lists to find attempts associated with an allocation. Clarify that completed orders retain that historical association after the number is released.
- Preferences expose the email ID of the most recent recorded spam complaint as `complaint_message_id`.
- Email event documentation clarifies that unsubscribe events can have null tags and metadata even when the send included them. Use workspace and message IDs to correlate those events.
- The send broadcast reference now documents the 409 conflict a reschedule can return while the broadcast is being prepared to send now, in which case its schedule does not change.

## 0.59.0

- Add `brand_id` to SMTP configuration operations to select a Brand for an API key.

## 0.58.0

- Add the Label resource with actions to list, get, create, update and delete the workspace's labels. Listing and getting need `workspace` read access, creating and updating need `mailbox` write access, and deleting needs `mailbox_management` write access.
- **Breaking:** the "List Mailbox Labels" action is removed; replace the saved action with the Label resource's "List" action, remove the mailbox input and any downstream `type == 'custom'` filter (returned labels no longer carry a `type` field, and an empty workspace label catalogue emits zero n8n items so downstream nodes do not run unless configured for empty output), and use thread `folder`/`read` state for fixed mailbox system labels. Its credential needs `workspace` read access. Because the server retires the mailbox-labels route independently of package upgrades, rolling back this package does not restore it; workflows that cannot upgrade yet can call `GET https://{region}.platform.bird.com/v1/labels` directly with an HTTP Request node and `workspace:read`, check for a `2xx` HTTP response (keeping HTTP failures separate from an empty catalogue), and split the response's `data` array into per-label items (for example with a Split Out node on `data`, emitting zero items when `data` is empty and one item per label when non-empty) so downstream mappings keep working for both zero and one or more labels.
- **Breaking:** label writes that would create a new label past the workspace's 100-label cap now fail with `E17057` instead of `E17058` and updated cap wording. Applying an existing non-reserved custom workspace label still works; for a grandfathered reserved label name already on a thread or message, removing it, a same-target no-op `add`, or retaining it in `set` still works, whereas newly applying it to a thread or message that does not already carry it is refused. For native "Update Thread" and "Update Thread Message" actions (whose continue-on-fail output exposes `error` and `description` without Bird's `error.code`), match both the old and new cap message text until target regions converge; for raw HTTP Request steps, match both `E17057` and `E17058` through rollout and rollback until all regions have switched.

## 0.57.0

- Listing email templates gains a `status` filter: `active` returns only the templates you can send now, every built-in template included, and `draft` returns your workspace's templates that have never been published.
- SMS statistics filter descriptions explain that a late MMS delivery can appear under MMS while its earlier send remains attributed to SMS.

## 0.56.0

- Add the `amb.authentication.updated` webhook event type for Apple Messages sign-in outcomes. Its data includes workspace and business account identifiers alongside the authentication request.
- **Breaking:** SMS message and event responses can now report `MMS` in `segments.encoding`, and carry a new `content_type` of `sms` or `mms`. Update exhaustive encoding checks to accept `MMS`, treat an MMS as one billable message, and read `content_type` to tell the two apart. Upgrade before you send or receive MMS: an earlier Python SDK rejects a message or event that reports `MMS`.

## 0.55.1

- An optional on/off field added in the node now starts at the API's default, so Track Opens and Track Clicks on Send Email start on.

## 0.55.0

- Add optional Brand selection and filtering for email preferences in the Brands preview. Explicit selection returns 422 where unavailable; omitted or null selection preserves existing behavior.
- Preference origins can include `complaint`. Clear a Brand complaint through an individual preference grant with newer `consented_at`; bulk writes and imports cannot clear it. The optional `source` note can describe where consent came from. Check `applied` and the returned preference before treating a grant as effective.

## 0.54.1

- The Bird node's SMS Suppression › Remove operation now describes itself as ending an SMS suppression rather than deleting it: the record is kept and can still be read by ID.

## 0.54.0

- Add optional `brand_id` to individual and batch email requests. Brand selection is in preview. Explicit input returns `422` when selection is unavailable; omitted or null input preserves existing behavior.
- Expose `brand_id` on email message responses and outbound lifecycle events. Brand attribution is in preview.

## 0.53.0

- Add `ownership_address_area_name` to available numbers: for a local number whose `ownership_address_scope` is `number_area`, the name of the area that rule refers to, when the carrier names it. Other numbers omit it.

## 0.52.1

- Mailbox create and update responses now include a `next` action recommending a sender `name` when it is unset. The sender name remains optional.
- The Voice Get Leg and List Legs operations return `sequence_paused`, `sequence_archived`, or `sequence_unpublished` in `rejection_reason` when an inbound sequence cannot accept calls, if the credential has `voice_management:read`.

## 0.52.0

- Mailboxes return `last_message_at`, when the mailbox last sent or received a message, recorded from 26 August 2026. On a mailbox created before that date, `null` means no activity since then, not that it never had any.

## 0.51.0

- Add `suspended_at` to workspaces: when Bird suspended the workspace, or `null` while it is active.

## 0.50.1

- The `sms.failed` and `sms.undelivered` trigger events now explain that Bird does not retry such a message, but that a carrier report of another outcome that occurred later, such as `sms.delivered`, can follow. `sms.failed` is no longer described as permanent.

## 0.50.0

- **Breaking:** adding a custom label to a mailbox conversation (the "Update Thread" action) now fails with E17058 when the label is new to the workspace and the workspace already uses 100 distinct labels. Applying a label the workspace already has keeps working, so a caller that reaches the cap can reuse one of the workspace's custom labels: listing a mailbox's labels (the "List Mailbox Labels" action) returns them beside built-in labels such as `inbox` and `unread`, which label updates refuse, and getting a conversation (the "Get Thread" action) shows its current labels.
- **Breaking:** Custom mailbox labels now match in any casing. Adding, removing or filtering by “Urgent” acts on the workspace's “urgent” label, and responses return the workspace's spelling. Labels that differed only in casing become one label.
- **Breaking:** label updates on mailbox conversations and messages now also refuse the reserved names assigned, open and closed.
- **Breaking:** Listing a mailbox's labels (the "List Mailbox Labels" action) now returns every custom label in the workspace, which all its mailboxes share, not only the labels in use in that mailbox. A label stays listed until it is deleted from the workspace, even when no conversation carries it. Don't read this list as the labels in use in the mailbox: to see which labels a conversation carries, read that conversation.
- **Breaking:** A mailbox conversation or message labelled before this release returns no custom labels, and custom label filters and search don't match it, until Bird converts its labels. Changing a custom label on a conversation converts that conversation at once, and Bird converts the rest after the release.
- The Bird node's Email **Update Thread** and **Update Thread Message** actions take **Set** in their **Labels** field, which replaces all of the conversation's or message's custom labels at once. Leave **Add** and **Remove** empty when you use **Set**. An empty **Set** is not sent, so to remove every custom label, list them in **Remove**.
- Add `workspace_suspended` as a failure reason Bird reports when a workspace suspension stops a message or verification: email `rejection_reason`, email broadcast `failure_reason`, the SMS and WhatsApp message `last_error.code` (`error.code` on their events), and Verify attempt `reason`.

## 0.49.0

- Expose `overdial_suffix` on voice-leg responses.

## 0.48.0

- **Breaking:** A member who answers a ring-group call or a browser call to a user or ring group no longer has a leg or `voice_call.answered` webhook of their own. The answered leg names the member in `answered_by`. Read the caller's leg with `bird voice legs get <leg-id>`, the `voice_legs_get` MCP tool, the SDK's voice legs get operation, or `GET /v1/voice/legs/{leg-id}` from an integration such as n8n. Follow the caller's call events.

## 0.47.1

- The voice legs `to` filter documents that a `vsq_` ID matches a browser call to that workspace sequence, as a `usr_` or `vrg_` ID does for a user or ring group.

## 0.47.0

- When a workspace user answers a call Bird rang them for, `answered_by` on the caller's leg identifies them. Its `type` says who answered: `user`, whose `user_id` names the workspace user and `registration_id` the browser-phone registration they answered on. Other types may be added later. A member can still have a separate leg and its associated webhooks while the rowed ringing path is in use.

## 0.46.0

- The WhatsApp send gains a template `parameters` field to fill a template by name instead of `components`.

## 0.45.0

- Voice leg `rejection_reason` accepts values added later, so treat a value you don't recognize as a new reason. It gains `emergency_number_inactive`, `emergency_cap_exceeded` and `emergency_carrier_unavailable`.

## 0.44.0

- **Breaking:** the contact-property update action now leaves the stored fallback unchanged when `fallback_value` is omitted. Send explicit JSON null to clear it. Contact-property create and update schemas now explicitly accept JSON null alongside string, number, and boolean fallback values.

## 0.43.0

- Add `live_default_language` to the templates the Email resource's **List Templates** operation returns: the live version's default language, the one a single send falls back to when the template's language settings allow. It is null until the template is first published, and a built-in template reports its `default_language`.
- The Audience resource's **List Contacts** operation now matches its **Q** field against first and last name as well as email address and phone number.

## 0.42.0

- Testing a webhook now returns `kind`, whether the test sent an event or read a connector's platform, and `field`, the connector field the platform's answer shows is wrong, each when it applies; creating or updating a connector webhook returns `next` with the step to test it when the response includes the connector's `destination`.

## 0.41.1

- Correct the Apple Messages descriptions for `origin`, `last_message` and the invitation `conversation_id`, and the `remediation` of a `not_found_error` on a send, to reflect that accepting an invitation opens the conversation while the business is connected and the customer has not left the thread; an acceptance received while the business is disconnected, or after the customer left, opens none; it links an existing conversation at once, and otherwise `conversation_id` stays absent until their next message.

## 0.41.0

- Numbers get and list responses now expose `ownership.registration_due_at` (the deadline for completing ownership details) and `ownership.unavailable_at` (when the number became unavailable).

## 0.40.0

- Add optional Cc and Bcc recipients to mailbox replies.
- **Breaking:** mailbox message `recipients` omits Bcc outcomes on all reads, including previously sent messages; use aggregate `status`, which still counts Bcc failures, rather than deriving it from the visible list.
- **Breaking:** Thread responses and updates now use `folder` and `read`; `labels` contains custom labels only. Replace system-label updates with `folder` and `read`, and filter thread lists with `folder`, `read_state`, and custom `labels`. `name` is the outgoing sender name; `display_name` is the team-facing label and defaults to `name`.

## 0.39.0

- Add `recipient_id` selection when reading stored email content, and expose resolved recipient subjects and `copy_of_recipient_id` in email responses.
- **Breaking:** published-template sends reject `null` for a required caller parameter. Supply its value in `template.parameters`; an empty string remains valid for a text parameter.

## 0.38.1

- SMS message `text` and reply context `in_reply_to_message.text` documentation describe the retained body and masked authentication codes.

## 0.38.0

- Creating a verification accepts `options.android_app_hash`, the 11-character app hash from Google's SMS Retriever API, so an Android app can read the SMS passcode itself. Each SMS passcode is then a short message ending with the hash, and names no website even when `options.autofill_origin` is set. Email passcodes don't change.

## 0.37.0

- When your workspace presents an mTLS client certificate, webhook test results now report whether the endpoint accepted it: `presented`, `not_requested` or `rejected`. The result is absent when no certificate is presented or the test fails before the endpoint answers.

## 0.36.0

- Add the Email resource's **Create Mailbox Forwarding Address** operation to set up a stable forwarding address for an existing own-domain mailbox. To create an address, the domain must be verified in the current workspace and must not receive mail through another workspace. Configure forwarding at your email provider after creating the address.

## 0.35.0

- Creating a verification accepts `options.autofill_origin`, the website the passcode is entered on, so the SMS ends with an `@host #code` line browsers can autofill and the email carries an OTP-Token header. For a code entered in a cross-origin iframe, also set `options.autofill_top_level_origin` to the embedding page, which must differ from `autofill_origin`; such verifications send no email header.

## 0.34.1

- WhatsApp message inputs use shorter field descriptions while retaining sending requirements and field guidance.

## 0.34.0

- Apple Messages events carry the message's content under `text`, `rich_link` and `interactive`, and a customer's answer to an interactive message under `interactive_reply`. The older content field keeps arriving until a later release removes it, so point workflow expressions at the new keys now.
- SMS statistics gain a breakdown by cost center, and the summary, daily and hourly statistics accept a `cost_center` filter (`--cost-center` on the CLI). Messages sent without a cost center are not counted in the breakdown.

## 0.33.0

- Apple Messages time picker events gain `timezone`, an IANA time zone you set instead of `timezone_offset`. Apple Messages template variables can now be `location`, the same object a WhatsApp location header takes, and the new `timezone` type, which fill a time picker's place and time zone when a template is sent. Template content can carry a time picker `location.coordinates` placeholder that a `location` variable fills.

## 0.32.0

- Apple Messages for Business sends accept `reference`, your own identifier for the message such as an order number. Message reads and webhooks return it, and listing messages filters on it with an exact `reference` match.
- SMS, email and WhatsApp sends accept `reference`, your own identifier for the message such as an order number, and the SMS, email and WhatsApp message lists filter on it by exact match. Messages and their webhook events return it when the send set one.
- SMS API: sends accept `to_country_code`, `cost_center`, `validity_period`, `binary`, `options.callback_url` and `options.ignore_suppression`, and `messaging_profile_id` names a messaging profile whose sender and defaults the send takes, for every organization. Message reads report the applied `cost_center`, `validity_period` and `options.callback_url`. The typed SDK send helpers do not set the new fields yet.
- SMS API: `options.ignore_suppression` now lets authentication and transactional sends reach suppressed recipients, including after STOP, once Bird enables it for the workspace; communication preferences the recipient revoked still apply. Marketing and service sends, and sends from workspaces without it, return `422`. Message reads report the effective flag; the typed SDK send helpers do not set it yet.
- The `sms.received` event no longer includes `tags`, `metadata`, `requested_language`, `resolved_language`, `template_id`, `template_version_id`, `template_content_hash` or `cost_center`, which were always null or absent on a received message.
- The `sms.sent`, `sms.delivered`, `sms.undelivered`, `sms.failed`, `sms.rejected` and `sms.expired` events now include `segments`, and the four failure events also include `carrier` and `mcc_mnc` when the carrier reports them.
- The shared template variable `type` open enum gains `location`, and its key and system-slot descriptions now cover WhatsApp templates.
- Voice legs gain an optional `media` object whose `encryption` says whether the audio between Bird and your side of the leg was encrypted: none, sdes for SRTP on a SIP trunk, or dtls for a call placed from a browser. It is absent where Bird did not record it, including on legs recorded before this release.
- SIP trunks gain a `media` object whose `encryption` sets whether audio between your equipment and Bird is encrypted with SDES-SRTP over TLS: `off` turns off Bird's encryption and relays an SRTP offer unchanged (calls from a web browser are encrypted with DTLS-SRTP whatever the setting), `preferred` encrypts calls whose equipment and gateway support it, and `required` refuses unencrypted calls. Set it when you create or update a trunk. New trunks start `preferred`, and trunks created before this release keep `off` until you change it.
- Listing a webhook's delivery attempts now returns `next_cursor`, `prev_cursor` and `refresh_cursor` and accepts `starting_after` and `ending_before`, so paging no longer skips attempts that share a millisecond; `before` and `after` still bound the time window.
- The `whatsapp.received` event no longer includes `tags` or `metadata`, which were always null on a received message.
- A webhook attempt's `failure_reason` now also names TLS failures, for example a receiver certificate that could not be verified.

## 0.31.0

- Accept mailbox email addresses wherever mailbox identifiers are supplied.
- Add `default_ip_pool_id` to sending domains to configure a default sending pool per workspace; set it to null to clear the default.
- Message reads and webhooks now include `attachment_id` for stored Apple Messages for Business attachments, so you can reference a file by ID.
- Listing SMS messages gains a `country` filter: an ISO 3166-1 alpha-2 code that keeps messages sent to that destination country, or received on a Bird number in it.
- SMS messages and SMS webhook events now include `messaging_profile_id`, the messaging profile the message was sent or received under, when one applied.
- Add nullable `permanent` to SMS failure detail; its value is currently `null`. Preview binary sends use `BINARY` in `segments.encoding`. SMS messages expose preview `cost_center`, `binary` and recorded `options.ignore_delivery_window`, `options.ignore_suppression` and `options.callback_url`; SMS events expose `cost_center` when provided. The suppression and callback options are recorded only: opt-outs still apply and status events still use webhook subscriptions.

## 0.30.1

- The `applies_to` description on SMS suppressions now says responses always use `all`, and that a STOP exemption Bird agrees for your workspace lets authentication messages through.

## 0.30.0

- Add `--scheduled-at` and `--cancel-on-reply` to mailbox compose and thread reply, with matching MCP parameters. Scheduled sends are separate, listable records until dispatch. Use `bird email mailboxes scheduled-messages list|get|cancel` to inspect or cancel them. Scheduled sends do not support attachments yet.

## 0.29.0

- Add the `View` field to the Bird node's `Doc` → `Read` operation to select `Request` or `Response` sections of an API reference.
- The Numbers **Create Order** operation gains a **Compliance** field under **Additional Fields**, which files the number's ownership paperwork for review alongside the purchase. It uses the order's existing `numbers:write` authorization.
- Document that `carrier` and `mcc_mnc` on the `verify.attempt.delivered` event are always null for voice.

## 0.28.0

- Available numbers now carry a `pricing` object with `setup_price`, `recurring_price`, `recurring_period` and `intervals_per_charge`: the price for your organization and how many periods one charge bills. Numbers now carry a nullable `pricing` object (`null` for a shared number or one without a live subscription when the price read succeeds; when it fails, a dedicated number carries `pricing` with `error` set) with `recurring_price`, `recurring_period`, `intervals_per_charge` and `error`.
- Reading these prices needs only the `numbers` scope. When a number carries `pricing.error`, retry the number GET with backoff; do not repeat a completed change to refresh its price.
- Sending an Apple Messages for Business typing indicator now fails with a `422` instead of a `503` when Apple refuses it for that customer. `AMBRecipientUnreachable` (`E28063`) means none of the customer's devices can receive it right now, and `AMBConversationClosed`, already returned when the conversation is closed, is now also returned when Apple reports that the customer left it. Neither is retryable; a `503` still means the service is temporarily unavailable.

## 0.27.0

- Add `mailbox_id` to received emails and a `mailbox_id` filter to the received email list; `thread_id` now carries the mailbox conversation.
- **Breaking:** updating a webhook takes a connector endpoint's changes under `destination.connector`, as on create: top-level `credentials` and `config` are not accepted; put `credentials` there and use `config` to change nonsecret fields such as a Claude agent's vault ID. Getting a webhook returns its `config`.
- The email stats query description is shorter and keeps the same filter, grouping and pagination rules.

## 0.26.0

- Add template `parameters` and per-language `parameter_overrides` to the broadcast create and update request types.

## 0.25.0

- Apple Messages content URL fields (attachment and image `source_url`, `app_icon_source_url`, the rich-link `url`, image and video URLs, and `rich_link_construct.url`) no longer declare a `uri` format, so stored templates can fill them with `{{ }}` placeholders. The URL that is sent must still be HTTPS: an inline value, or the value a template renders, that is not HTTPS is refused with `AMBEndpointNotHTTPS`.

## 0.24.0

- **Breaking:** Apple Messages native rich link content gains a `rich_link_construct` option that asks Apple to build the link preview when the message is sent, instead of a prior construct-payload call; a strict `oneOf` reader of rich link content needs to handle this third shape alongside `rich_link_data` and `rich_link_data_ref`.

## 0.23.0

- Domain responses now include `receiving.state` and `receiving.managed_elsewhere` so callers can show turn-off progress and identify when receiving is managed from another workspace. After disabling receiving, poll the domain until `capabilities.inbound.status` is `not_configured` before retrying domain or workspace deletion. Receiving without a recorded workspace retains its existing recovery behavior.
- Voice destinations now carry `daily_spend_limit`: the daily spend limit set for calls to that country and today's usage toward it. Each destination in an update can set its limit by giving `daily_spend_limit.limit` an amount in the wallet currency, or remove it by setting `daily_spend_limit.limit` to null; `enabled` may be omitted to change only the limit.
- Clarify `content.body` introductions for inline Apple Messages quick replies, including activation and retry limits and the `interactive_data_ref` exclusion. Document the 512-character bubble limit when omitted picker bubbles inherit `interactive_data.data.event.title`.
- Clarify that Apple Messages list reply sections can include unselected options.
- Document receiver ownership for `bird email domains update`, `bird email domains delete` and `bird organization workspaces delete`, and MCP tools `email_domains_update`, `email_domains_delete` and `organization_workspaces_delete`. When receiving has an assigned workspace, a sibling receiving-disable request returns 403; deleting the receiving assignment or workspace returns 409 while its claim remains. Disable receiving from its assigned workspace and poll the domain until `capabilities.inbound.status` is `not_configured` before retrying deletion. The same behavior applies to `PATCH /v1/email/domains/{domain_id}`, `DELETE /v1/email/domains/{domain_id}` and `DELETE /v1/organization/workspaces/{workspace_id}`.

## 0.22.3

- A contact create, update, or batch request with a bad contact property value now lists the property in the error's `details` as `data.<key>`, with a short reason. A failed batch entry's `error` gains the same `param` and `details`.

## 0.22.2

- Realtime app configuration help now explains that `connection_count_events` applies to public and private channels; presence connection counts are available through channel queries.

## 0.22.1

- Contact create, update, and batch requests accept an archived contact property in `data`. The value must match the property's type. Archived properties disappear from pickers, and a new template version that uses one cannot be published. Published templates keep sending. Unarchive the property to restore it with its values.

## 0.22.0

- Voice settings now include `daily_spend_limit`: today's daily Voice spend limit, what has been used toward it and when it resets. An update can set or clear the workspace's own limit through `daily_spend_limit.workspace_limit`.

## 0.21.1

- Numbers now always carry `released_at`, `null` while the number is still allocated to your workspace.

## 0.21.0

- Add `broadcast_id` filtering to the email message list.
- Add the Number Cancel operation, which stops a dedicated number renewing and releases it when its paid period ends; numbers now carry `releases_at`.
- **Breaking:** the Number Release operation in earlier versions now cancels the number at the end of its paid period instead of releasing it at once; upgrade to keep Number Release immediate.
- Clarify eSIM order outcomes, installation, balances, and renewal behavior in API documentation and command help.

## 0.20.1

- The `status_reason` field on Apple Messages business accounts and submissions is now documented as possibly containing basic Markdown.

## 0.20.0

- Limit webhook deliveries to one mailbox with `filter.mailbox_id`, including retries and replay. Scoped endpoints can subscribe only to `email_mailbox.*` events. Create, inspect, replace or clear the scope through the webhook operations.
- Voice legs gain an optional `sip_call_id`, the SIP Call-ID of the leg's signalling, for matching a leg against a carrier's records or your own PBX logs. It is absent on some legs recorded before this release.
- `AvailableNumber` now reports `ownership_address_scope`, where the carrier requires the business address on a number's ownership registration to be.

## 0.19.0

- **Breaking:** available-number search naming a `number_type` now refuses `ending_before` and returns neither `prev_cursor` nor `refresh_cursor` in markets where the suppliers on sale are ranked into more than one priority tier, so page those searches forward with `starting_after` only.

## 0.18.0

- Add `blocked_by_fraud_protection` to the `error_code` filter help when listing SMS messages.
- Listing webhooks can filter by URL. Creating a webhook marks the URL optional, because the API builds it for an endpoint that delivers through a connector; an endpoint created from n8n still needs one.

## 0.17.0

- Add names and customer references to allocated numbers, with updates and search. Set an optional reference when buying a number, including orders that complete later.

## 0.16.2

- Email template `parameters` help now identifies values supplied by the caller.

## 0.16.1

- Fix test events.

## 0.16.0

- Contact batch entries now accept invalid field values so each contact can return its own validation result while valid contacts are saved.
- Apple Messages accepted-event descriptions now account for monthly active contact billing.

## 0.15.0

- Add **Timezone** under **Additional Fields** to the Bird node's **Email** > **Stats By Broadcast** operation for customer-local date windows, with UTC as the default.

## 0.14.0

- Add Apple Messages triggers for messages, conversations, and suppressions with `business_account_id`, plus invitation consent fields in n8n preference operations.
- Add `search`, `provider`, and `route` filters to the n8n Voice Numbers list operation for number or name, number source, and incoming call routing.
- The `status` descriptions for Apple Messages for Business records now clarify that configured businesses can exchange messages regardless of onboarding status and Apple decides whether to accept outgoing requests.
- Email template create and update actions now accept an empty subject for drafts. Publishing still requires a subject in every language.

## 0.13.1

- Email send requests support `template` with `scheduled_at`. The request pins the published version, language and parameter values, and a template deleted before the due time rejects the message with `generation_failure`.

## 0.13.0

- Add cursor pagination and campaign tag-name filtering to email statistics breakdowns.

## 0.12.0

- The webhook trigger's event list now offers `whatsapp.group.join_request_created` and `whatsapp.group.join_request_revoked`, fired when someone asks to join a WhatsApp group that requires approval and when they withdraw the request.

## 0.11.0

- Add batch email lookup for up to 1,000 addresses, with ordered assessments and per-address billing.
- Webhook endpoint and replay descriptions now match delivery behavior: a replayed delivery takes one attempt rather than following the retry schedule, `since` and `until` bound the time a delivery was attempted rather than when the event occurred, and a replay does not recover events that were never attempted, such as those that arrived while the endpoint was paused.

## 0.10.0

- **Breaking:** voice connection records now use `/v1/voice/legs` and `call_id` replaces their `session_id` field. Use the `voice.legs` resource in SDKs, `bird voice legs` in the CLI, or the list/get voice leg operations in integrations; existing `vcl_` record IDs stay valid.

## 0.9.2

- Email message lookup help now explains which message ID to use for each broadcast recipient.

## 0.9.1

- Clarify email suppression filters and removal guidance while preserving the existing workflow resource names.

## 0.9.0

- **Breaking:** the `SMS Template` resource's `Get` and `List` operations now return summaries without `body` or `variables`; read content through the SMS template version and language API endpoints.
- Add pagination, search, sorting, and status filters to `SMS Template` → `List`.

## 0.8.1

- Example workflows now name the `emails` API-key scope required to send email.

## 0.8.0

- Add the whatsapp.reacted webhook event, raised when a contact places, changes or takes back a reaction on a message.
- Email `parameters` help now explains when inline content uses Liquid and how to preserve literal template delimiters.
- Preserve empty email parameters so Liquid expressions work without named values.

## 0.7.0

- **Breaking:** a WhatsApp send of a template you authored now picks its language the way that template says to, so a call that already worked can resolve to a different language or stop resolving at all: omitting `language` sends the template's `default_language` rather than the sole approved language, and a language the template does not stock is served by the closest match or refused according to the template's `on_missing_language` setting. Check that each template's `default_language` is one WhatsApp approved, and handle three refusals new to those sends: `E15007` for a language tag WhatsApp does not support, `E15077` when the template cannot send in the language you asked for, and `E15076` when the template sets `language_source_required` and your send names no language. A send served by a language other than the one you asked for is priced at that language's category, because WhatsApp categorizes each language separately, so sends already made under a template WhatsApp recategorized are worth re-checking.

## 0.6.0

- **Breaking:** a send that quotes a message Bird does not hold now fails with `404` `WhatsAppReferencedMessageNotFound` instead of `422` `WhatsAppInReplyToNotFound`; one Bird holds but cannot quote answers `422` `WhatsAppMessageNotQuotable`, and a quote Bird cannot look up answers `503` `WhatsAppMessageLookupUnavailable`, which is worth retrying. Update anything matching the old codes.

## 0.5.1

- Address n8n community-node review feedback.

## 0.5.0

- Add List Templates on the Email resource.

## 0.4.1

- `retention_tier` descriptions now distinguish retained text and attachments from the 30-day limit on original bodies and inbound raw MIME.

## 0.4.0

- **Breaking:** an alphanumeric SMS sender ID must now be 3 to 11 characters. Claiming a shorter one returns a `422`; a shorter sender your workspace already owns keeps sending.
- Verification channels gain `voice`, which delivers a passcode as an automated call reading the code aloud. A country's channel settings and channel order accept it, and a verification's `last_channel` can report it. Availability is per region and per country, so a country that has not enabled voice keeps the channels it already had.
- **Breaking:** with no `options.language` set, the passcode language is now read from the recipient phone number country instead of always being English; set `options.language` to pin one.
- Verify: a WhatsApp passcode requested in Norwegian (`no`) is now sent in Norwegian rather than English.
- Verify: an SMS attempt now reports `template_language`, so a caller can see which translation a passcode actually rendered in.
- Verify: options.language now selects the WhatsApp OTP translation too, not only the SMS one.
- Verify: the languages `options.language` accepts are now listed on the field itself.
- Verify: the one-time-passcode email is now sent in the language `options.language` selects, not English.

## 0.3.0

- Verify verifications accept `options.language`, which selects the built-in translation the one-time-passcode message is sent in. SMS is translated; every other channel still sends English.

## 0.2.1

- Document the undo window for lower mailbox retention and retention-based attachment availability.
- Add example workflows under `examples/` — a contact form sending a welcome email, an order-shipped SMS from a stored template, and a bounce and complaint handler that suppresses the address — and link them from the README.

## 0.2.0

- **Breaking:** the SMS and email `send_batch` operations take their sends in a `Messages` field (a JSON array) instead of the whole-body `Items` field; a saved workflow using `Items` must move its value to `Messages`.

## 0.1.1

- Publish as `@messagebird/n8n-nodes-bird`, matching the scope the Bird SDKs ship under. The node type becomes `@messagebird/n8n-nodes-bird.bird` (and `.birdTrigger`); 0.1.0 was tagged but never reached npm, so no installed workflow is affected.

## 0.1.0

- Add the Bird node for n8n: `Bird` runs the Bird API's email, SMS, WhatsApp, verification, lookup, contacts and number operations, and `Bird Trigger` starts a workflow on delivery and engagement events.
