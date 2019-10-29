### **Description**

Game account provide storage of space objects owned by user. Also contains some personal information about the user, his email address, nickname or amount of money in bitcoins.

### **Types**

```javascript
enum Quadrants {
   FEDERATION = 'FEDERATION'
}

interface IObject {
    uuid: string,
    type: string,
    parent: string,
    body: {
        view: string
        vector: {
            x: number,
            y: number,
            a: number
        }
    },
    realm: Quadrants
}

interface IProfile {
    uuid: string,
    email: string,
    name: string,
    avatar: string,
    assembly: number,
    isActive: boolean
}

class Account {

    // Create session with account service
    async signin(email: string, password: string);

    // Search profile by uuid
    async search(uuid: string);

    // Get your profile details
    async profile(): IProfile;

    // Update your profile details
    async update(email: string, name: string, password: string, newpassw?: string);

    // Get information about objects under your control
    async objects(count?: number, offset?: number): Array<IObject>;

    // Create new starter pack
    async assembly();

    // Create instance of account
    static async connect(): Promise<Account>;

}
```

### **Methods**
***
``` javascript
signin()
[INCORRECT_EMAIL, INCORRECT_PASSWORD_FORMAT, CUSTOMER_NOT_ACTIVATED, 
INCORRECT_PASSWORD, INCORRECT_CUSTOMER, RESEND_FAIL]
```
Validate user and returns a token.
***
``` javascript
search(uuid: string)
```
Return name by owners uuid.
***
``` javascript
profile(uuid: string)
[USER_DOESNT_EXIST]
```
Return profile by owners uuid.
***
``` javascript
update(email: string, name: string, password: string, newpassw?: string)
[INCORRECT_EMAIL, EMAIL_ALREADY_USED, INCORRECT_PASSWORD_FORMAT, 
INCORRECT_PASSWORD, USER_DOESNT_EXIST]
```
Update user settings or change password if newpassw? is specified.
***
``` javascript
objects(count?: number, offset?: number): Array<IObject>
[USER_DOESNT_EXIST, ERROR_WHILE_PROCESSING]
```
Return array of your own objects.
***
``` javascript
assembly()
[UNKNOWN_EXCEPTION, INCORRECT_TIMERANGE, USER_DOESNT_EXIST]
```
Build a new ship as starter pack.
***
``` javascript
connect(): Promise<Account>
```
Create instance of connection to the account service.