### **Description**

Sector provides methods of receiving instances of your own objects or details about galaxies and sectors.

### **Types**

```javascript
class Sector {

    // Get an instance of Planet or Ship by uuid
    async get(uuid: string): Promise<Ship | Planet>;

    // Get details about a galaxy
    async galaxy(): Promise<Array<string>>;

    // Get details about a sector
    async sector(uuid: string): Promise<any>;

}
```

### **Methods**
***
``` javascript
get(uuid: string): Promise<Ship | Planet>
```
Returns an instance of your own ship or planet by uuid.
***
``` javascript
galaxy(): Promise<Array<string>>
```
Returns an array of systems in the current quadrant.
***
``` javascript
sector(uuid: string): Promise<any>
```
Returns details about the system by uuid.