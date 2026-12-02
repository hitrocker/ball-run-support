# Ball Run support

Public privacy policy and account-deletion instructions for com.hitrocker.ballrun.

## Handling verified deletion requests

Requests arrive at hitrocker27@gmail.com. Verify account ownership without asking for passwords or authentication tokens. In Firebase project ball-run-844e8, locate the user and UID in Authentication. Delete the Firestore document leaderboards/ballrun/entries/{uid}, then delete the corresponding Authentication user. Both records must be removed; deleting the Authentication user alone leaves the score behind. Confirm completion to the requester. Do not publish request details or user records in this repository.

If a request is ambiguous, verify ownership before changing or deleting data. Local offline progress is removed by the player clearing app storage or uninstalling.
