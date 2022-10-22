`getNonSubscribers()` - *version 1.0.0*<br><br>
The `getNonSubscribers` method is used to return the list of members that are not paying for the subscription to ACM.

## About
* **Input Parameters**: none.<br>
* **Return Type**: Promise<object[]> - on success, an array of member objects (if no matches then an empty array). On error, an error message.
* **Important Note**: this method cannot be called before the login method.

## Example
```js
const Chapter = require("acm-roster");

async function main() {
    // creating new client
    const client = new Chapter();
    try {
      // log in to chapters ACM account
      await client.login("acm-username", "acm-password");

      const nonSubs = client.getNonSubscribers();
      if (nonSubs.length === 0)
        console.log("great job!");
    } catch (err) {
      throw err;
    }
}
```