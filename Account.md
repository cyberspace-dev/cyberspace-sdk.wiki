### **Description**

Game account provide storage of space objects owned by user. Also contains some personal information about the user, his email address, nickname or amount of money in bitcoins.

### **Types**

```typescript
class Account {
    public async signin(email: string, password: string);
    public async search(uuid: string);
    public async profile(): IProfile;
    public async update(email: string, name: string, password: string, newPassword?: string);
    public async objects(count?: number, offset?: number): Array<IObject>;
    public async assembly();
}
```