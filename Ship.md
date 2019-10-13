### **Description**

A starship, starcraft or interstellar spacecraft is a theoretical spacecraft designed for traveling between planetary systems, as opposed to an aerospace-vehicle designed for orbital spaceflight or interplanetary travel.

### **Specification**

* [X] Targetable
* [X] Movable
* [ ] Place for landing

### **Abilities**

_Move_ ([Watch](https://www.youtube.com/watch?v=CFD3oTbBbeU))  

Ship moves between two points in space.

> Affected: `Ship`  
> Formula: `Speed = (Corpus.TOTAL_HP - Corpus.WEIGHT) / Corpus.TOTAL_HP * Engine.SPEED * 0.8 + Engine.SPEED * 0.2`

_Escape_ ([Watch](https://www.youtube.com/watch?v=I4eihhDhAns))

Ship takes off from the planet into space.

> Affected: `Ship`  
> Formula: `Speed = 500ms`

_Landing_ ([Watch](https://www.youtube.com/watch?v=ufUPD6N3Qz4))

Ship enters the atmosphere of the planet.

> Affected: `Ship`  
> Formula: `Speed = 500ms`

_Drop_ ([Watch](https://www.youtube.com/watch?v=iF6zHsvJWV8))

Drop cargo into the space.

> Affected: `Ship`  
> Formula: `Speed = 500ms`

_Grab_ ([Watch](https://www.youtube.com/watch?v=HsYX9_u03Xs))

Grab cargo from the space.

> Affected: `Ship`  
> Formula: `Speed = 500ms`

_Warp_ ([Watch](https://www.youtube.com/watch?v=qZhKwpeyYyo))

Warp to another star system.

> Affected: `Ship`  
> Formula: `Speed = 500ms`

_Attack_ ([Watch](https://www.youtube.com/watch?v=nZ-fggI_AS4))

Attack target with selected weapon.

> Affected: `Ship`  
> Formula: `Speed = 500ms`

