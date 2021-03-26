### **Description**

Game account provides storage of space objects owned by user. It also contains some personal information about the user, his email address, nickname or amount of money in usdc (stablecoin).

### **Attention**

If you are trying to connect from the frontend side then use the following code to disable CORS.

```typescript
Utils.disableCORS = true;
```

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
    assembly?   : number;
    role?       : number;
    place?      : number;
    balance?    : number;
    score?      : number;
    uuid        : string;
    email?      : string;
    name        : string,
    avatar?     : string;
    country?    : string;
    twitter?    : string;
}

class Account {

    async signin(email: string, password: string);

    async getShip(uuid: string, quadrant: Quadrants): Promise<Ship>;

    async getPlanet(uuid: string, quadrant: Quadrants): Promise<Planet>;

    async search(uuidOrName: string): Promise<IProfile>;

    async rankings(count: number, offset: number): Promise<Array<IProfile>>;

    async objects(count?: number, offset?: number): Promise<Array<IObject>>;

    async update(email: string, name: string, role: number, twitter: string, selected: number, 
    password: string, newPassword?: string);

    async profile(): Promise<IProfile>;

    async assemble();

    static async connect(): Promise<Account>;

}
```

### **Methods**
``` javascript
signin(email: string, password: string)
[INCORRECT_EMAIL, INCORRECT_PASSWORD_FORMAT, INCORRECT_CUSTOMER,
INCORRECT_PASSWORD, CUSTOMER_NOT_ACTIVATED]
```
This method validates the user and upgrades the connection.
``` typescript
[INCORRECT_EMAIL]
// Email has incorrect format
[INCORRECT_PASSWORD_FORMAT]
// Password has incorrect format
[INCORRECT_CUSTOMER]
// There is no account with this email address
[INCORRECT_PASSWORD]
// You're trying to login with incorrect password
[CUSTOMER_NOT_ACTIVATED]
// Your account is not activated yet please check your email
```

***
```javascript
getShip(uuid: string, quadrant: Quadrants): Promise<Ship>
[ACCESS_DENIED]
```
This method returns an instance of your <a href="ship">SHIP</a>
***
```javascript
getPlanet(uuid: string, quadrant: Quadrants): Promise<Planet>
[ACCESS_DENIED]
```
This method returns an instance of your <a href="planet">PLANET</a>
***
``` javascript
search(uuidOrName: string): Promise<IProfile>
```
This method returns a details by owner’s uuid or by name.
***
``` javascript
rankings(count: number, offset: number): Promise<Array<IProfile>>
```
This method returns the array of users who are competing in the rating table.
***
``` javascript
objects(count?: number, offset?: number): Promise<Array<IObject>>
[ACCESS_DENIED, USER_DOESNT_EXIST]
```
This method returns an array of your own objects. You can create a new <a href="ship">SHIP</a> using the method .assemble
***
``` javascript
update(email: string, name: string, role: number, twitter: string, selected: number, 
password: string, newPassword?: string)
[ACCESS_DENIED, INCORRECT_EMAIL, INCORRECT_PASSWORD_FORMAT, 
USER_ALREADY_EXIST, USER_IN_PROGRESS]
```
This method updates user settings or changes password if newpassw? is specified.

``` typescript
[INCORRECT_EMAIL]
// Email has incorrect format
[INCORRECT_PASSWORD_FORMAT]
// Password has incorrect format
[USER_ALREADY_EXIST]
// User with this email already exists
[USER_IN_PROGRESS]
// User creation process not completed
```

***
``` javascript
profile(): Promise<IProfile>
[ACCESS_DENIED, USER_DOESNT_EXIST]
```
The method returns the profile by owner’s uuid.
***
``` javascript
assemble()
[ACCESS_DENIED, USER_DOESNT_EXIST, INCORRECT_TIMERANGE]
```
The method builds a new ship as a starter pack.

``` typescript
[INCORRECT_TIMERANGE]
// 6 hours have not passed since the last call
```
***
``` javascript
connect(): Promise<Account>
```
The method creates an instance of connection to the account service.