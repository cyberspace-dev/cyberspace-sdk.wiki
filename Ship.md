### **Description**

A starship, starcraft or interstellar spacecraft is a theoretical spacecraft designed for traveling between planetary systems, as opposed to an aerospace-vehicle designed for orbital spaceflight or interplanetary travel.

### **Specification**

* [X] Targetable
* [X] Movable
* [ ] Place for landing

### **Abilities**

_Move_ ([Watch](https://www.youtube.com/watch?v=CFD3oTbBbeU))  

The ship moves between two points in space.

> Affected: `Ship`  
> Formula: `Speed = (Corpus.TOTAL_HP - Corpus.WEIGHT) / Corpus.TOTAL_HP * Engine.SPEED * 0.8 + Engine.SPEED * 0.2`

_Population Growth_

The planet generates +1 million population and produced minerals every 20 minutes.

> Affected: `Planet`  
> Formula: `Minerals += population (every 20 mins)`
