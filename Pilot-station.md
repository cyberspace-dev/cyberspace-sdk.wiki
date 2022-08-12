### **Description**

<a href="pilot-station">PILOT STATION</a> provides training services, a list of which you can see in the table below.

### **Commands (can be executed by ship.apply)**

```typescript 
ship.apply(CommandType.CHANGE_JOB, type: number);
```
The method changes the ship's job to the one specified in the transmitted type, the table of types and conditions for changing a job is presented below.

Requires: Shuttle L1 with Level 5+ can be upgraded to jobs below.
| Class  | Job | Type | 
| - | - | - |
| L2  | Destroyer | 62 |
| L2  | Frigate  | 63 |
| L2 | Cruiser | 64 |
| L2 | Dreadnought | 65 |
| L2 | Interceptor | 66 |
| L2 | Corvette | 67 |
| L3 | Corsair | 68 |
***
```typescript 
ship.apply(CommandType.DEPOSIT, amount: number);
```
Open a deposit position, you will receive bonus when deposit will be closed. Bonus: +0% per day.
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