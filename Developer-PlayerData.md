<h3>Developer PlayerData</h3>
<p>
The PlayerData is a powerful tool. With the functionality you can very easily read and write player data from the storage.<br>

There are some procedures:
<ul>
 <li>Get</li>
 <li>Set</li>
 <li>Insert</li>
 <li>Delete</li>
 <li>...</li>
</ul>
</p>

<b>How does it work?</b>
<p>
The server owner can configure in the configration file, which storage system he want to use. 

Storage options:
<ul>
 <li>SQL</l>
 <li>MySQL</li>
</ul>

To improve the performance it is possible to setup a internal memory cache system or a external cache system with redis.<br>
Calling, example the .get() method from the PlayerData, it load automatic in background (SQL or MySQL) the requested data. No SQL knowledge required! <br>

The structure:<br>
PlayerData -> DatabaseHelper -> DatabaseInterface<br>
<br>
It is always possible to switch between SQL and MySQL.
</p>

<b>Synchron und Asynchron</b>
<p>
The API work mainly only asynchron. It is not recommended to use it synchron.<br>
Every response from the PlayerData give you the object CompletableFuture back. That mean, you have still the possibility to work synchron.
</p>

<b>How I can implement my own data?</b>
<p>
Before we can start there is one thing we need to consider. <br>
The API must be able work with single and multplie servers (network).

It is advisable, to implement following into the configartion file:<br>
</p>

```
MY_CONFIG.set("config.global", true, "0.0.1");
```

<p>
Create preferably in your Main class a method like verifyDatabase() to support multiple servers, we need to add following code:
</p>

```
if (MY_CONFIG.getBool("config.global")) {
  MY_DATABASE_TABLE = "player_my_table";
} else {
  MY_DATABASE_TABLE = "player_my_table_" + StorageManager.getServerName();
}
```
<p>
Now we can start with the table and the columns creation. <br>
This part require SQL knowledge, but there a thousand of online tools to create the table query.<br>
</p>

<b>Create table</b>
```
String createTable = "CREATE TABLE IF NOT EXISTS `" + MY_DATABASE_TABLE + "` (`player_uuid` varchar(36) NOT NULL,`my_column` varchar(36) NOT NULL, FOREIGN KEY (player_uuid) REFERENCES player (uuid) ON DELETE CASCADE);";
```

<p>
Now we need to execute the createTable query. Dont forget to implement the method verifyDatabase() on startup! <br>
</p>

```
if (StorageManager.isMySQL()) {
  assert StorageManager.getMySQLDatabase() != null : "Create table failed.";
  StorageManager.getMySQLDatabase().createTable(createTable);
  return;
}

assert StorageManager.getSQLiteDatabase() != null : "Create table failed.";
StorageManager.getSQLiteDatabase().createTable(createTable);
```

<p>
After the successful setup, you can continue with <a href="https://github.com/Minecraft-Zocker-Pro/MZP-Core/wiki/Developer-PlayerData-Get">PlayerData Get</a> tutorial.
</p>
