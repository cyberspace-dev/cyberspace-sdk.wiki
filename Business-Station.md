### **Description**

Business Station provides banking services, a list of which you can see in the table below.

### **Commands (can be executed by ship.apply)**

```typescript 
CommandType.INFO
```
Get info about your bank account, there are you can see opened positions and their statuses.

```typescript 
CommandType.DEPOSIT

payload: {amount: number}
```
Open deposit position, you will receive +1% every day
