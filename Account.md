### **Description**

Game account provides storage of space objects owned by user. It also contains some personal information about the user, his email address, nickname or amount of money in CYB (our own cryptovalue).

### **Attention**

If you are trying to connect from the frontend side then use the following code to disable check.

```typescript
Utils.disableCheck = true;
```

### **Types**

```typescript
enum Quadrants {
   FEDERATION = 'FEDERATION'
}

interface IObject {
    uuid     : string,
    type     : string,
    parent   : string,
    system   : string,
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

    async search(uuidOrName: string): Promise<IProfile>;

    async rankings(count: number, offset: number): Promise<Array<IProfile>>;

    async signin(email: string, password: string);

    async starmap(quadrant: Quadrants): Promise<any>;

    async skills(type: number): Promise<any>;

    async getShip(uuid: string): Promise<Ship>;

    async getPlanet(uuid: string): Promise<Planet>;

    async getStation(uuid: string): Promise<Station>;

    async profile(): Promise<IProfile>;

    async update(email: string, name: string, role: number, twitter: string, selected: number, 
    password: string, newPassword?: string);

    async objects(count?: number, offset?: number): Promise<{objects: Array<IObject>, hasNext: boolean}>;

    async assemble();

    static async connect(): Promise<Account>;

}
```

### **Methods**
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
``` javascript
starmap(quadrant: Quadrants): Promise<any>
```
This method returns an object containing information about a specific quadrant.
***
``` javascript
skills(type: number): Promise<any>
```
This method returns a skill tree for selected type of ship.
***
```javascript
getShip(uuid: string): Promise<Ship>
[ACCESS_DENIED]
```
This method returns an instance of your <a href="ship">SHIP</a>
***
```javascript
getPlanet(uuid: string): Promise<Planet>
[ACCESS_DENIED]
```
This method returns an instance of your <a href="planet">PLANET</a>
***
```javascript
getStation(uuid: string): Promise<Station>
[ACCESS_DENIED]
```
This method returns an instance of your <a href="stations">STATION</a>
***
``` javascript
profile(): Promise<IProfile>
[ACCESS_DENIED]
```
The method returns the profile by owner’s uuid.
***
``` javascript
update(email: string, name: string, role: number, twitter: string, selected: number, 
password: string, newPassword?: string)
[ACCESS_DENIED, INCORRECT_EMAIL, INCORRECT_PASSWORD_FORMAT, 
INCORRECT_PASSWORD, EMAIL_ALREADY_USED]
```
This method updates user settings or changes password if newpassw? is specified.
``` typescript
[INCORRECT_EMAIL]
// Email has incorrect format
[INCORRECT_PASSWORD_FORMAT]
// Password has incorrect format
[INCORRECT_PASSWORD]
// Password has incorrect value
[EMAIL_ALREADY_USED]
// User with this email already exists
```
***
``` javascript
objects(count?: number, offset?: number): Promise<{objects: Array<IObject>, hasNext: boolean}>
[ACCESS_DENIED]
```
This method returns an array of your own objects. You can create a new <a href="ship">SHIP</a> using the method .assemble
***
``` javascript
assemble()
[ACCESS_DENIED, INCORRECT_TIMERANGE]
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