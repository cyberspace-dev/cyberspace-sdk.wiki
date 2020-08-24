### **Description**

Game account provides storage of space objects owned by user. It also contains some personal information about the user, his email address, nickname or amount of money in bitcoins.

### **Types**

```javascript
enum Quadrants {
   FEDERATION = 'FEDERATION'
}

interface IObject {
    uuid     : string,
    type     : string,
    parent   : string,
    quadrant : Quadrants,
    body: {
        view   : string
        vector : {
            x: number,
            y: number,
            a: number
        }
    }
}

interface IProfile {
    isActive?   : boolean;
    bonus?      : boolean;
    uuid        : string;
    email?      : string;
    name        : string,
    avatar?     : string;
    country?    : string;
    company?    : string;
    twitter?    : string;
    assembly?   : number;
    role?       : number;
    place?      : number;
    balance?    : number;
    score?      : number;
}

class Account {

    // Get ship by uuid and quadrant
    async getShip(uuid: string, quadrant: Quadrants): Promise<Ship>;

    // Get planet by uuid and quadrant
    async getPlanet(uuid: string, quadrant: Quadrants): Promise<Planet>;

    // Create a session with account service
    async signin(email: string, password: string);

    // Search profile by uuid
    async search(uuid: string, name: string): Promise<IProfile>;

    // Get your profile details
    async profile(): Promise<IProfile>;

    // Update your profile details
    async update(email: string, name: string, role: number, twitter: string, selected: number, 
    password: string, newPassword?: string);

    // Get a list of rankings
    async rankings(count: number, offset: number): Promise<Array<IProfile>>;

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
INCORRECT_PASSWORD, INCORRECT_CUSTOMER]
```
Validates the user and upgrade connection.
***
``` javascript
search(uuid: string, name: string)
```
Returns a details by owner’s uuid or by name.
***
``` javascript
profile(uuid: string)
[USER_DOESNT_EXIST]
```
Returns the profile by owner’s uuid.
***
``` javascript
update(email: string, name: string, role: number, twitter: string, selected: number, password: string, newPassword?: string)
[INCORRECT_RECAPTCHA, INCORRECT_EMAIL, INCORRECT_PASSWORD_FORMAT, 
USER_ALREADY_EXIST, USER_IN_PROGRESS]
```
Updates user settings or changes password if newpassw? is specified.
***
``` javascript
objects(count?: number, offset?: number): Array<IObject>
[USER_DOESNT_EXIST]
```
Returns an array of your own objects.
***
``` javascript
assembly()
[USER_DOESNT_EXIST, INCORRECT_TIMERANGE]
```
Builds a new ship as a starter pack.
***
``` javascript
connect(): Promise<Account>
```
Creates an instance of connection to the account service.