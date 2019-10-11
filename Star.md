### Description

A star is a fundamental astronomical object consisting of a luminous spheroid of plasma or gas, mostly hydrogen and helium, held together by its own gravity. Nuclear fusion reactions in its core support the star against gravity and produce photons and heat, as well as small amounts of heavier elements.

Historically, the most prominent stars were grouped into constellations and asterisms, the brightest of which gained proper names. Astronomers have assembled star catalogues that identify the known stars and provide standardized stellar designations.

Stars condense from regions of space of higher matter density, yet those regions are less dense than within a vacuum chamber. These regions — known as molecular clouds — consist mostly of hydrogen, with about 23 to 28 percent helium and a few percent heavier elements.

### Specification

* [ ] Targetable
* [ ] Movable
* [ ] Place for landing

### **Exertions**

_Burning Waves_ ([Watch](https://www.youtube.com/embed/mISLqgtTBs4))

The star radiates a stream of charged particles which damage nearby space objects.

Targets: `Ship | Cargo | Asteroid`  
Performance:
```typescript
Damage = MAX_DAMAGE_DISTANCE - Dist(Point[X, Y], Point[0, 0]), where Point[X, Y] - space object position.
```