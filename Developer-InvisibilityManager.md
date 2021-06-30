<h3>Developer InvisibilityManager</h3>
<p>
With the InvisibilityManager you can hide or unhide players in x radius.<br>
</p>

<b>Create object from constructor</b>

```
InvisibilityManager invisibilityManager = new InvisibilityManager ();
```

<b>Get players in radius</b>

```
final List<Player> playersWithin = invisibilityManager.getPlayersWithin(player, 10);
```

<b>Hide players</b>

```
invisibilityManager.updateEntityList(playersWithin, false);
```

<b>Show players</b>

```
invisibilityManager.updateEntityList(playersWithin, true);
```

