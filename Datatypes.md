Currently the fields in LFG Pub support the following datatypes, not all of them are used at the moment.

| Datatype | Description | Value in request |
|----------|-------------|------------------|
| number | A number within a specified range. This is always an Integer | Integer |
| boolean | A boolean, displayed as a checkbox | `true` or `false` |
| option | A defined list of options, the user can choose from | The `id` of the option |
| string | A single line text | String |
| text | A multi line text | String |
| url | A link to an internet page | String |
| image | A link to an image hosted somewhere | String |
| datetime | A datetime object | JSON formatted date |
| date | A date object | JSON formatted date |
| location | A location object, containing a `latitude' and `longitude' property | coming later |