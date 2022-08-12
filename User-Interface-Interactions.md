### **Description**

This section describes the commands for interacting with the user interface in the game through the site.

### **Commands (can be executed only via Cyberspace.dev - WebIDE (https://cyberspace.dev)**

```typescript 
this.showStarmap();
```
The method opens starmap.
***
```typescript 
this.showQuest(overview: any);
```
The method checks the CPU in your hold for matching contracts on the station. Automatically accepts all found contracts.
Example:
```typescript
const overview = await this.ship.overview();
await this.showQuest(overview);
```