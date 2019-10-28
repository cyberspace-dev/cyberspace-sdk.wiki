Sector

```javascript
class Sector {

    // get
    async get(uuid: string): Promise<Ship | Planet>;

    // galaxy
    async galaxy(): Promise<any>;

    // sector
    async sector(uuid: string): Promise<any>;

}
```