Understanding Fluidlogged API's config is vital for any player looking to add/remove fluidloggable block functionality. This mod's config file will be auto generated as `fluidlogged_api.cfg` on your first launch, and be placed in Minecraft's config folder (will also be auto generated if it doesn't yet exist). It's important that you don't rename the config file or change its location, otherwise the file will be ignored, and a one will be auto generated entirely.

## fluidloggedFluidSpread (default value of 2)
When there's two or more water sources with a one block gap between them, a new water source will be formed in the gap (an infinite 2x2 water source for example). The `fluidloggedFluidSpread` parameter allows this feature to be customized for cases that involve the water forming in a fluidloggable block.
* **when set to 0**: Water sources cannot form in fluidloggable blocks.
* **when set to 1**: Water sources can form in fluidloggable blocks, but only if the other water source blocks are also waterlogged (legacy v1.6.2 behavior).
* **when set to 2**: Water sources can form in fluidloggable blocks (vanilla 1.13+ behavior).