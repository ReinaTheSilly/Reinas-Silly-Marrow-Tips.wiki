# Zone Events

To create a zone event object, right click on your hierarchy, and go to **Marrow SDK -> Zone Event**

![](https://github.com/user-attachments/assets/367735f9-20c7-478f-b01a-40c456ae30af)

Additionally you can create an empty GameObject, put a <code>Box Collider</code> on it, then a <code>Zone Event</code> script on it.

## Fields

### Activator Tags

There are two fields on a Zone Event that must be filled out. The first field determines what can trigger the event.

![](https://github.com/user-attachments/assets/ea0e9de4-82f3-469f-bde7-5e7d9c157408)

The tag field determines what tags trigger the event. Most of the time, make one new tag field and set it to `Player`.

The CrateSpawner field determines which specific crate spawners can trigger the event. For instance, if you wanted only a Null Body to be able to trigger the event, make a new CrateSpawner field and attach the Null Body spawner to it.

![](https://github.com/user-attachments/assets/130b641e-93c5-47a6-a348-b8559995c399)

### Events

The `Event` field determines what happens when the zone gets triggered. There are three fields, **On Zone Enter**, **On Zone Enter OneShot**, and **On Zone Exit**.

![](https://github.com/user-attachments/assets/39370c69-0f77-4ed5-b10c-cdf51b4e7e63)

**On Zone Enter** and **On Zone Exit** are self-explanatory, it controls what happens when the zone gets triggered. But, **On Zone Enter OneShot** controls what happens when the zone gets triggered, but only once. If the zone is exited and re-entered, nothing will happen. This is useful for activating things like audio sources, or spawning enemies.