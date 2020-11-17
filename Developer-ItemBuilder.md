<h3>Developer ItemBuilder</h3>
<p>
With the built in ItemBuilder you can create in few step an custom item.<br>
Here are few examples<br>
</p>

<b>DisplayName</b>

```
ItemStack itemStack = new ItemBuilder(CompatibleMaterial.STONE.getMaterial())
  .setDisplayName("Test Item")
  .toItemStack();
```

<b>Enchantments</b>

```
ItemStack itemStack = new ItemBuilder(CompatibleMaterial.STONE.getMaterial())
  .addEnchantment(Enchantment.DAMAGE_ALL, 1)
  .toItemStack();
```

<b>ItemFlags</b>

```
ItemStack itemStack = new ItemBuilder(CompatibleMaterial.STONE.getMaterial())
  .addItemFlag(ItemFlag.HIDE_ENCHANTS)
  .toItemStack();
```

<b>Lores</b>

```
ItemStack itemStack = new ItemBuilder(CompatibleMaterial.STONE.getMaterial())
  .addWhiteSpaceLore()
  .addLore("My Custom Item")
  .toItemStack();
```

<b>Armor Color</b>
```
ItemStack itemStack = new ItemBuilder(CompatibleMaterial.LEATHER_CHESTPLATE.getMaterial())
  .setArmorColor(Color.TEAL)
  .toItemStack();
```