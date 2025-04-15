### **Description**

![alt text](https://cyberspace.dev/assets/img/resources/high/53/1/preload.png)

<a href="scientific-station">SCIENTIFIC STATION</a> provides research services, a list of which you can see in the table below.

### **Types**
```typescript
export enum T5Station {
    PILOTS = 51,
    BUSINESS = 52,
    SCIENTIFIC = 53,
    MEDICAL = 54,
    MILITARY = 55,
    PIRATE = 56,
    STARGATE = 57,
    STARGATE_TEMPORARILY = 58,
    DREADNOUGHT = 59
}
```

### **Commands (can be executed by ship.apply)**

```typescript 
ship.apply(CommandType.GET_EMBRYO);
```
Consumes 10,000 in-game coins and you get an <a href="artifact">ARTIFACT</a>. <br />
The <a href="artifact">ARTIFACT</a> is necessary to colonize the <a href="planet">PLANET</a> and gain control over it.
***
```typescript 
ship.apply(CommandType.GET_VIRUS);
```
Consumes 10,000 in-game coins and you get an <a href="artifact">ARTIFACT</a>. <br />
The <a href="artifact">VIRUS</a> is needed to rid the <a href="planet">PLANET</a> of the previous owner and his civilization.