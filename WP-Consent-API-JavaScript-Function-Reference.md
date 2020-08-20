## `wp_has_consent`

Checks if consent has been granted for a given category.

See: [`wp_has_consent`](https://github.com/humanmade/altis-consent/wiki/WP-Consent-API-Function-Reference#wp_has_consent)

### Parameters

**`category`** _(string)_ The category to check.

### Return

_(bool)_ If consent has been granted.

### Source

File: [`wp-consent-level-api/assets/js/wp-consent-api.js`](https://github.com/rlankhorst/wp-consent-level-api/blob/master/assets/js/wp-consent-api.js)

## `consent_api_set_cookie`

Register a consent cookie.

See: [`wp_add_cookie_info`](https://github.com/humanmade/altis-consent/wiki/WP-Consent-API-Function-Reference#wp_add_cookie_info) and [`register_cookie`](https://github.com/humanmade/altis-consent/wiki/Altis-Consent-Public-Functions#register_cookie)

### Parameters

**`name`** _(string)_ The name of the cookie to create.

**`value`** _(string)_ The consent value (e.g. `optin` or `optout`) for the consent cookie.

### Source

File: [`wp-consent-level-api/assets/js/wp-consent-api.js`](https://github.com/rlankhorst/wp-consent-level-api/blob/master/assets/js/wp-consent-api.js)

## `consent_api_get_cookie`

Retrieve information about a registered cookie.

See: [`wp_get_cookie_info`](https://github.com/humanmade/altis-consent/wiki/WP-Consent-API-Function-Reference#wp_get_cookie_info)

### Parameters

**`name`** _(string)_ The name of the cookie to retrieve.

### Return

_(string)_ The requested cookie information or an empty string if not registered with the Consent API.

### Source

File: [`wp-consent-level-api/assets/js/wp-consent-api.js`](https://github.com/rlankhorst/wp-consent-level-api/blob/master/assets/js/wp-consent-api.js)

## `wp_set_consent`

Set the consent for a cookie category.

See: [`wp_set_consent`](https://github.com/humanmade/altis-consent/wiki/WP-Consent-API-Function-Reference#wp_set_consent)

### Parameters

**`category`** _(string)_ The category to set consent for.

**`value`** _(string)_ The value to set the category consent to (e.g. `allow` or `deny`).

### Source

File: [`wp-consent-level-api/assets/js/wp-consent-api.js`](https://github.com/rlankhorst/wp-consent-level-api/blob/master/assets/js/wp-consent-api.js)