<!-- // Hide this content, but keep it because it might be worth looking at later
## `wp_consent_types`

An array of available consent types. Default consent types are `optin` and `optout`.

### Parameters

**`$consent_types`** _(array)_ An array of active consent types.

### Source

File: [`wp-consent-level-api/config.php`](https://github.com/rlankhorst/wp-consent-level-api/blob/master/config.php)

## `wp_consent_values`

An array of available consent values. Default consent values are `allow` and `deny`.

### Parameters

**`$consent_values`** _(array)_ An array of active consent values.

### Source

File: [`wp-consent-level-api/config.php`](https://github.com/rlankhorst/wp-consent-level-api/blob/master/config.php)

## `wp_consent_categories`

An array of available consent categories. Default list of categories is `functional`, `preferences`, `statistics`, `statistics-anonymous`, `marketing`.

### Parameters

**`$consent_categories`** _(array)_ An array of active consent categories.

### Source

File: [`wp-consent-level-api/config.php`](https://github.com/rlankhorst/wp-consent-level-api/blob/master/config.php)

### Example
```php
add_filter( 'wp_consent_categories', function( $categories ) {
    // Remove the 'preferences' category.
    unset( $categories['preferences'] );

    // Add a new consent category.
    $categories[] = 'experience-blocks';

    return $categories;
} );
```
// un-hide this because we use it -->
## `wp_get_consent_type`

The active consent type, e.g. `optin` or `optout`. Sets the consent type to be used on the site.   
**Note:** By default, Altis Consent sets this to `optin`.

### Parameters

**`$consent_type`** _(false|string)_ The consent type, defaults to `false`.

### Source

File: [`consent-api-js/inc/namespace.php`](https://github.com/humanmade/consent-api-js/blob/fork-source/inc/namespace.php)

### Example
```php
// Set the consent type to "optout".
add_filter( 'wp_get_consent_type', function () {
    return 'optout';
} );
```
<!-- // continue hiding stuff
## `wp_has_consent`

Whether a particular consent category is allowed.

### Parameters

**`$has_consent`** _(bool)_ Whether consent has been granted for the category.

**`$category`** _(string)_ The consent category being checked.

**`$requested_by`** _(false|string)_ If passed, the plugin checking for consent. Allows for specific plugins to block (or allow) consent.

### Source

File: [`wp-consent-level-api/api.php`](https://github.com/rlankhorst/wp-consent-level-api/blob/master/api.php)

## `wp_consent_api_cookie_expiration`

Consent cookie expiration in days¹.

¹ _The default for this value calls a function named `cookie_expiration_days`. The description in the source code appears to be inaccurate and this actually returns cookie expiration in days as opposed to seconds as documented. I've created an issue for this in the repository ([rlankhorst/wp-consent-level-api#52](https://github.com/rlankhorst/wp-consent-level-api/issues/52)) and a PR to fix ([rlankhorst/wp-consent-level-api#53](https://github.com/rlankhorst/wp-consent-level-api/pull/53))._

### Parameters

**`$cookie_expiration_days`** _(int)_ The cookie expiration in days.

### Source

File: [`wp-consent-level-api/api.php`](https://github.com/rlankhorst/wp-consent-level-api/blob/master/api.php)

## `wp_set_consent_type`

A consent category.

### Parameters

**`$category`** _(string)_ The consent category.

### Source

File: [`wp-consent-level-api/api.php`](https://github.com/rlankhorst/wp-consent-level-api/blob/master/api.php)

## `wp_set_consent_value`

A valid consent value.

### Parameters 

**`$value`** _(string)_ The consent value (either `allow`, `deny` or a custom value that's been created).

### Source

File: [`wp-consent-level-api/api.php`](https://github.com/rlankhorst/wp-consent-level-api/blob/master/api.php)

## `wp_consent_api_registered_{$plugin}`

A plugin registered with the consent API. Using this filter to add your plugin to the list allows [`consent_api_registered`](https://github.com/humanmade/altis-consent/wiki/WP-Consent-API-Function-Reference#consent_api_registered) checks to return `true` appropriately.

### Example

```php
// Register this plugin with the consent API.
add_filter( 'wp_consent_api_registered_' . plugin_basename( __FILE__ ), '__return_true' );
```

### Parameters

**`$registered`** _(bool)_ The registered state of the plugin.

### Source

File: [`wp-consent-level-api/api.php`](https://github.com/rlankhorst/wp-consent-level-api/blob/master/api.php)

## `wp_cookie_expiration`

Cookie expiration in days.

### Parameters

**`$cookie_expiration_days`** _(int)_ Cookie expiration in days. 

**Note:** This is set in Altis Consent by the [Cookie Expiration setting](https://github.com/humanmade/altis-consent/wiki/Privacy-Settings-page#cookie-expiration) and enforced by the [`register_cookie`](https://github.com/humanmade/altis-consent/wiki/Altis-Consent-Public-Functions#register_cookie) function. This filter should not be used directly.

### Source

File: [`wp-consent-level-api/config.php`](https://github.com/rlankhorst/wp-consent-level-api/blob/master/config.php)
// leave these last few, which are new, and we use them -->

## `wp_consent_api_waitfor_consent_hook`
When the consent type (`optin` or `optout`) can be set dynamically, we can tell plugins to wait in the javascript until the consent type has been determined.

###  Parameters

**`$wait_for_consent`** _(bool)_ Whether to wait until consent type has been determined.

### Source

File [`altis-consent-js/inc/namespace.php`](https://github.com/humanmade/consent-api-js/blob/fork-source/inc/namespace.php)

## `wp_consent_cookie_prefix`
The cookie name/prefix of the consent cookie that the preferences are stored in.

### Parameters

**`$prefix`** _(string)_ The consent cookie prefix.

### Source

File [`altis-consent-js/inc/namespace.php`](https://github.com/humanmade/consent-api-js/blob/fork-source/inc/namespace.php)