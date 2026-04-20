# Notes

```php
$notesController = $client->getNotesController();
```

## Class Name

`NotesController`

## Methods

* [GET History Notes](../../doc/controllers/notes.md#get-history-notes)
* [GET History Notes Single Order](../../doc/controllers/notes.md#get-history-notes-single-order)


# GET History Notes

Query method to GET history notes added between a given period of time. MAX time is 30 days. Results will be paginated.

**Response Data**\
Response parameters expected in each History Note object contained within the `data` field **array**:

| Field                                   | Data Type    | Description                            |
| --------------------------------------- | ------------ | -------------------------------------- |
| order_id                             | Integer       | The History Note ID.                          |
| message                             | Integer       | The History Note message.                          |
| created_at                             | Object       | Contains details of when the History Note was created.                          |
| created_at.date                             | String       | A timestamp when the History Note was created.                          |
| created_at.timezone_type                             | Integer       | The timezone type number where the History Note was created.                          |
| created_at.timezone                             | String       | 	The name of the timezone where the History Note was created.                          |
| author                             | Integer       | The History Note author ID.                          |
| type_name                             | String       | The History Note type name.

```php
function getHistoryNotes(string $startAt, string $endAt, string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `startAt` | `string` | Query, Required | - |
| `endAt` | `string` | Query, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetHistoryNotes`](../../doc/models/get-history-notes.md).

## Example Usage

```php
$startAt = '2021-08-01 23:59:59';

$endAt = '2021-08-30 00:00:00';

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$notesController = $client->getNotesController();
$apiResponse = $notesController->getHistoryNotes(
    $startAt,
    $endAt,
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetHistoryNotes:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "status": "SUCCESS",
  "current_page": 1,
  "data": [
    {
      "order_id": 23811,
      "message": "Adding a new note to this order via order_update method - Testing if API Company Name is populated",
      "created_at": {
        "date": "2018-11-19 17:20:09.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999998,
        "is_active": 1,
        "name": "Lime Light CRM API",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Added Notes"
    },
    {
      "order_id": 23811,
      "message": "Adding a new note to this order via order_update method - Testing if API Company Name is populated",
      "created_at": {
        "date": "2018-11-19 17:20:46.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999998,
        "is_active": 1,
        "name": "Lime Light CRM API",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Added Notes"
    },
    {
      "order_id": 24983,
      "message": "Changed recurring date on product 259 from 12/30/2018 to 03/30/2019",
      "created_at": {
        "date": "2018-11-15 18:37:57.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 1,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Changed Recurring Date"
    },
    {
      "order_id": 25212,
      "message": "Successfully updated Billing Model to 132 for Product 103 API User wordpress. Order now bills every 90 days due to this update",
      "created_at": {
        "date": "2018-11-15 18:39:31.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999998,
        "is_active": 1,
        "name": "Lime Light CRM API",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Billing Model updated for a subscription order"
    },
    {
      "order_id": 25212,
      "message": "Changed recurring date on product 103 from 12/31/2018 to 03/31/2019",
      "created_at": {
        "date": "2018-11-15 18:39:33.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 1,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Changed Recurring Date"
    },
    {
      "order_id": 25222,
      "message": "Successfully updated Billing Model to 132 for Product 101 API User wordpress. Order now bills every 90 days due to this update",
      "created_at": {
        "date": "2018-11-20 17:25:59.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999998,
        "is_active": 1,
        "name": "Lime Light CRM API",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Billing Model updated for a subscription order"
    },
    {
      "order_id": 25723,
      "message": "Successfully updated Billing Model to 138 for Product 166 API User wordpress. Order now bills on the 11th day of the month due to this update",
      "created_at": {
        "date": "2018-11-15 18:38:35.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999998,
        "is_active": 1,
        "name": "Lime Light CRM API",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Billing Model updated for a subscription order"
    },
    {
      "order_id": 25723,
      "message": "Changed recurring date on product 166 from 11/02/2018 to 12/11/2018",
      "created_at": {
        "date": "2018-11-15 18:38:38.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 1,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Changed Recurring Date"
    },
    {
      "order_id": 25723,
      "message": "Successfully updated Billing Model to 136 for Product 166 API User wordpress. Order now bills every 365 days due to this update",
      "created_at": {
        "date": "2018-11-15 18:38:48.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999998,
        "is_active": 1,
        "name": "Lime Light CRM API",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Billing Model updated for a subscription order"
    },
    {
      "order_id": 25723,
      "message": "Changed recurring date on product 166 from 12/11/2018 to 12/11/2019",
      "created_at": {
        "date": "2018-11-15 18:38:51.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 1,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Changed Recurring Date"
    },
    {
      "order_id": 25723,
      "message": "Successfully updated Billing Model to 138 for Product 166 API User wordpress. Order now bills on the 11th day of the month due to this update",
      "created_at": {
        "date": "2018-11-15 18:38:59.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999998,
        "is_active": 1,
        "name": "Lime Light CRM API",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Billing Model updated for a subscription order"
    },
    {
      "order_id": 25723,
      "message": "Changed recurring date on product 166 from 12/11/2019 to 01/11/2020",
      "created_at": {
        "date": "2018-11-15 18:39:02.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 1,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Changed Recurring Date"
    },
    {
      "order_id": 25723,
      "message": "28920",
      "created_at": {
        "date": "2018-11-28 13:05:42.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 1,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 25723,
      "message": "28920",
      "created_at": {
        "date": "2018-11-28 13:05:42.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 1,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Forced Subscription (Approved)"
    },
    {
      "order_id": 25725,
      "message": "Changed recurring date on product 166 from 12/02/2018 to 01/01/2019",
      "created_at": {
        "date": "2018-11-15 18:25:23.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 1,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Changed Recurring Date"
    },
    {
      "order_id": 25725,
      "message": "Successfully updated Billing Model to 136 for Product 166 API User wordpress. Order now bills every 365 days due to this update",
      "created_at": {
        "date": "2018-11-15 18:38:22.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999998,
        "is_active": 1,
        "name": "Lime Light CRM API",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Billing Model updated for a subscription order"
    },
    {
      "order_id": 25725,
      "message": "Changed recurring date on product 166 from 01/01/2019 to 01/01/2020",
      "created_at": {
        "date": "2018-11-15 18:38:26.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 1,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Changed Recurring Date"
    },
    {
      "order_id": 25725,
      "message": "Changed recurring date on product 166 from 01/01/2020 to 12/31/2020",
      "created_at": {
        "date": "2018-11-20 17:25:33.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 1,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Changed Recurring Date"
    },
    {
      "order_id": 25725,
      "message": "Successfully updated Billing Model to 4 for Product 166 API User wordpress. Order now bills on the 1st day of the month due to this update",
      "created_at": {
        "date": "2018-11-20 17:25:37.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999998,
        "is_active": 1,
        "name": "Lime Light CRM API",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Billing Model updated for a subscription order"
    },
    {
      "order_id": 25725,
      "message": "Recurring product updated to Product 166 for Product 166 by API User wordpress",
      "created_at": {
        "date": "2018-11-28 12:36:10.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999998,
        "is_active": 1,
        "name": "Lime Light CRM API",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Product updated for a subscription order"
    },
    {
      "order_id": 25725,
      "message": "Recurring product updated to Product 166 for Product 166 by API User wordpress",
      "created_at": {
        "date": "2018-11-28 12:37:35.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999998,
        "is_active": 1,
        "name": "Lime Light CRM API",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Product updated for a subscription order"
    },
    {
      "order_id": 25725,
      "message": "28917",
      "created_at": {
        "date": "2018-11-28 12:59:12.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 1,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 25725,
      "message": "28917",
      "created_at": {
        "date": "2018-11-28 12:59:12.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 1,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Forced Subscription (Approved)"
    },
    {
      "order_id": 25766,
      "message": "stop",
      "created_at": {
        "date": "2018-12-03 15:13:27.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 1,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 25766,
      "message": "hold",
      "created_at": {
        "date": "2018-12-03 15:13:27.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 1,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 25767,
      "message": "stop",
      "created_at": {
        "date": "2018-12-03 15:13:27.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 1,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 25767,
      "message": "hold",
      "created_at": {
        "date": "2018-12-03 15:13:27.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 1,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26054,
      "message": "28136",
      "created_at": {
        "date": "2018-11-15 00:00:23.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26062,
      "message": "28137",
      "created_at": {
        "date": "2018-11-15 00:00:27.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26068,
      "message": "28114",
      "created_at": {
        "date": "2018-11-14 00:01:42.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26289,
      "message": "27879",
      "created_at": {
        "date": "2018-11-10 00:00:12.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26290,
      "message": "27880",
      "created_at": {
        "date": "2018-11-10 00:00:15.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26295,
      "message": "27881",
      "created_at": {
        "date": "2018-11-10 00:00:19.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26300,
      "message": "28138",
      "created_at": {
        "date": "2018-11-15 00:00:31.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26305,
      "message": "27882",
      "created_at": {
        "date": "2018-11-10 00:00:23.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26308,
      "message": "27883",
      "created_at": {
        "date": "2018-11-10 00:00:27.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26309,
      "message": "27884",
      "created_at": {
        "date": "2018-11-10 00:00:32.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26311,
      "message": "27885",
      "created_at": {
        "date": "2018-11-10 00:00:37.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26312,
      "message": "27886",
      "created_at": {
        "date": "2018-11-10 00:00:40.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26313,
      "message": "27887",
      "created_at": {
        "date": "2018-11-10 00:00:42.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26328,
      "message": "27904",
      "created_at": {
        "date": "2018-11-11 00:00:49.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26329,
      "message": "27905",
      "created_at": {
        "date": "2018-11-11 00:00:54.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26330,
      "message": "27906",
      "created_at": {
        "date": "2018-11-11 00:00:58.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26331,
      "message": "27907",
      "created_at": {
        "date": "2018-11-11 00:01:02.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26332,
      "message": "27908",
      "created_at": {
        "date": "2018-11-11 00:01:06.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26333,
      "message": "27909",
      "created_at": {
        "date": "2018-11-11 00:01:09.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26343,
      "message": "27910",
      "created_at": {
        "date": "2018-11-11 00:01:13.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26344,
      "message": "27911",
      "created_at": {
        "date": "2018-11-11 00:01:16.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26376,
      "message": "28139",
      "created_at": {
        "date": "2018-11-15 00:00:35.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26387,
      "message": "28140",
      "created_at": {
        "date": "2018-11-15 00:00:39.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26396,
      "message": "28141",
      "created_at": {
        "date": "2018-11-15 00:00:45.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26400,
      "message": "28142",
      "created_at": {
        "date": "2018-11-15 00:00:50.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26414,
      "message": "28143",
      "created_at": {
        "date": "2018-11-15 00:00:55.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26415,
      "message": "28144",
      "created_at": {
        "date": "2018-11-15 00:01:01.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26417,
      "message": "28984",
      "created_at": {
        "date": "2018-11-30 00:02:37.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26420,
      "message": "28145",
      "created_at": {
        "date": "2018-11-15 00:01:07.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26444,
      "message": "28146",
      "created_at": {
        "date": "2018-11-15 00:01:11.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26451,
      "message": "28147",
      "created_at": {
        "date": "2018-11-15 00:01:17.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26454,
      "message": "28148",
      "created_at": {
        "date": "2018-11-15 00:01:21.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26467,
      "message": "28149",
      "created_at": {
        "date": "2018-11-15 00:01:26.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26470,
      "message": "28150",
      "created_at": {
        "date": "2018-11-15 00:01:30.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26512,
      "message": "28217",
      "created_at": {
        "date": "2018-11-16 00:01:40.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26513,
      "message": "28197",
      "created_at": {
        "date": "2018-11-16 00:00:19.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26561,
      "message": "28246",
      "created_at": {
        "date": "2018-11-18 00:00:27.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26564,
      "message": "28247",
      "created_at": {
        "date": "2018-11-18 00:00:31.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26569,
      "message": "28248",
      "created_at": {
        "date": "2018-11-18 00:00:36.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26588,
      "message": "28249",
      "created_at": {
        "date": "2018-11-18 00:00:40.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26597,
      "message": "hold",
      "created_at": {
        "date": "2018-11-21 00:00:09.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26605,
      "message": "28251",
      "created_at": {
        "date": "2018-11-18 00:00:49.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26712,
      "message": "28423",
      "created_at": {
        "date": "2018-11-21 00:00:52.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26727,
      "message": "28985",
      "created_at": {
        "date": "2018-11-30 00:02:41.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26730,
      "message": "28424",
      "created_at": {
        "date": "2018-11-21 00:00:56.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26732,
      "message": "28425",
      "created_at": {
        "date": "2018-11-21 00:01:01.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26743,
      "message": "28507",
      "created_at": {
        "date": "2018-11-22 00:00:58.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26744,
      "message": "28508",
      "created_at": {
        "date": "2018-11-22 00:01:02.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26745,
      "message": "28509",
      "created_at": {
        "date": "2018-11-22 00:01:06.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26746,
      "message": "28510",
      "created_at": {
        "date": "2018-11-22 00:01:10.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26747,
      "message": "28511",
      "created_at": {
        "date": "2018-11-22 00:01:13.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26749,
      "message": "28512",
      "created_at": {
        "date": "2018-11-22 00:01:17.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26777,
      "message": "28513",
      "created_at": {
        "date": "2018-11-22 00:01:20.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26781,
      "message": "28514",
      "created_at": {
        "date": "2018-11-22 00:01:23.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26786,
      "message": "28515",
      "created_at": {
        "date": "2018-11-22 00:01:25.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26789,
      "message": "28516",
      "created_at": {
        "date": "2018-11-22 00:01:28.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26807,
      "message": "28517",
      "created_at": {
        "date": "2018-11-22 00:01:30.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26810,
      "message": "28518",
      "created_at": {
        "date": "2018-11-22 00:01:31.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26812,
      "message": "28519",
      "created_at": {
        "date": "2018-11-22 00:01:33.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26815,
      "message": "28520",
      "created_at": {
        "date": "2018-11-22 00:01:35.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26818,
      "message": "28521",
      "created_at": {
        "date": "2018-11-22 00:01:37.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26820,
      "message": "28522",
      "created_at": {
        "date": "2018-11-22 00:01:39.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26821,
      "message": "28523",
      "created_at": {
        "date": "2018-11-22 00:01:41.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26822,
      "message": "28524",
      "created_at": {
        "date": "2018-11-22 00:01:43.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26823,
      "message": "28525",
      "created_at": {
        "date": "2018-11-22 00:01:45.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26827,
      "message": "28526",
      "created_at": {
        "date": "2018-11-22 00:01:47.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26830,
      "message": "28527",
      "created_at": {
        "date": "2018-11-22 00:01:49.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26832,
      "message": "28528",
      "created_at": {
        "date": "2018-11-22 00:01:51.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26868,
      "message": "28546",
      "created_at": {
        "date": "2018-11-23 00:00:28.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26869,
      "message": "28547",
      "created_at": {
        "date": "2018-11-23 00:00:32.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26881,
      "message": "28566",
      "created_at": {
        "date": "2018-11-24 00:00:44.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26882,
      "message": "28567",
      "created_at": {
        "date": "2018-11-24 00:00:49.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    },
    {
      "order_id": 26887,
      "message": "28568",
      "created_at": {
        "date": "2018-11-24 00:00:54.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Started Recurring"
    }
  ],
  "first_page_url": "https://dnvbdemo.sticky.io/api/v2/orders/histories?page=1",
  "from": 1,
  "last_page": 40,
  "last_page_url": "https://dnvbdemo.sticky.io/api/v2/orders/histories?page=40",
  "next_page_url": "https://dnvbdemo.sticky.io/api/v2/orders/histories?page=2",
  "path": "https://dnvbdemo.sticky.io/api/v2/orders/histories",
  "per_page": 100,
  "prev_page_url": null,
  "to": 100,
  "total": 3993
}
```


# GET History Notes Single Order

Retrieve all history notes for a given Order ID. Results will be paginated.

**Response Data**\
Response parameters expected in each History Note object contained within the `data` field **array**:

| Field                                   | Data Type    | Description                            |
| --------------------------------------- | ------------ | -------------------------------------- |
| order_id                             | Integer       | The History Note ID.                          |
| message                             | Integer       | The History Note message.                          |
| created_at                             | Object       | Contains details of when the History Note was created.                          |
| created_at.date                             | String       | A timestamp when the History Note was created.                          |
| created_at.timezone_type                             | Integer       | The timezone type number where the History Note was created.                          |
| created_at.timezone                             | String       | 	The name of the timezone where the History Note was created.                          |
| author                             | Integer       | The History Note author ID.                          |
| type_name                             | String       | The History Note type name.                          |

```php
function getHistoryNotesSingleOrder(string $domain, string $v2Ext, string $orderId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `orderId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetHistoryNotesSingleOrder`](../../doc/models/get-history-notes-single-order.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$orderId = 'order_id6';

$notesController = $client->getNotesController();
$apiResponse = $notesController->getHistoryNotesSingleOrder(
    $domain,
    $v2Ext,
    $orderId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetHistoryNotesSingleOrder:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "status": "SUCCESS",
  "current_page": 1,
  "data": [
    {
      "order_id": 27871,
      "message": "demoapi",
      "created_at": {
        "date": "2018-11-09 09:37:59.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 1000001,
        "is_active": 1,
        "name": "demoapi",
        "email": "demoapi@limelightcrm.com"
      },
      "type_name": "Created Order (API)"
    },
    {
      "order_id": 27871,
      "message": "Successful gift order. Recipient email: gift@email.com",
      "created_at": {
        "date": "2018-11-09 09:37:59.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Added recipient email"
    },
    {
      "order_id": 27871,
      "message": "This is a test order using new_order",
      "created_at": {
        "date": "2018-11-09 09:37:59.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "author": {
        "id": 999998,
        "is_active": 1,
        "name": "Lime Light CRM API",
        "email": "admin@limelightcrm.com"
      },
      "type_name": "Added Notes"
    }
  ],
  "first_page_url": "https://dnvbdemo.sticky.io/api/v2/orders/27871/histories?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "https://dnvbdemo.sticky.io/api/v2/orders/27871/histories?page=1",
  "next_page_url": null,
  "path": "https://dnvbdemo.sticky.io/api/v2/orders/27871/histories",
  "per_page": 100,
  "prev_page_url": null,
  "to": 3,
  "total": 3
}
```

