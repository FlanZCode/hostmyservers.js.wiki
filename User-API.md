# User API
Each method corresponds to a user detail or action you can perform.

## Example Usage
```js
import { hmsClient } from 'hostmyservers.js';
const client = new hmsClient(apiKey);

client.user.getLastName()
  .then(data => console.log(data))
  .catch(error => console.error('Error fetching user details:', error));
```

## User Methods
### /user/details
* `getDetails` =>
* `getId` =>
* `getName` =>
* `getLastName` =>
* `getRole`  =>
* `getEmail` =>
* `getEmailVerifiedAt` =>
* `get2FAConfirmedAt` =>
* `getPhoneNumber` =>
* `getAddress` =>
* `getRegion` =>
* `getCity` =>
* `getPostalCode` =>
* `getCountry` =>
* `getBusiness` =>
* `getTypeBusiness` =>
* `getBusinessSiret` =>
* `getBusinessTva` =>
* `getLanguage` =>
* `isStudent` =>
* `getTokens` =>
* `getCustStripe` =>
* `getCustGocardless` =>
* `getGithubToken` =>
* `getGoogleToken` =>
* `isBounced` =>
* `getSmtp` =>
* `isNotifNewsLetter` =>
* `isNotifNew` =>
* `isNotifWork` =>
* `isNotifConnexion` =>
* `getCreatedAt` =>
* `getUpdatedAt` =>
* `getDeletedAt` =>

### /user/revoke
* `revokeToken` =>