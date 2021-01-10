Creating an instance is as simple as editing the `atlas/atlas.json` file and adding a new entry. Each instance has a unique name -- it can be a UUID, a human-readable name, whatever you prefer. (If) it's set to save, it'll save/load files from `atlas/{name}/`

The kotlin decleration is shown below:

```kotlin
data class AtlasInstance(
        /** The human-readable name of the world. Solely used for command shortening purposes */
        val name: String = UUID.randomUUID().toString(),
        /** How unknown/non known chunks should be generated */
        val generator: Generator = Generator.FLAT,
        /** How a world is passed to the player. */
        val chunkType: ChunkType = ChunkType.PASSED,
        /** If the chunks should save to disk. */
        val shouldSave: Boolean = false,
        /** How a world should be represented in a file. */
        val loader: Loader = Loader.FALSE,
        /** If the instance should automatically load chunks */
        val autoChunkLoad: Boolean = true,
        /** The spawn of the instance. */
        val spawn: KPosition = KPosition(0f, 50f, 0f)
) 
```

An example of this in JSON would be:

```json
{
  "name": "TestInstance",
  "generator": "VOID",
  "shouldSave": true,
  "loader": "MINESTOM",
  "autoChunkLoad": true,
  "spawn": {"x":5, "y": 5, "z": "5", "pitch": 0, "yaw": 0}
}
```