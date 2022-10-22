`reloadMembers()` - _version 1.0.0_<br><br>

The `reloadMembers` method updates the member list with the most recent roster data from your chapter. This is useful when recent changes may have been made to the roster (e.g. members have been added or removed) and you want to ensure the member list data is up-to-date.

## About
* **Input Parameters**: none.<br>
* **Return Type**: promise - on success, the updated member list is returned in an array of objects, and on failure an error message.
* **Async**: yes - this method utilizes an external API call to the ACM servers, so this is an async function that returns a promise.
* **Important Note**: this method cannot be called before the login method. It may take a few seconds to execute due to latency with the ACM servers.

## Example
```js
const Chapter = require("acm-roster");

async function main() {
    const client = new Chapter();

    try {
      // log in to ACM client, store members in variable
      var memberList = await client.login("username", "password");

    ...
    ...
    ...

      // update memberList with most recent roster data
      memberList = await client.reloadMembers();
    } catch (err) {
      console.log("-- Critical Error --");
      throw err;
    }
}
```