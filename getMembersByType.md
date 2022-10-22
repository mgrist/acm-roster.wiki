`getMembersByType()` - *version 1.0.0*<br><br>
The `getMembersByType` method is used to return the list of members with a specified membership type. Valid types include Chapter Member, Secretary, Treasurer, Vice Chair, Chair, Faculty Sponsor, or any other chapter roles you may have created.

## About
* **Input Parameters**: string - membership type. The format must be exactly as shown above, First letter capitalized and the rest lowercase.<br>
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

      // retrives Treasurer member data
      const treasurer = client.getMembersByType("Treasurer");
      console.log(`${treasurer.firstName} ${treasurer.lastName} is the clubs Treasurer.`);
    } catch (err) {
      throw err;
    }
}
```