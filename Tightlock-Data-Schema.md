These schemas refer to the actual data being sent to the APIs, stored in your data source of choice.

# GA4MP

More information on [GA4 Measurement Protocol Documentation](https://developers.google.com/analytics/devguides/collection/protocol/ga4/sending-events?client_type=gtag)

## Common columns

| Column name          | Required | Description |
| -------------------- | -------- | ----------- |
| event_name           | true     | The name of the event being sent (one event per row) |
| user_id              | false    | Optional GA4 unique identifier for a user|

## App-specific

| Column name     | Required | Description |
| --------------- | -------- | ----------- |
| app_instance_id | true     | A unique identifier for a Firebase app instance. |


## Web-specific

| Column name  | Required | Description |
| ------------ | -------- | ----------- |
| client_id    | true     | A unique identifier for a client. |

