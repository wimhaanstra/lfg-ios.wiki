## Request info
| Details | |
|-----|-------------------------------------|
| URL | https://lfg.pub/api/v2/activity/[permalink] |
| Method | POST |
| Notes | The `[permalink]` in the URL should be replaced with a permalink of a game fetched with [Fetch games list](https://github.com/depl0y/lfg-ios/wiki/Fetch-games-list) |

Creating a request for a game is almost the same as filtering, but there are some differences.

## Parameters
To create a request, you need to supply parameters for **EVERY** field the game has.

### Static fields
Static fields are fields that aren't in the configuration of the game

| Parameter | Description |
|-----------|-------------|
| lfg | `true` for a LFG request, `false` for **LFM**. |
| group | The **internal identifier** of the group/platform you want to filter on. |
| language | The **internal identifier** of the language. |
| username | The username the user specified for the group/platform. |

### Dynamic fields
Every field that is in the game configuration, contains a `permalink` property. The permalink is the name of the parameter in this request. The value should be supplied as defined in the [Datatypes](https://github.com/depl0y/lfg-ios/wiki/Datatypes) page.

## Results
When the request is created successfully, the response will be as follows:

```
{
  "id": "00000000-0000-0000-0000-000000000000",
  "logged_in": false
}
```