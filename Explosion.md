### Explosion

[Source](http://www.gamedev.net/page/resources/_/technical/game-programming/case-study-bomberman-mechanics-in-an-entity-component-system-r3159)

So how does this all tie together? In an ECS, systems provide the logic to manipulate the components. So we'll have an ExplosionSystem that operates over the Explosion components. First of all, it's responsible for propagating explosions. So for each Explosion component:

1. Update Countdown and PropagationCountdown
1. If Countdown reaches zero, delete the entity
1. Get any entities underneath the explosion, and send them a message telling them they are in an explosion
1. If PropagationCountdown reaches zero, create new child explosion entities in the desired directions (see below)

ExplosionSystem also contains the propagation logic. It needs to look for any entities underneath it with an ExplosionImpact component. Then it compares the ExplosionImpact's ExplosionBarrier with properties of the current Explosion (IsHardPassThrough, etc...) and decides if it can propagate and in what directions. Any new Explosions have one less Range, of course.

### Reasume

Explosion is only on one Position.