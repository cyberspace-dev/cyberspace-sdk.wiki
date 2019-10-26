### **Description**

Game account provide storage of space objects owned by user. Also contains some personal information about the user, his email address, nickname or amount of money in bitcoins.

### **Types**

```typescript
class Account {
    async signin(email: string, password: string);
    async search(uuid: string);
    async profile(): IProfile;
    async update(email: string, name: string, password: string, newPassword?: string);
    async objects(count?: number, offset?: number): Array<IObject>;
    async assembly();
}
```