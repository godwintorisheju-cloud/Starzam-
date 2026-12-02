# STARZAM security and launch checklist

## Implemented in the MVP codebase

- Supabase email/password authentication integration.
- 18+ registration check plus database trigger and separate private date-of-birth table.
- Public profile fields separated from date of birth.
- Profile discovery and editing.
- Likes; a database trigger creates mutual matches.
- Match chat.
- Block and report actions.
- Row-level security policies for profiles, private profiles, likes, matches, messages, blocks and reports.

## Required before public launch

- [ ] Connect and test the founder-owned Supabase project.
- [ ] Review and apply the schema to a fresh project; verify policies with two or more test accounts.
- [ ] Review and correct all block-related visibility and chat policy behavior, including the case where either party blocks the other.
- [ ] Test registration metadata tampering, date parsing, leap days and timezone boundaries; the date-of-birth form is not identity verification.
- [ ] Configure email confirmation, password reset and authentication abuse controls.
- [ ] Implement account deletion and data export; define retention periods and deletion behavior for messages and reports.
- [ ] Add safe photo uploads only after file validation, storage access rules, signed URLs and image moderation are in place.
- [ ] Implement moderation dashboard, staffed review queue, response targets, suspension/ban/appeal workflows and urgent-safety escalation.
- [ ] Add rate limits, spam/fraud detection and anti-scraping controls.
- [ ] Add push notifications only if needed, with permission and delivery tests.
- [ ] Complete privacy policy, terms, community guidelines, safety information and monitored support contact.
- [ ] Conduct accessibility, device, network-failure, security and penetration testing.
- [ ] Review applicable Nigerian and other target-market privacy, consumer, age and online-safety laws with qualified counsel.
- [ ] Create Google Play Console and Apple Developer accounts; complete declarations, age ratings, privacy labels and app review.

## Data and security notes

- `profiles` contains discovery fields; date of birth is stored separately in `private_profiles`.
- The auth trigger rejects signup if the submitted birth date is missing or indicates an under-18 account. This is not a complete age-assurance system.
- Mutual matches are inserted by a database trigger after reciprocal likes; clients have no direct match-insert policy.
- Report submission stores a report but does not notify a moderator automatically. A real moderation operation is mandatory before public launch.
- Only the Supabase Project URL and publishable/anon key belong in the client. Never place service-role keys, database passwords, signing keys or payment secrets in the app or repository.

## Build and publishing

EAS configuration is included, but no EAS project is linked and no signed APK/AAB/IPA has been generated. Use the founder's own Expo account and credentials. Google Play Console and Apple Developer enrollment and app review are separate requirements. Do not claim the app is live until store approval and release are confirmed.
