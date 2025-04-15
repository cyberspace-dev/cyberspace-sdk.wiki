### **Description**

![alt text](https://cyberspace.dev/assets/img/resources/high/52/1/preload.png)

<a href="business-station">BUSINESS STATION</a> provides banking services, a list of which you can see in the table below.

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
ship.apply(CommandType.INFO);
```
Get info about your bank account, where you can see opened positions and their status.
***
```typescript 
ship.apply(CommandType.DEPOSIT, amount: number);
```
Open a deposit position, you will receive bonus when deposit will be closed.
***
```typescript 
ship.apply(CommandType.DEPOSIT_CLOSE);
```
Close a deposit position, in-game coins will be transferred to the balance of the <a href="ship">SHIP</a>.
***
```typescript 
ship.apply(CommandType.CREDIT);
```
Open a credit position, 10,000 in-game coins will be transferred to the balance of the <a href="ship">SHIP</a>.
***
```typescript 
ship.apply(CommandType.CREDIT_REPAY, amount: number);
```
Repays the specified part of the credit