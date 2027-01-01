---
title: A player is shown how many items they have after closing a container or placing a block the server refuses
kind: bug
cases:
  - world:slot-sent-as-container-closes
  - world:block-placed-refused
---

# A player is shown how many items they have after closing a container or placing a block the server refuses

**Vanilla:** two things leave a player with a number of items on their screen that isn't what they have, until that slot next changes or they open a container.

- **Closing a container.** A client drops every slot it's sent for a window it has closed. What a player picks up just before they close a chest is sent for the chest's window, and `AbstractContainerMenu.transferState` then takes it for what the client has. With 200 ms of latency, 6 of 10 pickups within 100 ms of the close stayed unseen.
- **A block that's refused.** A client puts the block down and takes one off the stack by itself. Where the server refuses it, as with a cow in the way that the client hasn't been told of, `ServerGamePacketListenerImpl.handleUseItemOn` sends both blocks back, but not the stack.

**Calcite:** sends the slot once more, in the player's next slot updates.

- **As a player closes a container**, the slots of their own inventory that were sent for its window in the last second go out again as the inventory menu's, `closed_by_client` in [`src/server/network.calx`](../../src/server/network.calx). Not where the server closes it, as the client then hears of the slots first.
- **After a click that should have placed a block and didn't**, the slot of that hand goes out, `block_refused`. Not in creative mode, where nothing comes off the stack.

[`src/test/slots_again.calx`](../../src/test/slots_again.calx) checks both, and that nothing more is sent to a player who does neither.

**Why:** the items were never lost, but the player thinks so. Nothing in the game itself changes.

No rig scene does either yet, so the cases name what one would check.
