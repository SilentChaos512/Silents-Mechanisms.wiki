## Quick Facts
- Generates 60 FE/t
- Accepts furnace fuel items that are also in the `silents_mechanisms:coal_generator_fuels` item tag

## Details

The coal generator creates Forge Energy (FE) from coal, charcoal, or coal blocks. The accepted items can be changed by overriding the `silents_mechanisms:coal_generator_fuels` item tag. Note that only items which are also valid furnace fuels will work.

The coal generator creates energy at a rate of **60 FE/tick**. Once the generator starts burning a piece of fuel, it will not stop until the entire item is consumed. Redstone signals can be used to prevent the generator from consuming fuel, but fuel that is already burning will continue to burn.