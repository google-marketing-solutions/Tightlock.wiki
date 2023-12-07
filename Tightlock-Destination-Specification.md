Destinations are composed of two different sets of specifications: 

* **Configuration (or metadata)**: Provided as a JSON config (or through the Destination creation wizard at [1PD Scheduler](https://1pd-scheduler.dev). This set of fields consists of authentication, scope and description information that are used for all data sent through the destination at hand.

* **Data schema**: This is the actual data that is sent through the destination. Each row can have a different value of each one of these columns. Example datasets using corresponding schema can be found at the [sample_data folder](https://github.com/google-marketing-solutions/Tightlock/tree/main/sample_data)

# GA4MP

## Config

| Name | Type | Description |
|---|---|---|
| api_secret | str | An API SECRET generated in the Google Analytics UI. |
| payload_type | PayloadTypes | GA4 client type. |
| measurement_id | str | The measurement ID associated with a stream. Found in the Google Analytics UI. |
| firebase_app_id | str | The Firebase App ID. The identifier for a Firebase app. Found in the Firebase console. |
| non_personalized_ads | Optional[bool] | Set to true to indicate these events should not be used for personalized ads. |
| debug | Optional[bool] | Dry-run (validation mode). |
| user_properties | Optional[List[_KEY_VALUE_TYPE]] | The user properties for the measurement. |


## Data Schema

More information on [GA4 Measurement Protocol Documentation](https://developers.google.com/analytics/devguides/collection/protocol/ga4/sending-events?client_type=gtag)

### Common columns

| Column name          | Required | Description |
| -------------------- | -------- | ----------- |
| event_name           | true     | The name of the event being sent (one event per row) |
| user_id              | false    | Optional GA4 unique identifier for a user|
| timestamp_micros     | false    | Optional. A Unix timestamp (in microseconds) for the time to associate with the event. This should only be set to record events that happened in the past. This value can be overridden via user_property or event timestamps. Events can be backdated up to 3 calendar days based on the property's timezone.

### App-specific

| Column name     | Required | Description |
| --------------- | -------- | ----------- |
| app_instance_id | true     | A unique identifier for a Firebase app instance. |


### Web-specific

| Column name  | Required | Description |
| ------------ | -------- | ----------- |
| client_id    | true     | A unique identifier for a client. |

### Other fields

All other fields will be considered event parameters. For now, we only support the recommended parameters for each kind of event described below and documented [here](https://developers.google.com/analytics/devguides/collection/protocol/ga4/reference/events). 

```
  "achievement_id",
  "campaign",
  "campaign_id",
  "character",
  "content",
  "content_id",
  "content_type",
  "coupon",
  "creative_name",
  "creative_slot",
  "currency",
  "engagement_time_msec",
  "group_id",
  "item_id",
  "item_list_id",
  "item_list_name",
  "item_name",
  "items",
  "level",
  "medium",
  "method",
  "payment_type",
  "promotion_id",
  "promotion_name",
  "score",
  "search_term",
  "shipping",
  "shipping_tier",
  "source",
  "tax",
  "term",
  "transaction_id",
  "value",
  "virtual_currency_name",
  "session_id"
```

