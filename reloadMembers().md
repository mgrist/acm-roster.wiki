`reloadMembers()` - _version 1.0.0_<br><br>

The `reloadMembers` method updates the member list with the most recent roster data from your chapter. This is to be used when recent changes may have been made to the roster and you want to ensure the member list data is up-to-date.

## About
* **Input Parameters**: none.<br>
* **Return Type**: promise - on success, the updated member list is returned in an array of objects, and on failure an error message.
* **Async**: yes - this method utilizes an external API call to the ACM servers, so this is an async function that returns a promise.
* **Important Note**: this method cannot be called before the login method.

## Example
```js
const Chapter = require("acm-roster");

async function main() {
    const client = new Chapter();
    const memberList = [];
    
    // log in to ACM client, store members in variable
    await client.login("username", "password")
        .then((res) => memberList = res)
        .catch((err) => console.error(err));

    ...
    ...
    ...

    // update memberList with most recent roster data
    await client.reloadMembers()
        .then((res) => memberList = res)
        .catch((err) => console.error(err)); 
}

main()
```