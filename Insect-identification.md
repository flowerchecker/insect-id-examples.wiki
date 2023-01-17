_Send us insect photos and get the JSON result with species suggestions._

See the Insect.id API [product page](https://mlapi.ai/insect-id/) for more info.

# Request

Endpoint:
- ```https://insect.mlapi.ai/api/v1/identification```

Request method:
- POST

Required parameters:
- **`images`** - **a list** of one or more images of the plant you want to identify (images should be encoded as strings in Base64)

Optional POST parameters:
- `latitude` - geographic coordinate (float) - increases the identification accuracy
- `longitude` - geographic coordinate (float) - increases the identification accuracy
- `similar_images` - boolean - request similar images of the suggested taxons
- `custom_id` - unique identifier you can set for your purpose (int) - can be used for handling network connection errors

Optional GET parameters:
- `plant_details` - strings separated by comma (e.g., "common_names,gbif_id"),
  that determines which information about the suggested taxons will be included
  in the response, see the list of available plant details:
  - common_names
  - taxonomy
  - url
  - gbif_id
  - inaturalist_id
  - rank
- `language` - languages codes (ISO 639-1) separated by a comma (e.g., "en,de") used for language-dependent details (default "en")
- `async` - make asynchronous call

# Response example

The result in the JSON format representing the identification object with the following content:
- `access_token`
- `model_version`
- `custom_id`
- `input`
- `result`:
- `status` - `CREATED`, `COMPLETED`, or `FAILED`
- `sla_compliant_client` - boolean
- `sla_compliant_system` - boolean
- `created` - datetime
- `completed` - datetime

See the **[JSON response example](https://github.com/flowerchecker/Insect-id-API/blob/main/response_create_identification.json).**