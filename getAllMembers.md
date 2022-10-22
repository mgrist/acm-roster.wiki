`getAllMembers()` - *version 1.0.0*<br><br>
The `getAllMembers` method is used to return the whole list of members within the ACM Chapter. This method does not include any API calls, so it quickly returns the entire member list. This is used when you need to retrieve the whole list of members in a timely manner.

## About
* **Input Parameters**: none.<br>
* **Return Type**: promise - on success, the updated member list is returned in an array of objects, and on failure an error message.
* **Async**: yes - returns a promise.
* **Important Note**: this method cannot be called before the login method.

## Example
```js
const Chapter = require("acm-roster");

async function main() {
    const client = new Chapter();
    var memberList = [];
    
    // log in to ACM client
    await client.login("username", "password")
        .catch((err) => console.error(err));

    // fetch chapter members, store in variable
    await client.getAllMembers()
        .then((res) => memberList = res)
        .catch((err) => console.error(err)); 
}

main()
```