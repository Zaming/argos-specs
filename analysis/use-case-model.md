# Use Case Model

TITLE: Development of an Android-based Community PUV Proximity Alert App using Kotlin for Commuters in Eastern Visayas, especially Students in Visayas State University
TEAM: AbTech

## Diagram

```
# Use case diagram

## Use cases
A. Authenticate accounts
    a. Show sign-in error
B. Manage accounts and roles
C. View nearby sightings
    c. View limited guest sightings
D. Submit PUV sighting
E. Maintain PUV sightings
    e. Confirm active sighting
    f. Flag misleading sighting
F. Review and moderate sightings
    g. Review flagged sighting
    h. Apply guideline action
G. Configure and monitor the app
    i. Configure essential parameters
    j. View operational metrics
    k. Back up and restore data
H. Protect and retain sighting data

## Actors
1. Guest
2. Signed-in commuter
3. Moderator
4. Administrator
5. Google Sign-In

## Generalizations

## Communications
1 -> {C}
2 -> {C, D, E}
3 -> {F}
4 -> {B, G, H}
A <- {5}
G <- {4}

## Relationships
a <- A
c <- C
E -> {e, f}
F -> {g, h}
G -> {i, j, k}

## Specifications
A:
- pre-condition: The person is registered or eligible to sign up.
- post-condition: The person is signed in or signed out securely.
- exception: If authentication fails, then show a sign-in error on the authentication page.
B:
- pre-condition: The administrator is authorized to manage accounts.
- post-condition: Accounts or role assignments are updated.
- exception: If account changes are invalid, then show validation feedback on the account management page.
C:
- pre-condition: The app can determine the configured approximate area.
- post-condition: Recent eligible sightings are displayed.
- exception: If no eligible sightings are available, then show an empty feed on the sightings page.
D:
- pre-condition: The commuter is signed in and location access is available.
- post-condition: A PUV sighting is submitted for configured processing.
- exception: If required sighting data is unavailable, then show validation feedback on the submission page.
E:
- pre-condition: The commuter is signed in and an active nearby sighting is eligible.
- post-condition: The sighting is confirmed or flagged.
- exception: If the sighting is no longer active, then show an unavailable message on the sighting page.
F:
- pre-condition: The moderator is authorized and a flagged sighting is available.
- post-condition: The flag is resolved and configured guideline actions are applied.
- exception: If the flagged sighting is unavailable, then show an unavailable message on the moderation page.
G:
- pre-condition: The administrator is authorized to access system controls.
- post-condition: Parameters, metrics, or backup and restore state is updated or displayed.
- exception: If a system operation fails, then show an operation error on the administration page.
H:
- pre-condition: Sighting data is collected or retained.
- post-condition: Sighting data is displayed anonymously and approximately and is deleted according to its configured retention limit.
- exception: If retention processing fails, then show an operation error on the administration page.

## Basic flow
A:
1. The person chooses sign-up or sign-in. -> The authentication page loads.
2. The person submits account credentials or chooses Google Sign-In. -> Google Sign-In or the credential service verifies the person.
3. The person receives the verification result. -> {"The session starts.", "The sign-in error is shown."}
B:
1. The administrator opens account management. -> The account list loads.
2. The administrator selects an account and role change. -> The system validates the change.
3. The administrator confirms the change. -> The account role is updated.
C:
1. The user opens the nearby sighting feed. -> Recent eligible sightings within the configured proximity radius are displayed approximately.
2. The user changes the available area or refreshes the feed. -> The feed refreshes or an empty-feed message is shown.
D:
1. The commuter opens sighting submission. -> The submission page loads.
2. The commuter provides the approximate location and minimal required sighting input. -> The sighting is validated.
3. The commuter submits the sighting. -> The sighting enters configured processing.
E:
1. The commuter opens an active nearby sighting. -> The sighting actions load.
2. The commuter confirms the sighting or submits a flag. -> The confirmation or flag is recorded.
F:
1. The moderator opens the moderation queue. -> Flagged sightings load.
2. The moderator reviews a flag and chooses a configured action. -> {"The flag is dismissed.", "The sighting is hidden or removed.", "A guideline action is applied."}
G:
1. The administrator opens system administration. -> Administration controls load.
2. The administrator selects parameters, metrics, or backup and restore. -> The requested data or operation controls are displayed.
3. The administrator confirms an allowed change or operation. -> The change or operation result is shown.
H:
1. The system receives or retains sighting data. -> The data is minimized and anonymized for public display.
2. The system applies expiry and retention controls. -> Eligible sightings expire or are deleted.
```
