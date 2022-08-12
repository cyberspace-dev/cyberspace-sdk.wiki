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

Requires: Destroyer L2 with level 10+ can be upgraded to jobs below.
| Class  | Job | Type | 
| - | - | - |
| L4  | Heavy Destroyer | 621 |
| L4  | Defensive Destroyer  | 622 |

Requires: Frigate L2 with level 10+ can be upgraded to jobs below.
| Class  | Job | Type | 
| - | - | - |
| L4  | Tactical Frigate | 631 |
| L4  | Impulsive Frigate  | 632 |

Requires: Cruiser L2 with level 10+ can be upgraded to jobs below.
| Class  | Job | Type | 
| - | - | - |
| L4  | Battle Cruiser | 641 |
| L4  | Command Cruiser  | 642 |

Requires: Dreadnought L2 with level 10+ can be upgraded to jobs below.
| Class  | Job | Type | 
| - | - | - |
| L4  | Massive Dreadnought | 651 |
| L4  | Warship  | 652 |

Requires: Interceptor L2 with level 10+ can be upgraded to jobs below.
| Class  | Job | Type | 
| - | - | - |
| L4  | Demolisher | 661 |
| L4  | Chaser  | 662 |

Requires: Corvette L2 with level 10+ can be upgraded to jobs below.
| Class  | Job | Type | 
| - | - | - |
| L4  | Celestial Corvette | 671 |
| L4  | Exterminator  | 672 |

Notice: Corsair L3 can't be upgraded and doesn't have the skill tree but only this job can access the services of <a href="pirate-station">PIRATE STATION</a>
***
```typescript 
ship.apply(CommandType.LEVEL_UP);
```
This method increases the level of the ship if its current experience matches the expected for this level.
You can verify it by checking:
```javascript
ship.body.grade.exp_current === ship.body.grade.exp_required
```
The table of required experience is presented below
| Level  | Experience to next level | 
| - | - |
| 01  |  100 |
| 02  |  200 |
| 03  |  400 |
| 04  |  800 |
| 05  |  1600 |
| 06  |  2400 |
| 07  |  3600 |
| 08  |  5400 |
| 09  |  8100 |
| 10  |  12150 |
| 11  |  15200 |
| 12  |  19000 |
| 13  |  23750 |
| 14  |  29700 |
| 15  |  37000 |
| 16  |  46250 |
| 17  |  57800 |
| 18  |  72300 |
| 19  |  90500 |
| 20  | 100000 |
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