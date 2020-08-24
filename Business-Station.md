### **Description**

Business Station provides banking services, a list of which you can see in the table below.

### **Commands (can be executed by ship.apply)**

```typescript 
CommandType.INFO
```
Get info about your bank account, where you can see opened positions and their status.
***
```typescript 
CommandType.DEPOSIT

payload: {amount: number}
```
Open a deposit position, you will receive +0% every day.
***
```typescript 
CommandType.DEPOSIT_CLOSE
```
Close a deposit position, in-game coins will be transferred to the balance of the ship.
***
```typescript 
CommandType.CREDIT
```
Open a credit position, 10,000 in-game coins will be transferred to the balance of the ship.
***
```typescript 
CommandType.CREDIT_REPAY

payload: {amount: number}
```
Repays the specified part of the credit