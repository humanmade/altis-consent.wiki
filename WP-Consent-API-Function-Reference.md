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