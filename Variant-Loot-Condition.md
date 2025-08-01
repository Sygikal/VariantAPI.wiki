As of 1.1.0 you can add a variant loot condition to your loot tables and it will roll that pool if the entity has the specified variant.

Just add this to the `conditions` array in the loot table.
```
{
    "condition": "variantapi:variant",
    "variant": <variant:id>
}
```