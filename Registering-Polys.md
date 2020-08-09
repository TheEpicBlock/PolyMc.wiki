A list of the different types of polys, with advice and helpful methods.

## Registering Polys
PolyMc is based on the PolyMap, which contains all the different Polys for all the Polyables. The Map is made from the data in the `PolyRegistry`. The `PolyRegistry` is what you're provided in the PolyMc entrypoint and is also what you use to register polys. Besides that the `PolyRegistry` also stores some helper classes. The `CustomModelDataManager` for example. They are here to help aid compatibility, for example by making sure a CustomModelData value isn't used twice.

You can look in the `PolyRegistry` class to see all the methods it has available.
## Item polys
PolyMc provides quite good support for items out of the box. There may be some cases in which you want to modify the poly used however. In most cases it's best to use the `CustomModelDataPoly` as a base.
Example: changing the item used on the client
```

```