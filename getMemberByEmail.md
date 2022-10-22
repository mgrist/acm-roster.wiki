`getMemberByEmail()` - *version 1.0.0*<br><br>
The `getMemberByEmail` method is used to return specific member information based on their Email linked with their ACM account.

## About
* **Input Parameters**: string - an email address.<br>
* **Return Type**: Promise<object | undefined> - On success, the member information in an object (or undefined if member not found) or an error message.

## Example
```js
const Chapter = require("acm-roster");

async function main() {
    const client = new Chapter();

    try {
      // log in to ACM client
      await client.login("username", "password");

      // get members information
      const memberData = client.getMemberByEmail("test@email.com");

      if (!memberData) {
        console.log("no member found with that email");
      } else {
        console.log(memberData.firstName, memberData.lastName);
      }
    } catch (err) {
      console.log("-- Critical --");
      throw err;
    }
}

main()
```