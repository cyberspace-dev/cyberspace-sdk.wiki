### **Description**

<a href="medical-station">PIRATE STATION</a> provides illegal services only for job Corsair L3.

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