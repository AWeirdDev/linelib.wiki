## Table Of Contents
- [Client](#linelibclient)

# linelib.Client
```py
linelib.Client(
  channel_secret: str,
  channel_access_token: str,
  *args, **options: Any
)
```
| parameter            | type  | default    | description                                       |
|----------------------|-------|------------|---------------------------------------------------|
| channel_secret       | `str` | *required* | Channel secret.                                   |
| channel_access_token | `str` | *required* | Channel access token.                             |
| **options            | `Any` | `{}`       | See [Client Options →](#%EF%B8%8F-client-options) |

## ⚙️ Client Options
| option    | type    | description                                              | example                   |
|-----------|---------|----------------------------------------------------------|---------------------------|
| log_level | `level` | Sets the logger level of Flask.                          | `log_level=logging.ERROR` |
| show_logs | `bool`  | Show linelib logs?                                       | `show_logs=False`         |
| *         | `Any`   | Unnamed options for linelib, only for `app.run` options. | `threaded=True`           |