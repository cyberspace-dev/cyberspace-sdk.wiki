### **Description**

![alt text](https://cyberspace.dev/assets/img/resources/high/51/1/preload.png)

<a href="medical-station">PIRATE STATION</a> provides illegal services only for job Corsair L3.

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
ship.apply(CommandType.CONTRACT_CREATE, uuid, price);
```
The method creates a contract for the destruction of a ship with the specified uuid, payable at the specified price.
***
```typescript 
ship.apply(CommandType.CONTRACT_APPLY);
```
The method checks the CPU in your hold for matching contracts on the station. Automatically accepts all found contracts.