### **Description**

A star is a fundamental astronomical object consisting of a luminous spheroid of plasma or gas, mostly hydrogen and helium, held together by its own gravity. Nuclear fusion reactions in its core support the star against gravity and produce photons and heat, as well as small amounts of heavier elements.<br /><br />

Historically, the most prominent stars were grouped into constellations and asterisms, the brightest of which gained proper names. Astronomers have assembled star catalogues that identify the known stars and provide standardized stellar designations.

### **Specification**

* [ ] Targetable
* [ ] Moving/Movable
* [ ] Place for landing

### **Abilities**

_Gravity_

Star attracts objects in space.

> Affected: `Cargo | Ship`  
> Formula: `Speed = 0.1 per second`

_Burning Waves_ ([Watch](https://www.youtube.com/embed/mISLqgtTBs4))

The star radiates a stream of charged particles, which damage nearby space objects.

> Affected: `Ship | Cargo | Asteroid`  
> Formula: `Damage = 300 - Distance(Target[X, Y], Point[0, 0])`