<h3>Developer Inventory Static</h3>

<b>Creating Inventory</b>
<p>
Create a new class and extend from the InventoryZocker
</p>

```
public class MyCustomInventory extends InventoryZocker {
```

<p>
Extend the required methods
</p>

```
@Override
public String getTitle() {
  return "My Title"
}

@Override
public InventoryType getInventoryType() {
  return InventoryType.CHEST;
}

@Override
public Integer getSize() {
  return 54;
}

@Override
public void setupInventory() {}
```

<p>The method setupInventory() get triggered, when the player open the inventory.</p>

<b>Adding a item to the Inventory</b>
```
this.addItem(new InventoryEntryBuilder()
	.setItem(new ItemBuilder(CompatibleMaterial.DIAMOND_SWORD.getMaterial())
		.setDisplayName("My Custom Item")
		.addItemFlags(ItemFlag.HIDE_ENCHANTS))
	.setSlot(11)
	.build());
```

<b>Dynamic border</b>
```
// Add this method to the setupInventory() method.
this.fillBorders(); 
```

<b>Open the inventory for a player</b>
```
Zocker zocker = Zocker.getZocker(uuid);
new MyCustomInventory().open(zocker);
```