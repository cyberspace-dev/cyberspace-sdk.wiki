### **Description**

![alt text](https://cyberspace.dev/assets/img/resources/high/51/1/preload.png)

<a href="medical-station">MEDICAL STATION</a> provides pilot and equipment life insurance services.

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
ship.apply(CommandType.ENSURANCE);
```
The method consumes 10000 IGC and insures the ship and pilot against death. The pilot and the ship will spawn in this medical center after the death.