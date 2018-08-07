# Item Class
## Used to create items for code blocks.

**Syntax**
```javascript
plot.Item(blockname);
```

**Sample Code**
```javascript
player.giveItem(plot.Item("wool").setDamage(14).setAmount(32).setTag({ display: { Name: "&cRed Wool" } }));
```

### Methods

**.setAmount(Number amount)**

Sets the item's count.


**.setTag(Object tag)**

Sets the item's tag.


**.setDamage(Number damage)**

Sets the item's damage.