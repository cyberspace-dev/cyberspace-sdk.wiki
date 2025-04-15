### **Description**

![alt text](https://cyberspace.dev/assets/img/resources/high/51/1/preload.png)

<a href="pilot-station">PILOT STATION</a> provides training services, a list of which you can see in the table below.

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
| 1 | 100 |
| 2 | 200 |
| 3 | 400 |
| 4 | 800 |
| 5 | 1600 |
| 6 | 2400 |
| 7 | 3600 |
| 8 | 5400 |
| 9 | 8100 |
| 10 | 12150 |
| 11 | 15200 |
| 12 | 19000 |
| 13 | 23750 |
| 14 | 29700 |
| 15 | 37000 |
| 16 | 46250 |
| 17 | 57800 |
| 18 | 72300 |
| 19 | 90500 |
| 20 | 100000 |
***
```typescript 
ship.apply(CommandType.EXP_LEARN);
```
The method starts the process of training the pilot, adds 1 experience per second.
***
```typescript 
ship.apply(CommandType.EXP_BOOST);
```
The method speeds up the process of gaining experience, gives 2 experience points per second. Consumes: 100 IGC per learning session.
***
```typescript 
ship.apply(CommandType.EXP_BUY_DATABASE);
```
The method allows you to purchase a database with experience, consumes: 100 IGC per 100 experience