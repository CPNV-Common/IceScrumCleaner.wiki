## Backlog - Business approach

Our application will have only one account. This system account will provide administrative access to our iceScrum platform maintenance tool.

Two areas are currently concerned by this maintenance requirement. Firstly, compliance with the license only authorizes use by students or teachers active within our establishment. We therefore need to detect and block any use that does not fall within this rule.

Initially, a file was to be delivered to us by our IT department. This file is useful for updating our students in the Active Directory. However, since the State of Vaud has taken over the management of this task, this option is no longer possible.

We're going to base our decision on the duration of account inactivity.
* Case 1 - After 2 years we will renew the password and inform the user that he has to change his password.
* Case 2 - 2 years of inactivity will result in the deletion of the account. 

Complete deletion is impossible if the user has a history within the platform. The user's history should be transferred to a "default" account, so as not to destabilize ongoing projects.

The account is associated with an email address not belonging to our company.

* Case 1 - If the address is @cpnv.ch, change it to @eduvaud.ch and inform the user of the change.
* Case 2 - This is an external address. The account will now only be accepted if it is present as a "stakeholder". If another profile is detected, the account will be deactivated and the user informed.


---
## Backlog - Technical approach
### Users

#### Story Disable user

|Given|When|Then|
|:--  |:-- |:-- |
|A user is present in the system. His account is active and the date of his last activity is known.|We analyze the last login date and detect that his last activity was less than 2 years ago.|No action required.|

*Technical approach*

### [Swagger link](https://icescrum.cpnv.ch/api#/user)

* Get the users
```
curl -X GET -H "x-icescrum-token: <token>" https://icescrum.cpnv.ch/ws/user
```

* User schema
```
{
  "class": "User",
  "id": 25,
  "accountExternal": false,
  "dateCreated": "2020-12-04T17:54:28Z",
  "email": "diega.haldo@cpnv.ch",                    //emailaddress
  "enabled": false,
  "firstName": "Diega",
  "lastLogin": "2022-08-11T16:42:35Z",               //will be use as last activity date
  "lastName": "Haldo (disabled)",                    //(disabled) is not mentioned for active accounts
  "lastUpdated": "2021-08-03T08:09:50Z",
  "teams_count": 1,
  "uid": "8r8b0d96e019cc6f4e997070417bcdc1",
  "username": "Diega_h",
  "admin": false
}
```

The API exposes this route to delete (replace) a user.
```
/user/{id}/replaceBy/{substitudedBy}
```



The API exposes this route to delete (replace) a user.
```
/user/{id}/replaceBy/{substitudedBy}
```



|Given|When|Then|
|:--  |:-- |:-- |
|A user is present in the system. His account is active and the date of his last activity is known.|We analyze the last login date and detect that his last activity was more than 2 years ago, but less than 4 years ago.|The password is reset, and the user is informed by email.|


|Given|When|Then|
|:--  |:-- |:-- |
|A user is present in the system. His account is active and the date of his last activity is known.|We analyze the last login date and detect that the last activity was more than 4 years ago.|The account history is transferred to the default user and the account is deleted.


Description: This user story is dedicated to 

### Story User left the School

#### Story Remove the User

---
### Projects

#### Story Archive project

#### Story Delete project

