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
The method opens the quest details window, works only if the ship has an active quest.
Example:
```typescript
const overview = await this.ship.overview();
await this.showQuest(overview);
```
***
```typescript 
this.showInfo(info: any);
```
The method shows detailed information about the ship obtained using this.ship.explore().
Example:
```typescript
const info = await this.ship.explore();
await this.showInfo(info);
```
***
```typescript 
this.selectValue(values: Array<string>): Promise<string>;
```
The method returns the value selected in the user interface.
Example:
```typescript
const values = [1,2,3];
const value = await this.selectValue(values);
alert(value)
```
***
```typescript 
this.selectPoint(): Promise<{x: number, y: number}>;
```
The method returns a point selected in space via the user interface.
Example:
```typescript
const point = await this.selectPoint();
alert(point.x + ' - ' + point.y);
```
***
```typescript 
this.selectObject(): Promise<string>;
```
The method returns uuid of selected object via the user interface.
Example:
```typescript
const uuid = await this.selectObject();
alert(uuid);
```
***
```typescript 
this.inputValue(): Promise<string>;
```
The method returns the text entered in the input field on the user interface.
Example:
```typescript
const value = await this.inputValue();
alert(value);
```