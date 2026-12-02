# STARZAM Release Readiness — current status

## Project identity
- Product: STARZAM
- Founder name supplied: Godwin Torisheju
- Theme: luxury purple and black
- Android application ID: `com.godwintorisheju.starzam`
- iOS bundle identifier: `com.godwintorisheju.starzam`
- Current code version in app config: `0.2.0` (not a store release)

## Implemented in this codebase
- Supabase email/password authentication integration (requires project credentials and configuration).
- 18+ date-of-birth check in registration and a database trigger.
- Profile discovery and profile editing.
- Likes and database-triggered mutual matches.
- Match chat.
- Block and report submission.
- Row-level security policies in the supplied SQL.

## Not completed / release blockers
- Supabase project not connected or tested from this workspace.
- SQL not confirmed as applied to the founder's live Supabase project.
- No signed Android AAB or iOS IPA/archive has been built.
- No Expo/EAS project is linked to the founder's account.
- No Google Play Console or Apple Developer account was supplied/confirmed.
- No app-store submission or approval has occurred.
- No production security audit or independent RLS test has occurred.
- No profile-photo upload, password-reset flow, in-app account deletion, data export, push notifications, or moderation dashboard.
- No staffed moderation process, abuse-response SLA or emergency escalation procedure.
- Privacy policy, terms and store listing are drafts requiring real contact details and legal review.
- App icon and final store screenshots are not included.

## Required next actions, in order
1. Founder creates/owns the Supabase project and copies its Project URL and **publishable** key into a local `.env` file. Never use a secret/service-role key in the mobile app.
2. Review the SQL on a fresh project; apply it only after backup and review. Test signup, age rejection, profile visibility, blocks, likes, matches, chat and reports using at least two test accounts.
3. Fix and test any issues found; implement password reset, account deletion/export, photo safety and operational moderation.
4. Complete the privacy policy, terms, community guidelines, support contact and applicable legal review.
5. Create/confirm the founder's Expo/EAS, Google Play Console and Apple Developer accounts. Keep all passwords and signing credentials private.
6. Build Android and iOS release packages using the owner's accounts; install and test on real devices.
7. Complete store declarations, privacy/data-safety forms, age ratings, screenshots, icon and review notes.
8. Submit to Google Play and Apple for review. Release only after approval.

## Do not claim
Do not state that STARZAM is live, launched, approved, fully secure, age-verified, or ready for public dating use until the corresponding work has actually been completed and verified.
