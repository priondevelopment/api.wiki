The following routes are available to connect to the API. These routes verify and authenticate API credentials/tokens.

By default, the base path for all API routes is `/api`. The base path can be customized in the [config file](https://github.com/priondevelopment/api/blob/master/src/config/prionapi.php#L23). The setting is called `base_path`.

### Routes

| Route | | Description |
|:----- |:-|:----------- |
| **/[base_path]/auth** | _(POST)_ | Exchange the public key for a one time auth token <br>Parameters: `public_key*` |
| **/[base_path]/once** | _(POST)_ | Use the public key, one time auth token, and hashed secret to create a token and refresh token <br>Paremeters: `public_key*` `token*` `secret*` `refresh` |
| **/[base_path]/refresh** | _(POST)_ | Use the refresh token and public key to create a new token and refresh token |
| **/[base_path/api/token/{token}** | _(GET)_ | Check the status of the token <br>Paremeters: `public_key*` `token*` |
| **/[base_path]/single** | _(POST)_ | Send public key to retrieve a token. This route is not available by default. To enable it, change the [config setting](https://github.com/priondevelopment/api/blob/master/src/config/prionapi.php#L27) to `double` <br>Paremeters: `public_key*` |

---

### Test Routes ONLY

These routes are only available on non-production servers.

| Route | | Description |
|:----- |:-| :----------- |
| **/[base_path/hash** | _(GET)_ | Using the token, create a hashed response for the `/api/once` request <br>Paremeters: `token*` |