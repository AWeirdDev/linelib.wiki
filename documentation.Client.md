# Client
```py
linelib.Client(
  channel_secret: str,
  channel_access_token: str,
  *args,
  **options: Any
)
```
Represents a LINE Client.

| parameter            | type    | default    | Description    |
|----------------------|---------|------------|----------------|
| channel_secret       | `str`   | *Required* | Channel secret.|
| channel_access_token | `str`   | *Required* | Access token.  |

## Example
```py
from linelib import Client
client = Client('channel secret', 'channel access token')
```