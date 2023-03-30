> <picture>
>   <source media="(prefers-color-scheme: light)" srcset="https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/light-theme/tip.svg">
>   <img alt="Tip" src="https://github.com/Mqxx/GitHub-Markdown/blob/main/blockquotes/badge/dark-theme/tip.svg">
> </picture><br>
>
> * JWT token must be sent with Authorization parameter in HTTP Header.
> * Login must be make with Basic Auth.

**Register and Login**
---------------
![](https://img.shields.io/badge/Public-teal?style=times-new-roman) ![](https://img.shields.io/badge/POST-yellow?style=times-new-roman)  **`/register`**
Parameters: username, password

![](https://img.shields.io/badge/Public-teal?style=times-new-roman) ![](https://img.shields.io/badge/GET-green?style=times-new-roman)  **`/login`**
* Log in with this address as Basic Auth with Postman. <br />

Response:

```json
{ "JWT Token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJuYW1lIjoiVGFsaGEgw4dha2FsIn0.xuynhsIExz0F_KteRuLq0HzzzOpqKN54XB7XqZEhgig" }
```

***

**Profile Operations**
---------------
![](https://img.shields.io/badge/Public-teal?style=times-new-roman) ![](https://img.shields.io/badge/GET-green?style=times-new-roman)  **`/api/profile/{email}`**
* Fetch user profile.

![](https://img.shields.io/badge/Public-teal?style=times-new-roman) ![](https://img.shields.io/badge/GET-green?style=times-new-roman)  **`/api/profile/entries/{email}`**
* Fetch user profile with entries and comments.

![](https://img.shields.io/badge/ROLE_USER-yellow?style=times-new-roman) ![](https://img.shields.io/badge/POST-yellow?style=times-new-roman)  **`/api/profile/auth`**
* Create new profile page.
```json
Request Body: 
{
    "name":"",
    "lastName":"",
    "birth":"",
    "personalInfo":"",
    "location":""
}
```

![](https://img.shields.io/badge/ROLE_USER-yellow?style=times-new-roman) ![](https://img.shields.io/badge/PUT-blue?style=times-new-roman)  **`/api/profile/auth`**
* Update the profile page.
```json
Request Body: 
{
    "name":"",
    "lastName":"",
    "birth":"",
    "personalInfo":"",
    "location":""
}
```
***

**Entry Operations**
---------------
![](https://img.shields.io/badge/Public-teal?style=times-new-roman) ![](https://img.shields.io/badge/GET-green?style=times-new-roman)  **`/api/entry/{eid}`**
* Fetch entry from entry id.

![](https://img.shields.io/badge/Public-teal?style=times-new-roman) ![](https://img.shields.io/badge/GET-green?style=times-new-roman)  **`/api/entry/getUserEntry`**
**Parameters:** email
* Fetch user entries from email.

![](https://img.shields.io/badge/ROLE_USER-yellow?style=times-new-roman) ![](https://img.shields.io/badge/POST-yellow?style=times-new-roman)  **`/api/entry/auth`**
* Save new entry.
```json
Request Body: 
{
    "content":"",
    "openFComment": true
}
```



<br />

> **Endpoints after this line can be use by the resource owner and admin.**

<br />



![](https://img.shields.io/badge/ROLE_USER-yellow?style=times-new-roman) ![](https://img.shields.io/badge/ROLE_ADMIN-yellow?style=times-new-roman) ![](https://img.shields.io/badge/PUT-blue?style=times-new-roman) **`/api/entry/auth`**
* Update entry.
```json
Request Body: 
{
    "eid": "e468e502-dab2-4cb0-ae2b-14d77f646eaf",
    "content": "",
    "openFComment": true
}
```
![](https://img.shields.io/badge/ROLE_USER-yellow?style=times-new-roman) ![](https://img.shields.io/badge/ROLE_ADMIN-yellow?style=times-new-roman) ![](https://img.shields.io/badge/PUT-blue?style=times-new-roman) **`/api/entry/auth/closeComment/{eid}`**
* Close entry for comment from entry id;

![](https://img.shields.io/badge/ROLE_USER-yellow?style=times-new-roman) ![](https://img.shields.io/badge/ROLE_ADMIN-yellow?style=times-new-roman) ![](https://img.shields.io/badge/PUT-blue?style=times-new-roman) **`/api/entry/auth/openComment/{eid}`**
* Open entry for comment from entry id;

![](https://img.shields.io/badge/ROLE_USER-yellow?style=times-new-roman) ![](https://img.shields.io/badge/ROLE_ADMIN-yellow?style=times-new-roman) ![](https://img.shields.io/badge/DELETE-red?style=times-new-roman) **`/api/entry/auth/{eid}`**
* Delete entry from entry id.

***

**Comment Operations**
---------------

![](https://img.shields.io/badge/Public-teal?style=times-new-roman) ![](https://img.shields.io/badge/GET-green?style=times-new-roman)  **`/api/comment/getComments/{eid}`**
* Fetch entry comments from entry id.

![](https://img.shields.io/badge/ROLE_USER-yellow?style=times-new-roman) ![](https://img.shields.io/badge/POST-yellow?style=times-new-roman)  **`/api/comment/auth`**
* Make comment to entry.

```json
Request Body: 
{
    "eid":"d6325450-b8b6-43df-9f5f-2075cdfbb53d",
    "content":"content"
}
```
<br />

> **Endpoints after this line can be use by the resource owner and admin.**

<br />

![](https://img.shields.io/badge/ROLE_USER-yellow?style=times-new-roman) ![](https://img.shields.io/badge/ROLE_ADMIN-yellow?style=times-new-roman) ![](https://img.shields.io/badge/PUT-blue?style=times-new-roman) **`/api/comment/auth`**
* Update comment.
```json
Request Body: 
{
    "eid":"d6325450-b8b6-43df-9f5f-2075cdfbb53d",
    "content":"content"
}
```

![](https://img.shields.io/badge/ROLE_USER-yellow?style=times-new-roman) ![](https://img.shields.io/badge/ROLE_ADMIN-yellow?style=times-new-roman) ![](https://img.shields.io/badge/DELETE-red?style=times-new-roman) **`/api/comment/auth`** **Parameters:** cid (comment id)
* Delete comment from comment id.

***

<br />

> **Endpoints after this line can be use by the Dev.**

<br />

**Role Operations**
---------------

![](https://img.shields.io/badge/ROLE_DEV-yellow?style=times-new-roman)  ![](https://img.shields.io/badge/GET-green?style=times-new-roman)    **`/api/dev/role`**
* Fetch all roles.

![](https://img.shields.io/badge/ROLE_DEV-yellow?style=times-new-roman) ![](https://img.shields.io/badge/POST-yellow?style=times-new-roman) **`/api/dev/role`** 
**Parameters:** roleName 
* Save role.

![](https://img.shields.io/badge/ROLE_DEV-yellow?style=times-new-roman) ![](https://img.shields.io/badge/PUT-blue?style=times-new-roman) **`/api/dev/role`** 
* Update role.
```json
Request Body: 
{
    "id":1,
    "role":"ROLE_USER"
}
```

![](https://img.shields.io/badge/ROLE_DEV-yellow?style=times-new-roman) ![](https://img.shields.io/badge/DELETE-red?style=times-new-roman) **`/api/dev/role`** 
**Parameters:** roleName 
* Delete role.

***

**Authorization Operations**
---------------

![](https://img.shields.io/badge/ROLE_DEV-yellow?style=times-new-roman) ![](https://img.shields.io/badge/GET-green?style=times-new-roman)  **`/api/dev/authorization`** **Parameters:** email
* Fetch user authority.

![](https://img.shields.io/badge/ROLE_DEV-yellow?style=times-new-roman) ![](https://img.shields.io/badge/POST-yellow?style=times-new-roman) **`/api/dev/authorization `**
**Parameters:** email, roleName
* Add authority to the user.

![](https://img.shields.io/badge/ROLE_DEV-yellow?style=times-new-roman) ![](https://img.shields.io/badge/DELETE-red?style=times-new-roman) **`/api/dev/authorization `**
**Parameters:** email, roleName
* Delete authority from user.