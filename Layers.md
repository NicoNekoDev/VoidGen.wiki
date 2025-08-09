## Table

| Parameter | Definition                                                                                                                                                           | Values                                                                                                 | Syntax                                                                               |
|-----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| `block`   | Sets a layer to have this type of material/block. Not setting this parameter is the same as setting it to AIR.                                                       | [Materials for the latest version.](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) | `{"block":"bedrock"}` <br> `{"block":"water"}` <br> The material used in this layer. |
| `height`  | Sets the amount of blocks up this layer will have, each layer will be with the block type used above. Not setting this parameter is the same as setting it to **1**. | Value between 1 and 384 (or 256 in older versions).                                                    | `{"height":64}` <br> The height of this layer.                                       |

### Examples

Let's generate a superflat world with a plains biome and a bedrock layer and a nether world with a nether waste biome and a 40 block netherrack layer.

    worlds:
      worldname_5:
        generator: VoidGen:{"biome":"plains","layers":[{"block":"bedrock","height":1},{"block":"dirt","height":2},{"block":"grass_block","height":1}]}
      worldname_6:
        generator: VoidGen:{"biome":"nether_wastes","layers":[{"block":"bedrock","height":1},{"block":"netherrack","height":40}]}

### Json syntax for layers

Order of the layers matters!
<br>The first layer will be the bottom layer and the last layer will be the top layer.

```json
{
    "layers": [
        {
            "block": "bedrock",
            "height": 1
        },
        {
            "block": "dirt",
            "height": 2
        },
        {
            "block": "grass_block",
            "height": 1
        }
    ]
}
```