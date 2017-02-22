## Request info
| Details | |
|-----|-------------------------------------|
| URL | https://lfg.pub/api/v2/activity/[permalink]/query |
| Method | GET |
| Notes | The `[permalink]` in the URL should be replaced with a permalink of a game fetched with [Fetch games list](https://github.com/depl0y/lfg-ios/wiki/Fetch-games-list). |

## Parameters
If you don't supply any parameters, the query will return page 1, with 10 results. But you probably want to query a bit more specific.

| Parameter | Description |
|-----------|-------------|
| page | The page of the results you want to request. |
| per_page | The amount of items per page you want to return. |
| group | The **internal identifier** of the group/platform you want to filter on. |
| language | The **internal identifier** of the language. |
| lf_mode | This should be `lfg` or `lfm`. If you want both, just remove the parameter. |

**Important** You can also filter on the fields specified in the in the [configuration](https://github.com/depl0y/lfg-ios/wiki/Get-game-configuration) of the game. You can add the `id` of the field , together with the value you want to filter on.

See the table below for a datatype -> value mapping:

| Datatype | Parameter value |
|----------|-----------------|
| number | Integer value |
| boolean | `true` or `false` |
| option | The `id` of the option |

More *might* follow.

## Results
This will return the field configuration for the specified game.