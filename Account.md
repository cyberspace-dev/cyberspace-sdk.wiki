### **Description**

Game account provides storage of space objects owned by user. It also contains some personal information about the user, his email address, nickname or amount of money in bitcoins.

### **Types**

```javascript
enum Quadrants {
   FEDERATION = 'FEDERATION'
}

interface IObject {
    uuid: string,
    type: string,
    parent: string,
    quadrant: Quadrants,
    body: {
        view: string
        vector: {
            x: number,
            y: number,
            a: number
        }
    }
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

    // Create a session with account service
    async signin(email: string, password: string);

    // Search profile by uuid
    async search(uuid: string);

    // Get your profile details
    async profile(): Promise<IProfile>;

    // Update your profile details
    async update(email: string, name: string, password: string, newpassw?: string);

    // Get information about objects under your control
    async objects(count?: number, offset?: number): Promise<Array<IObject>>;

    // Create a new starter pack
    async assembly();

    // Create an instance of account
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
Validates the user and returns a token.
***
``` javascript
search(uuid: string)
```
Returns the name by owner’s uuid.
***
``` javascript
profile(uuid: string)
[USER_DOESNT_EXIST]
```
Returns the profile by owner’s uuid.
***
``` javascript
update(email: string, name: string, password: string, newpassw?: string)
[INCORRECT_EMAIL, EMAIL_ALREADY_USED, INCORRECT_PASSWORD_FORMAT, 
INCORRECT_PASSWORD, USER_DOESNT_EXIST]
```
Updates user settings or changes password if newpassw? is specified.
***
``` javascript
objects(count?: number, offset?: number): Array<IObject>
[USER_DOESNT_EXIST, ERROR_WHILE_PROCESSING]
```
Returns an array of your own objects.
***
``` javascript
assembly()
[UNKNOWN_EXCEPTION, INCORRECT_TIMERANGE, USER_DOESNT_EXIST]
```
Builds a new ship as a starter pack.
***
``` javascript
connect(): Promise<Account>
```
Creates an instance of connection to the account service.