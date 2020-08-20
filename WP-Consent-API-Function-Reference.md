## `wp_validate_consent_type`

Validates the consent type given against the known consent types (defined in `WP_CONSENT_API::$config->consent_types()`).

### Parameters

**`$consent_type`** _(string)_ A consent type to validate.

### Return

_(false|string)_ The validated consent type, if it exists, or `false`.

## `wp_validate_consent_value`

Validates the consent value against the known consent values (defined in `WP_CONSENT_API::$config->consent_values()`).

### Parameters

**`$value`** _(string)_ A consent value to validate.

### Return 

_(false|string)_ The validated consent value, if it exists, or `false`.

## `wp_validate_consent_category`

Validates the consent category against the known consent categories (defined in `WP_CONSENT_API::$config->consent_categories()`).

### Parameters

**`$category`** _(string)_ A consent category to validate.

### Return

_(false|string)_ The validated consent category, if it exists, or `false`.

## `wp_get_consent_type`

Retrieves the active consent type.

### Return

_(false|string)_ The current consent type, or `false` if not defined.

## `wp_has_consent`

Checks whether consent has been allowed for a given consent category.

### Parameters

**`$category`** _(string)_ (Required) The consent category to check.  

**`$requested_by`** _(false|string)_ (Optional) A plugin that is checking consent. This can be used to disable consent for a specific plugin. Default is `false`.

### Return

_(bool)_ Whether consent has been allowed for the category.

### Example
```php
// Check if a user has given consent for marketing cookies.
if ( wp_has_consent( 'marketing' ) ) {
    // do marketing stuff
}
```

## `wp_consent_api_cookie_expiration`

Retrieves the cookie expiration.

### Return

_(int)_ Cookie expiration in days¹.

¹ _The default for this value calls a function named `cookie_expiration_days`. The description in the source code appears to be inaccurate and this actually returns cookie expiration in days as opposed to seconds as documented. I've created an issue for this in the repository ([rlankhorst/wp-consent-level-api#52](https://github.com/rlankhorst/wp-consent-level-api/issues/52)) and a PR to fix ([rlankhorst/wp-consent-level-api#53](https://github.com/rlankhorst/wp-consent-level-api/pull/53))._

## `wp_set_consent`

Set an accepted consent category.

### Parameters

**`$category`** _(string)_ The consent category to update.

**`$value`** _(string)_ The consent value to save (either `allow` or `deny`).

## `consent_api_registered`

Checks if a plugin is registered with the WP Consent API.

### Parameters

**`$plugin`** _(string)_ The plugin basename.

### Return

_(bool)_ Whether the plugin has been registered with the Consent API.

## `wp_add_cookie_info`

Register a cookie with the WP Consent API.

**Note:** This function is superseded in Altis Consent by [`register_cookie`](https://github.com/humanmade/altis-consent/wiki/Altis-Consent-Public-Functions#register_cookie). Direct calls to `wp_add_cookie_info` should not be made.

### Parameters

**`$name`** _(string)_ The name of the cookie.

**`$plugin_or_service`** _(string)_ Plugin or service that sets cookie (e.g. Google Maps).

**`$category`** _(string)_ One of `functional`, `preferences`, `statistics-anonymous`, `statistics`, or `marketing`.

**`$expires`** _(string)_ Time until the cookie expires.

**`$function`** _(string)_ What the cookie is meant to do (e.g. 'Store a unique User ID').

**`$collected_personal_data`** _(string)_ Type of personal data that is collected². 

² _The original inline documentation for this parameter states that this parameter "Only needs to be filled in if `$is_personal_data` is `true`" but there is no `$is_personal_data` parameter. It's assumed that this parameter is not required, but it's unclear. I have opened an issue on the repository. ([rlankhorst/wp-consent-level-api#54](https://github.com/rlankhorst/wp-consent-level-api/issues/54))_

**`$member_cookie`** _(bool)_ Whether the cookie is relevant for members of the site only.

**`$administrator_cookie`** _(bool)_ Whether the cookie is relevant for administrators only.

**`$type`** _(string)_ One of 'HTTP', 'LOCALSTORAGE', or 'API'.

**`$domain`** _(string|bool)_ Optional. Domain on which the cookie is set. Defaults to the current site URL.

## `wp_get_cookie_info`

Retrieve the cookie info for a specific cookie, or for all cookies registered with the Consent API.

### Parameters

**`$name`** _(string|bool)_ The cookie name. Defaults to `false` which returns all cookies.

### Return

_(array)_ An array of cookie info.