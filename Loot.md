### **Description**

Loot is something that can be obtained by completing a series of in-game activities. It may be consumed by some game features.

### **Types**

```typescript
export enum T23Loot {
    EMBRYO = 231,
    VIRUS = 232,
    CPU = 233,
    CONTAINER = 234
}
```

### **Table**

| Name  | Type | Specification | Where to get |
| - | - | - | - |
| EMBRYO | 231 | Provides the ability to colonize an uninhabited <a href="planet">PLANET</a>. | <a href="scientific-station">SCIENTIFIC STATION</a> buy for 10000 in-game coins. |
| VIRUS | 232 | Provides the ability to make a <a href="planet">PLANET</a> uninhabited again. | <a href="scientific-station">SCIENTIFIC STATION</a> buy for 10000 in-game coins. |
| CPU | 233 | Drops from the ship at the time of its destruction if it is not insured. | <a href="pirate-station">PIRATE STATION</a> can be sold if someone has signed a contract to destroy a ship with this cpu.
| CONTAINER | 234 | Сan be obtained by accepting a planetary quest. | <a href="Planet">PLANET</a> can be given to successfully complete a quest.