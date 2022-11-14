`getExpiredMembers()` - *version 1.0.0*<br><br>
The `getExpiredMembers` method is used to return the list of expired members.

## About
* **Input Parameters**: none.<br>
* **Return Type**: object[] - on success, an array of member objects (if no matches then an empty array). On error, an error message.

## Example
```js
const Chapter = require("acm-roster");

async function main() {
    // creating new client
    const client = new Chapter();
    try {
      // log in to chapters ACM account
      await client.login("acm-username", "acm-password");

      const expired = client.getExpiredMembers();
      console.log("Expired Members: ", expired);
    } catch (err) {
      throw err;
    }
}
```