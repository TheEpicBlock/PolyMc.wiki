A list of the different types of polys, with advice and helpful methods.

## Registering Polys
You register Polys in your entrypoint using the `PolyRegistry` class. The `PolyRegistry` also contains some helper classes, like the `CustomModelDataManager` that prevents 2 polys using the same value. Look at the `PolyRegistry` class to see the other classes available.  
*Help for registering per Poly type:*
* [Item Polys](#item-polys)

## Item Polys
PolyMc provides quite good support for items out of the box. There may be some cases in which you want to modify the poly used however. In most cases it's best to use the `CustomModelDataPoly` as a base.
Example: changing the item used on the client
```

```