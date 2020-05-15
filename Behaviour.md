This page covers the expected behaviour for the spectator.

### Should not focus heroes in base. 

This should be managed by calculating the distance from the ally core, if they're 'close' to the core, then prioritise focusing other heroes on the field, maybe heroes who are in close proximity to other enemy heroes.

### Focusing on heroes near a ping or who pinged 
This was removed because only pings from 1 team are in a replay file. The replay only contains the messages and pings from the player team of where the replay originated from. (Team blue or Team red).

### Abathur kills will focus on the enemy player who died.

So there is some unique logic to ensure that only the enemy hero is focused in this situation because if they died to his mines, but we focused on Abathur in base, well that would kinda suck and not show what happened.

### Ranged heroes who kill will not be focused but their enemy will.

There are too many scenarios to think about otherwise?

Actually this needs to change and we certainly can focus on the ranged hero, provided they are within a reasonable range to the player they killed. We just need to make sure that certain abilities they execute which kill the enemy isn't things like Fenix beam ult or Hanzos arrow/dragon across the map. If the two heroes are within a close proximity to each other 'at death time', then we can focus on the ranged hero.

### Deathwing Focus

This has not been fully thought out yet (when he is in the sky). There is no unique way to know when he is in the sky, unless we check the last time deathwing pressed Z, but that does not guarantee he is in the sky, maybe there can be some work done on his location and if his location does not move for a period of time, we skip focusing him?