<h3>Developer PlayerData Get</h3>
<p>
Before you can start with reading our first data from the storage system, you need to follow the <a href="https://github.com/Minecraft-Zocker-Pro/MZP-Core/wiki/Developer-PlayerData">PlayerData</a> tutorial.<br>
<br>
<b>Read one column</b><br>
Create in your ExampleZocker class a new method:

```
public CompletableFuture<String> getMyColumn() {
  return this.get("my_table_here", "my_column");
}
```

This will call the method from the inherited class and return the value as CompletableFuture object back.
</p>

<b>Read more columns</b>
```
public CompletableFuture<String> getMyColumns() {
  return this.get("my_table_here", new String[]{"my_column_1", "my_column_2"});
}
```

<b>Changing the unique key</b>
<p>
With the default usage of the API it use the player uuid as key and value for receiving the data from the database. <br>
In some cases you want to load non player data.<br>
</p>

```
public CompletableFuture<String> getSomethingElse() {
  return this.get("my_table_here", "my_column", "my_unique_key", "my_unique_value);
}
```
<p>
In background the my_unique_key is the WHERE and my_unique_value is the value of the WHERE query.
</p>