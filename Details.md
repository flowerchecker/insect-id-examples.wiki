There is a list of additional information about insects you can get in response of the [`/identification`](https://github.com/flowerchecker/Insect-id-API/wiki/Insect-identification) or [`/identification/<access_token>`](https://github.com/flowerchecker/Insect-id-API/wiki/Retrieve-identification) request.
To get specific information, include strings listed below in the list of `details` parameter.

If you want to get, for example, *common names*, *rank* and *URL* of the suggested insects, this should be in your request: `"details": ["common_names", "url", "rank"]`.

All provided details will be in English. If you are interested in another specific language, let us know at [support@mlapi.ai](mailto:support@mlapi.ai).

**Insect.id API provides following details:**
* [common names](https://github.com/flowerchecker/Insect-id-API/wiki/Details/#common-names)
* [rank](https://github.com/flowerchecker/Insect-id-API/wiki/Details/#rank)
* [taxonomy](https://github.com/flowerchecker/Insect-id-API/wiki/Details/#taxonomy)
* [URL](https://github.com/flowerchecker/Insect-id-API/wiki/Details/#url) 
* [iNaturalist species ID](https://github.com/flowerchecker/Insect-id-API/wiki/Details/#inaturalist-species-id) 
* [GBIF species ID](https://github.com/flowerchecker/Insect-id-API/wiki/Details/#gbif-species-id) 

## Common names
`"details": ["common_names"]`

The response contains a list of strings with common names of the insects.

Output example:
```JSON
"common_names": ["European stag beetle", "greater stag beetle"]
```

## Rank
`"details": ["rank"]`

The response contains a string with the taxonomic rank of the suggested class.

Output example:
```JSON
"rank": "rank": "species"
```

## Taxonomy
`"details": ["taxonomy"]`

The response contains a list of strings with the scientific taxonomy.

Output example:
```JSON
"taxonomy": {
      "phylum": "Arthropoda",
      "class": "Insecta",
      "order": "Coleoptera",
      "family": "Lucanidae",
      "genus": "Lucanus"
}
```
## Url
`"details": ["url"]`

The response contains a string with the link to the page with the plant profile (usually Wikipedia or Google).

Output example:
```JSON
"url": "https://en.wikipedia.org/wiki/Lucanus_cervus"
```
## iNaturalist species ID
`"details": ["inaturalist_id"]`

The response contains a string with the id number from [iNaturalist](https://www.inaturalist.org/). 

Output example:
```JSON
"inaturalist_id": "61749"
```
## GBIF species ID
`"details": ["gbif_id"]`

The response contains a string with the id number from [GBIF](https://www.gbif.org/). 

Output example:
```JSON
"gbif_id": "5743122"
```