<details>
    <summary><h3>Table Of Contents</h3></summary>
    <div>

- [Client](#linelibclient)
  - [Parameters](#client---parameters)
    - [Client Options](#%EF%B8%8F-client-options)
  - [Attributes](#client---attributes)
  - [Methods](#client---methods)
    - [createEvents](#clientcreateevents)

    </div>
</details>

***

# linelib.Client
```py
linelib.Client(
  channel_secret: str,
  channel_access_token: str,
  *args, **options: Any
)
```
Represents a LINE Official Account (Client).

## Client - Parameters
| parameter            | type  | default    | description                                       |
|----------------------|-------|------------|---------------------------------------------------|
| channel_secret       | `str` | *required* | Channel secret.                                   |
| channel_access_token | `str` | *required* | Channel access token.                             |
| **options            | `Any` | `{}`       | See [Client Options →](#%EF%B8%8F-client-options) |

### ⚙️ Client Options
| option    | type    | description                                      | example                   |
|-----------|---------|--------------------------------------------------|---------------------------|
| log_level | `level` | Sets the logger level of Flask.                  | `log_level=logging.ERROR` |
| show_logs | `bool`  | Show linelib logs?                               | `show_logs=False`         |
| *         | `Any`   | Unnamed for linelib, only for `app.run` options. | `threaded=True`           |

## Client - Attributes
- **CS** : `str` - Channel secret.
- **CAT** : `str` - Channel access token.
- **app** : `Flask` - (Running) Flask application. Note that it has been used `CORS(app)`
- **headers** : `dict` - Headers for requests.
- **loop** : `Loop`- Asyncio event loop.
- **_EVENTS**[*](#undefined) : `dict`- Saved event handlers.
- **_VALID_EVENTS**[*](#undefined) : `list` - _Current_ valid events.

> [`*`](#undefined) - These attributes should not be overwritten or deleted by the user.

## Client - Methods
### Client.createEvents
```py
def createEvents(
  name: str,
  obj: type
) -> None
```
Save the provided content to [`Client._EVENTS`](#client---attributes).

#### Client.createEvents - Parameters
| parameter | type   | default    | description      |
|-----------|--------|------------|------------------|
| name      | `str`  | *required* | Event name.      |
| obj       | `type` | *required* | An event object. |

### Client.emitEvents
```py
def emitEvents(
  name: str,
  *args: Any,
  **kwargs: Any
) -> None
```
Runs the events inside [`Client._EVENTS`](#client---attributes).

#### Client.emitEvents - Parameters
| parameter       | type  | default    | description                                  |
|-----------------|-------|------------|----------------------------------------------|
| name            | `str` | *required* | The event name.                              |
| *args, **kwargs | `Any` | `()`, `{}` | Any arguments to add for the event handlers. |