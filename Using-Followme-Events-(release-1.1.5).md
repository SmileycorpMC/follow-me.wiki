## **FollowPlayerEvent**
 
All versions after release 1.1.5 include the `FollowPlayerEvent` class.

If you are a mod developer and would like to interact with followme this would be the main way of doing so.
This event is fired on the FORGE event bus if an entity is in the config file, and before conditions are checked.

### **Entities:**

`FollowPlayerEvent.getEntityLiving()` returns the entity that a player is attempting to get to follow them.

### **Players:**

`FollowPlayerEvent.player` is a reference to the player that initiated the event. This can be changed to change which player the entity follows.

### **Conditions:**

`FollowPlayerEvent.conditions` is a map of all conditions added for the entity by the current datapack, with reference to their name, these can be removed or more conditions can be added. Adding conditions this way is generally not the best idea, in favor of either adding them in a datapack, or handling your own conditions in the event itself.

### **Canceling:**

By setting the event to canceled the entity will no longer be scheduled to recieve/remove the following ai.

### **Examples:**
**The following example will stop villagers with a career following you:**
```
@SubscribeEvent
public void onFollow(FollowPlayerEvent event) {
	if (event.getEntityLiving() instanceof VillagerEntity) {
		if (((VillagerEntity)event.getEntityLiving()).getVillagerData().getProfession() != VillagerProfession.NONE) `
			event.setCanceled(true);
		}
        }
}
```


**The following will stop entities following you at night:**
```
@SubscribeEvent
public void onFollow(FollowPlayerEvent event) {
	if (event.getEntity().world.isNightTime()) {
		event.setCanceled(true);
	}
}
```


**The following removes all datapack conditions if the entity is a child:**
```
@SubscribeEvent
public void onFollow(FollowPlayerEvent event) {
	if (event.getEntityLiving() instanceof AgeableEntity) {
		if (((AgeableEntity)event.getEntityLiving()).isChild()) {
			event.conditions.clear();
		}
	}
}
```