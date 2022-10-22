`login(username, password)` - *version 1.0.0*<br><br>
The `login` method logs your client into the ACM Admin Panel, where you will be able to access your ACM Chapter's membership list. After logging you into ACM, the login method preemptively loads and parses your roster into objects for future method calls to use. The login method should be the first method you call before invoking any other methods in this library.<br><br>

**NOTE:** This method takes several seconds to execute due to the API call to the ACM servers.

## About
* **Input Parameters**: (string, string) - two strings are needed for the input, which is the _username and password_ used to log in to your ACM chapters admin account. You should enter them in that respective order (username then password).<br>
* **Return Type**: promise - on success, the full member list is returned in an array of objects, and on failure an error message. If all you need is the full member list, then you only need to use the login and maybe the reload method.
* **Async**: yes - this method utilizes an external API call to the ACM servers, so this is an async function that returns a promise.

## Example
```js
const Chapter = require("acm-roster");

async function main() {
    const client = new Chapter();
    try {
      // log in to ACM client, store members in variable
      const memberList = await client.login("username", "password");

      // or if you don't need the complete member list
      await client.login("username", "password");
    } catch (err) {
      console.log("-- Critical --");
      throw err;
    }
}
```
## Advice
It is highly recommended that you do not put your username and password as inline plaintext when using the login method, especially if the code will be on public servers. Instead, you could create a _config.json_ or _.env_ file to hold your username and password and import them into your project.