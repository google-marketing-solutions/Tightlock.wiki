# Tightlock Data Schemas

Tightlock uses JSON configs with the following structure. These configs can be written directly in the JSON format or will be generated when using the Tightlock backend through the [1PD Scheduler](https://1pd-scheduler.dev) frontend.

```json
{
  "label": "",  # mandatory

  "value": {

    "external_connections": [], # ignored for now but mandatory

    "sources": {}, # sources map

    "destinations": {}, # destinations map

    "activations": [], # source+destination mapping list

    "secrets": {} # ignored for now but mandatory
  }
}
```

## Example source types

### Local File

```json
{
...
  "sources": {
    "example_local_file": {
      "name": "Example Local File",
      "type": "LOCAL_FILE",
      "location": "integration_test.csvh"
    }   
  },
...
}
```

### BigQuery

```json
{
...
  "sources": {
    "example_bigquery_table": {
      "name": "Example BQ Table",
      "type": "BIGQUERY",
      "credentials": "{\"type\": \"service_account\",...", # Full JSON credentials, optional for projects running on GCP
      "dataset": "bq_dataset_example_name",
      "table": "bq_table_example_name"
    }   
  },
...
}
```

## Example Destinations types

### GA4MP 
#### App (firebase)
```json
{
...
  "destinations": {
    "example_ga4_app": {
      "name": "Example GA4 App",
      "type": "GA4MP",
      "payload_type": "firebase",
      "api_secret": "fake_api_secret",
      "firebase_app_id": "fake_firebase_app_id",
      "non_personalized_ads": false, # optional, defaults to false
      "debug": false, # optional, defaults to false
      "user_properties": { # optional
        "customer_tier": {
          "value": "enterprise" 
        } 
      }
    }   
  },
...
}
```

#### Web (gtag)
```json
{
...
  "destinations": {
    "example_ga4_web": {
      "name": "Example GA4 Web",
      "type": "GA4MP",
      "payload_type": "gtag",
      "api_secret": "fake_api_secret",
      "measurement_id": "fake_measurement_id",
      "non_personalized_ads": false, # optional, defaults to false
      "debug": false, # optional, defaults to false
      "user_properties": { # optional
        "customer_tier": {
          "value": "freemium" 
        } 
      }
    }   
  },
...
}
```


## Full example config

```json
{
  "label": "Example BQ to GA4 App",
  "value": {
    "external_connections": [], 

    "sources": {
      "example_bigquery_table": {
        "type": "BIGQUERY",
        "dataset": "bq_dataset_example_name",
        "table": "bq_table_example_name"
      }
    },

    "destinations": {
      "example_ga4_app": {
        "type": "GA4MP",
        "payload_type": "firebase",
        "api_secret": "fake_api_secret",
        "firebase_app_id": "fake_firebase_app_id"
      }   
    },

    "activations": [
      {
        "name": "example_bq_to_ga4mp_app_event",
        "source": {
          "$ref": "#/sources/example_bigquery_table"
        },
        "destination": {
          "$ref": "#/destinations/example_ga4_app"
        },
        "schedule": "@weekly"
      }
    ], 

    "secrets": {},
  }
}
```
