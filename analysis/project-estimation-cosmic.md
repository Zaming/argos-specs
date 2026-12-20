# Project Estimation (COSMIC)

TITLE: Development of an Android-based Community PUV Proximity Alert App using Kotlin for Commuters in Eastern Visayas, especially Students in Visayas State University
TEAM: AbTech

## Estimate

```
# Project Estimation (Target)
Development of an Android-based Community PUV Proximity Alert App using Kotlin for Commuters in Eastern Visayas, especially Students in Visayas State University

## Data List
Data Group
Accounts
PUV Sightings
Sighting Confirmations
Sighting Flags
Moderation Actions
App Configuration
## Process List
Process,Functional Process,Layer,Trigger,User
Authenticate accounts,Authenticate account session,Back-end,The user requests sign-up sign-in or sign-out,User
Authenticate accounts: Show sign-in error,Present authentication error,Front-end (Android),Authentication fails,User
Manage accounts and roles,Update account or role,Back-end,The administrator requests an account or role change,Administrator
View nearby sightings,Retrieve nearby sightings,Back-end,The user requests the nearby sighting feed,User
View nearby sightings: View limited guest sightings,Retrieve limited guest sightings,Back-end,The guest requests limited nearby sightings,Guest
Submit PUV sighting,Submit approximate sighting,Back-end,The signed-in commuter submits a PUV sighting,Signed-in commuter
Maintain PUV sightings,Maintain sighting status,Back-end,The signed-in commuter maintains an active sighting,Signed-in commuter
Maintain PUV sightings: Confirm active sighting,Confirm active sighting,Back-end,The signed-in commuter confirms an active sighting,Signed-in commuter
Maintain PUV sightings: Flag misleading sighting,Create sighting flag,Back-end,The signed-in commuter flags a sighting,Signed-in commuter
Review and moderate sightings,Resolve sighting flags,Back-end,The moderator requests the moderation queue,Moderator
Review and moderate sightings: Review flagged sighting,Retrieve flagged sighting,Back-end,The moderator selects a flagged sighting,Moderator
Review and moderate sightings: Apply guideline action,Apply guideline action,Back-end,The moderator applies a configured action,Moderator
Configure and monitor the app,Retrieve administration view,Back-end,The administrator requests system administration,Administrator
Configure and monitor the app: Configure essential parameters,Update essential parameters,Back-end,The administrator changes an essential parameter,Administrator
Configure and monitor the app: View operational metrics,Retrieve operational metrics,Back-end,The administrator requests operational metrics,Administrator
Configure and monitor the app: Back up and restore data,Back up or restore data,Back-end,The administrator requests backup or restore,Administrator
Protect and retain sighting data,Apply retention controls,Back-end,A configured retention or expiry condition occurs,System
## Movement List
Process,Functional Process,Movement,Data Group
Authenticate accounts,Authenticate account session,Entry,Accounts
Authenticate accounts,Authenticate account session,Write,Accounts
Authenticate accounts,Authenticate account session,Exit,Accounts
Authenticate accounts: Show sign-in error,Present authentication error,Entry,Accounts
Authenticate accounts: Show sign-in error,Present authentication error,Exit,Accounts
Manage accounts and roles,Update account or role,Entry,Accounts
Manage accounts and roles,Update account or role,Write,Accounts
Manage accounts and roles,Update account or role,Exit,Accounts
View nearby sightings,Retrieve nearby sightings,Entry,PUV Sightings
View nearby sightings,Retrieve nearby sightings,Read,PUV Sightings
View nearby sightings,Retrieve nearby sightings,Exit,PUV Sightings
View nearby sightings: View limited guest sightings,Retrieve limited guest sightings,Entry,PUV Sightings
View nearby sightings: View limited guest sightings,Retrieve limited guest sightings,Read,PUV Sightings
View nearby sightings: View limited guest sightings,Retrieve limited guest sightings,Exit,PUV Sightings
Submit PUV sighting,Submit approximate sighting,Entry,PUV Sightings
Submit PUV sighting,Submit approximate sighting,Write,PUV Sightings
Submit PUV sighting,Submit approximate sighting,Exit,PUV Sightings
Maintain PUV sightings,Maintain sighting status,Entry,PUV Sightings
Maintain PUV sightings,Maintain sighting status,Read,PUV Sightings
Maintain PUV sightings,Maintain sighting status,Write,PUV Sightings
Maintain PUV sightings,Maintain sighting status,Exit,PUV Sightings
Maintain PUV sightings: Confirm active sighting,Confirm active sighting,Entry,PUV Sightings
Maintain PUV sightings: Confirm active sighting,Confirm active sighting,Read,PUV Sightings
Maintain PUV sightings: Confirm active sighting,Confirm active sighting,Entry,Sighting Confirmations
Maintain PUV sightings: Confirm active sighting,Confirm active sighting,Write,Sighting Confirmations
Maintain PUV sightings: Confirm active sighting,Confirm active sighting,Exit,Sighting Confirmations
Maintain PUV sightings: Flag misleading sighting,Create sighting flag,Entry,Sighting Flags
Maintain PUV sightings: Flag misleading sighting,Create sighting flag,Write,Sighting Flags
Maintain PUV sightings: Flag misleading sighting,Create sighting flag,Exit,Sighting Flags
Review and moderate sightings,Resolve sighting flags,Entry,Sighting Flags
Review and moderate sightings,Resolve sighting flags,Read,Sighting Flags
Review and moderate sightings,Resolve sighting flags,Write,Moderation Actions
Review and moderate sightings,Resolve sighting flags,Exit,Sighting Flags
Review and moderate sightings: Review flagged sighting,Retrieve flagged sighting,Entry,Sighting Flags
Review and moderate sightings: Review flagged sighting,Retrieve flagged sighting,Read,Sighting Flags
Review and moderate sightings: Review flagged sighting,Retrieve flagged sighting,Exit,Sighting Flags
Review and moderate sightings: Apply guideline action,Apply guideline action,Entry,Moderation Actions
Review and moderate sightings: Apply guideline action,Apply guideline action,Write,Moderation Actions
Review and moderate sightings: Apply guideline action,Apply guideline action,Exit,Moderation Actions
Configure and monitor the app,Retrieve administration view,Entry,App Configuration
Configure and monitor the app,Retrieve administration view,Read,App Configuration
Configure and monitor the app,Retrieve administration view,Exit,App Configuration
Configure and monitor the app: Configure essential parameters,Update essential parameters,Entry,App Configuration
Configure and monitor the app: Configure essential parameters,Update essential parameters,Write,App Configuration
Configure and monitor the app: Configure essential parameters,Update essential parameters,Exit,App Configuration
Configure and monitor the app: View operational metrics,Retrieve operational metrics,Entry,PUV Sightings
Configure and monitor the app: View operational metrics,Retrieve operational metrics,Read,PUV Sightings
Configure and monitor the app: View operational metrics,Retrieve operational metrics,Read,Sighting Confirmations
Configure and monitor the app: View operational metrics,Retrieve operational metrics,Read,Sighting Flags
Configure and monitor the app: View operational metrics,Retrieve operational metrics,Exit,PUV Sightings
Configure and monitor the app: Back up and restore data,Back up or restore data,Entry,App Configuration
Configure and monitor the app: Back up and restore data,Back up or restore data,Read,App Configuration
Configure and monitor the app: Back up and restore data,Back up or restore data,Write,App Configuration
Configure and monitor the app: Back up and restore data,Back up or restore data,Exit,App Configuration
Protect and retain sighting data,Apply retention controls,Entry,PUV Sightings
Protect and retain sighting data,Apply retention controls,Read,PUV Sightings
Protect and retain sighting data,Apply retention controls,Write,PUV Sightings
Protect and retain sighting data,Apply retention controls,Exit,PUV Sightings
```
