`activeSize()` - *version 1.0.0*<br><br>
Returns the number of active/non-expired chapter members.

## About
* **Input Parameters**: none.<br>
* **Return Type**: number - number of chapter members.

## Example
```js
const Chapter = require("acm-roster");

async function main() {
    // creating new client
    const client = new Chapter();
    try {
      // log in to chapters ACM account
      await client.login("acm-username", "acm-password");

      console.log("Number of active members: ", client.activeSize());
    } catch (err) {
      throw err;
    }
}
```