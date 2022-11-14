# Description
acm-roster is an npm ([node.js](https://nodejs.org/en/)) package that fetches the roster data of an ACM Student Chapter. This is intended to be used by ACM Student Chapters that need to access their chapter member's data for use in their applications. The script provides the member number, first name, last name, e-mail, affiliation, membership type, date added, expiration date, and ACM membership status for all current chapter members.

# How To Use

# Available Methods
To see more details on the method, such as the return type and input parameters, click the method name.
* [`login`](https://github.com/mgrist/acm-roster/wiki/login) - Logs your client into ACM Panel to access your chapter roster data.
* [`refreshRoster`](https://github.com/mgrist/acm-roster/wiki/refreshRoster) - Updates member list with the most recent roster data. Used when changes have been made to the roster and you want to refresh the members.
* [`getAllMembers`](https://github.com/mgrist/acm-roster/wiki/getAllMembers) - Retrieves the entire list of members from your chapter.
* [`getMemberByID`](https://github.com/mgrist/acm-roster/wiki/getMemberById) - Fetches a members data based on a specific ACM ID.
* [`getMemberByEmail`](https://github.com/mgrist/acm-roster/wiki/getMemberByEmail) - Searches roster for members with a certain email address.
* [`getMembersByFirstName`](https://github.com/mgrist/acm-roster/wiki/getMembersByFirstName) - Retrieves all members with a specific first name.
* [`getMembersByLastName`](https://github.com/mgrist/acm-roster/wiki/getMembersByLastName) - Retrieves all members with a specific last name.
* [`getMembersByType`](https://github.com/mgrist/acm-roster/wiki/getMembersByType) - Retrieves all members of a specific type. Types can include Chapter Member, Secretary, Treasurer, Vice Chair, Chair, Faculty Sponsor, or any other chapter roles you may have created.
* [`getSubscribers`](https://github.com/mgrist/acm-roster/wiki/getSubscribers) - Retrieves all members with an ACM Subscription.
* [`getNonSubscribers`](https://github.com/mgrist/acm-roster/wiki/getNonSubscribers) - Retrieves all members that do not have an active ACM subscription.
* [`getCurrentMembers`](https://github.com/mgrist/acm-roster/wiki/getCurrentMembers) - Retrieves active members of the club, that are non-expired.
* [`getExpiredMembers`](https://github.com/mgrist/acm-roster/wiki/getExpiredMembers) - Retrieves inactive members of the club, that are expired.
* [`isMember`](https://github.com/mgrist/acm-roster/wiki/isMember) - Determines if a user is a registered member of your chapter.
* [`isActiveMember`](https://github.com/mgrist/acm-roster/wiki/isActiveMember) - Determines if a user is an active ACM Member.
* [`isOfficer`](https://github.com/mgrist/acm-roster/wiki/isOfficer) - Determines if a user is an Officer of the Club. Typically, the Club Officers consist of the Secretary, Treasurer, Vice Chair, and Chair. It is possible to add more officer positions through ACM (such as Web Master).
* [`chapterSize`](https://github.com/mgrist/acm-roster/wiki/chapterSize) - Returns the total number of chapter members.
* [`acmSubSize`](https://github.com/mgrist/acm-roster/wiki/acmSubSize) - Returns the number of chapter members subscribed to ACM.
* [`inactiveSize`](https://github.com/mgrist/acm-roster/wiki/inactiveSize) - Returns the number of inactive/expired chapter members.
* [`activeSize`](https://github.com/mgrist/acm-roster/wiki/activeSize) - Returns the number of active/non-expired chapter members.