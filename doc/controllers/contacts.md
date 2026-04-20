# Contacts

```php
$contactsController = $client->getContactsController();
```

## Class Name

`ContactsController`


# Get Contacts

Fetch a list of all contacts

**Response Data**\
Response parameters expected in contact object contained within the `data` field **array**:

| Field | Data Type | Description
| - | - | - |
| id | Integer | The customer's ID.
| email | String | The customer's email.
| origin_id | Integer | The customer's origin ID.
| is_member | Integer Flag | Determines whether or not the customer is a member already.
| created_at | String | A timestamp that represents when the customer was created.
| first_name | String | The customer's first name.
| last_name | String | The customer's last name.
| phone | String | The customer's phone unformatted.
| phone_key | String | The customer's phone. Digits only.
| is_sms_communication_enabled | Integer Flag | Determines whether or not the customer's sms communications is enabled.
| custom_fields | Array | Array of custom fields objects associated with this customer.
| custom_fields.\*.id | Integer | The custom field ID.
| custom_fields.\*.field_type_id | Integer | The custom field's field type ID.
| custom_fields.\*.name | String | The custom field name.
| custom_fields.\*.token_key | String | The custom field email token field.
| custom_fields.\*.is_multi | Integer Flag | Allow for multiple options to be selected.
| custom_fields.\*.options | Array | Array of option objects associated with the custom field.
| custom_fields.\*.options.\*.id | Integer | The option ID.
| custom_fields.\*.options.\*.value | String | The option value.
| custom_fields.\*.type_id | Integer | The custom field's type ID.
| addresses | Array | Array of addresses objects associated with this customer.
| addresses.\*.id | Integer | The ID.
| addresses.\*.uuid | String | The UUID of the address object.
| addresses.\*.first_name | String | The first name.
| addresses.\*.last_name | String | The last name.
| addresses.\*.email | String | The email.
| addresses.\*.phone | String | The phone unformatted.
| addresses.\*.phone_key | String | The phone. Digits only.
| addresses.\*.street | String | The street address. Address 1.
| addresses.\*.street_2 | String | The apartment, suite, unit number, or other address designation that is not part of the physical address. Address 2.
| addresses.\*.city | String | The city.
| addresses.\*.state | String | The state abbreviation.
| addresses.\*.zip | String | The zip.
| addresses.\*.is_default | Integer Flag | Determines whether or not the address is set to be as default address.
| addresses.\*.created_at | String | A timestamp that represents when the address was created.
| addresses.\*.updated_at | String | A timestamp that represents when the address was updated.
| addresses.\*.deleted_at | String | A timestamp that represents when the address was deleted.
| addresses.\*.country | String | The country abbreviation.
| addresses.\*.creator | Object | Object that contains data pertaining to the admin user that created the address.
| addresses.\*.creator.department_id | Integer | Department ID associated with the admin user.
| addresses.\*.creator.timezone | String | The admin user timezone.
| addresses.\*.creator.id | Integer | The admin user ID.
| addresses.\*.creator.is_active | Integer Flag | The admin user active status.
| addresses.\*.creator.name | String | The admin user name.
| addresses.\*.creator.email | String | The admin user email.
| addresses.\*.creator.call_center_provider_id | Integer | The call center provider ID associated with the admin user.
| addresses.\*.updator | Object | Object that contains data pertaining to the admin user that last updated the address.
| addresses.\*.updator.department_id | Integer | Department ID associated with the admin user.
| addresses.\*.updator.timezone | String | The admin user timezone.
| addresses.\*.updator.id | Integer | The admin user ID.
| addresses.\*.updator.is_active | Integer Flag | The admin user active status.
| addresses.\*.updator.name | String | The admin user name.
| addresses.\*.updator.email | String | The admin user email.
| addresses.\*.updator.call_center_provider_id | Integer | The call center provider ID associated with the admin user.
| notes | Array | Array of notes objects associated with this customer.
| notes.\*.id | Integer | The note ID.
| notes.\*.value | Integer | The note value.
| notes.\*.created_at | String | A timestamp that represents when the note was created.
| notes.\*.updated_at | String | A timestamp that represents when the note was updated.
| notes.\*.deleted_at | String | A timestamp that represents when the note was deleted.
| notes.\*.creator | Object | Object that contains data pertaining to the admin user that created the note.
| notes.\*.creator.department_id | Integer | Department ID associated with the admin user.
| notes.\*.creator.timezone | String | The admin user timezone.
| notes.\*.creator.id | Integer | The admin user ID.
| notes.\*.creator.is_active | Integer Flag | The admin user active status.
| notes.\*.creator.name | String | The admin user name.
| notes.\*.creator.email | String | The admin user email.
| notes.\*.creator.call_center_provider_id | Integer | The call center provider ID associated with the admin user.
| notes.\*.updator | Object | Object that contains data pertaining to the admin user that last updated the note.
| notes.\*.updator.department_id | Integer | Department ID associated with the admin user.
| notes.\*.updator.timezone | String | The admin user timezone.
| notes.\*.updator.id | Integer | The admin user ID.
| notes.\*.updator.is_active | Integer Flag | The admin user active status.
| notes.\*.updator.name | String | The admin user name.
| notes.\*.updator.email | String | The admin user email.
| notes.\*.updator.call_center_provider_id | Integer | The call center provider ID associated with the admin user.

```php
function getContacts(SearchCreatedAt $searchCreatedAt, string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `searchCreatedAt` | [`SearchCreatedAt`](../../doc/models/search-created-at.md) | Query, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetContacts`](../../doc/models/get-contacts.md).

## Example Usage

```php
$searchCreatedAt = Liquid error: Value cannot be null. (Parameter 'key');

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$contactsController = $client->getContactsController();
$apiResponse = $contactsController->getContacts(
    $searchCreatedAt,
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetContacts:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

