### **Description**

Sector provide methods for receive instance of your own objects or details about galaxy and sectors.

### **Types**

```javascript
class Sector {

    // Get instance of Planet or Ship by uuid
    async get(uuid: string): Promise<Ship | Planet>;

    // Get details about galaxy
    async galaxy(): Promise<Array<string>>;

    // Get details about sector
    async sector(uuid: string): Promise<any>;

}
```

### **Methods**
***
``` javascript
get(uuid: string): Promise<Ship | Planet>
```
Return instance of your own ship or planet by uuid.
***
``` javascript
galaxy(): Promise<Array<string>>
```
Return array of systems in current quadrant.
***
``` javascript
sector(uuid: string): Promise<any>
```
Return details about system by uuid.