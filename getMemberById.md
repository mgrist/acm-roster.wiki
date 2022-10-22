`getMemberById()` - *version 1.0.0*<br><br>
The `getMemberById` method is used to return specific member information based on their unique ACM ID.

## About
* **Input Parameters**: (string | number) - an ACM ID as a string or number.<br>
* **Return Type**: Promise<object | undefined> - On success, the member information in an object (or undefined if member not found) or an error message.
* **Important Note**: this method cannot be called before the login method.

## Example
```js
const Chapter = require("acm-roster");

async function main() {
    const client = new Chapter();

    try {
      // log in to ACM client
      await client.login("username", "password");

      // get members information
      const memberData = client.getMemberById("1234567");
      console.log(memberData.firstName, memberData.lastName);
    } catch (err) {
      console.log("-- Critical --");
      throw err;
    }
}

main()
```