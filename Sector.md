Sector

```javascript
class Sector {

    // Get instance of Planet or Ship by uuid
    async get(uuid: string): Promise<Ship | Planet>;

    // Get details about galaxy
    async galaxy(): Promise<any>;

    // Get details about sector
    async sector(uuid: string): Promise<any>;

}
```