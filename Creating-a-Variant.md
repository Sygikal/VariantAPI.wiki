Variants are stored in `data/<namespace>/variants/`.
Simply create a datapack and a json file with the following:

# JSON
`data/morevariants/variants/sheep/patched.json`
```
{
    "entity": "minecraft:sheep",
    "texture": "morevariants:textures/entity/sheep/patched.png",
    "weight": 1,
    "features": [
        {
            "type": "variantapi:custom_wool_feature",
            "texture": "morevariants:textures/entity/sheep/wool/patched.png"
        },
        {
            "type": "variantapi:custom_sheared_wool_feature",
            "texture": "morevariants:textures/entity/sheep/overlay/patched.png"
        },
        {
            "type": "variantapi:horns_feature",
            "texture": "morevariants:textures/entity/sheep/horn/horns_beige.png"
        }
    ]
}
```
- `overlay`: Optional. Defaults to `false`. Defines whether or not this Variant is an overlay and should have its texture rendererd on top of the base variant.
- `entity`: The Entity identifier that the variant should target (Tags coming soon)
- `texture`: The texture of the variant
- `weight`: How likely this variant is to be selected, the higher the weight, the higher the chance.
- `conditions`: Optional. Array of conditions that must be met for the variant to be selected. You can find more info [here](https://github.com/Sygikal/VariantAPI/wiki/Variant-Conditions).
- `features`: Optional. Array of features that the variant will have. Basically used to define variables. You can find more info [here](https://github.com/Sygikal/VariantAPI/wiki/Variant-Features).
