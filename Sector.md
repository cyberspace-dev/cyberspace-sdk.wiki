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