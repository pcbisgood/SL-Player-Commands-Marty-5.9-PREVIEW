# Player Commands

**What the players can write in the chat, made safe.** The windows of the game speak to the server with commands. A player can write them too, with any number and at any moment. This release makes the server ready for it.

**Shinsoo Lab** release for **Metin2 Marty 5.9**

![An item for sale runs out of time, and leaves the shop by itself](images/shop-item-expired.jpg)

*An item for sale runs out of time: it leaves the shop by itself. The rest goes on selling.*

## What changes

- **Items in use are safe.** An item used up or expired while it is in a trade, in a private shop or in the cube does no more damage. The shop takes it away, the cube forgets it, the trade closes with a message.
- **Long answers are cut where they should be.** The server never sends more than it wrote.
- **Numbers are checked.** What is out of range is refused, and not used all the same.
- **Duels only with who you can see.**
- **The password of the storage cannot be guessed** by trying again and again.
- **The tax of the monarch** respects its limits and its week of waiting, and the notices are translated.
- **The logs stay clean.** Wrong commands do not fill the disk.

![An item in a trade runs out of time, and the trade ends without damage](images/trade-item-expired.jpg)

*The same in a trade: both accept, the server sees that the item is gone and closes the trade.*

## What does not change

Names and answers of the commands stay the same, so every window goes on working. Only the game server changes: no new client, no database. English, Italian and German texts.

## Status

Played on Windows, one channel, with two players. Trades, sales and the cube work as before. Not tested yet: buildings of the guilds, more channels, FreeBSD and Linux.

> This page is a preview: it shows the release, it does not contain it.

## Credits

Made by **Shinsoo Lab** for Marty 5.9. The commands are those of Marty: names and purpose stay.

Metin2, its models, icons and sounds belong to their respective owners. The pictures were taken in Marty 5.9.
