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

## `wp_get_consent_type`

The active consent type, e.g. `optin` or `optout`. Sets the consent type to be used on the site.

### Parameters

**`$consent_type`** _(false|string)_ The consent type, defaults to `false`.

### Source

File: [`wp-consent-level-api/api.php`](https://github.com/rlankhorst/wp-consent-level-api/blob/master/api.php)

## `wp_has_consent`

Whether a particular consent category is allowed.

### Parameters

**`$has_consent`** _(bool)_ Whether consent has been granted for the category.

**`$category`** _(string)_ The consent category being checked.

**`$requested_by`** _(false|string)_ If passed, the plugin checking for consent. Allows for specific plugins to block (or allow) consent.

### Source

File: [`wp-consent-level-api/api.php`](https://github.com/rlankhorst/wp-consent-level-api/blob/master/api.php)
