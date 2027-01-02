# GamePad Support v1.0.3

Play ICARUS on Steam PC with Xbox or PlayStation button prompts. Set your own controller shortcuts, adjust stick sensitivity and switch back to keyboard and mouse when you need them.

[Download v1.0.3 with README](https://github.com/VariantCreator/GamePad-Support/releases/download/v1.0.3/GamePad-Support-1.0.3.zip) · [Download just the PAK](https://github.com/VariantCreator/GamePad-Support/releases/download/v1.0.3/IcarusPadSupport_P.pak)

Choose one download. If you use the ZIP, extract it first. Both contain the same controller PAK for **ICARUS Week 265** (3.1.3.161830).

## 🔧 Controls and deconstruction hotfix

**Already using v1.0.3?** Replace the old PAK even if the name matches. This update keeps your bindings and fixes a crash when scrolling through keybindings with the D-pad.

You can now assign one button or a pair to **Destroy Building Piece**. The controls on the right of the screen show larger button icons. If you used **D-pad Up** alone as a workaround, select **Destroy Building Piece**, hold **RB / R1**, press **D-pad Up**, release both and apply. You can then put **Map** back on **D-pad Up** if needed.

## ⚠️ Upgrading from an earlier version

**Take a screenshot of your custom controller bindings before updating.** The first time you use Controller mode in v1.0.3, everyone’s controller buttons reset to the mod defaults. This clears custom button assignments and two-button combinations.

Older layouts could put hotbar cycling on the D-pad and leave the suit light unbound. After the reset, tap **LB / RB** or **L1 / R1** to cycle tools. Press **D-pad Left** for the suit light and **D-pad Right** for the large slot.

This happens **once**. Set your shortcuts again in **Settings → Controls** and apply. They stay saved when you restart. Your keyboard and mouse bindings, sensitivity settings and Xbox or PlayStation icon choice stay the same.

## 🛠️ New in v1.0.3

- Hold **LB / L1** to open the wheel. Choose **LARGE** between **0** and **1** to equip the item to the right of your toolbelt.
- Use **D-pad Up / Down** in **Load** to move past the visible saves. Follow the gold outline and press **A / Cross** to select.
- Jump between your backpack and a bench or loot bag with **LT / L2** and **RT / R2**. Swap different items in the same inventory by moving a full stack onto an occupied slot.
- Use the bumpers to change station tabs. In Tech and Talents, pan with the **right stick** and move between nodes with the **D-pad**.
- Tune cursor precision, acceleration, deadzone and riding sensitivity in **Settings → Controls**.

## 💬 Feedback

Some menus may still need a mouse. Please [send feedback](https://github.com/VariantCreator/GamePad-Support/issues) with your controller, the screen and what happened. If a tooltip is missing, name the item or control and mention whether the tooltip appears with a mouse.

## 📦 Install

1. Close ICARUS and any controller mapper before you start. Remove **-NoGamepad** from Steam launch options if you added it.
2. Open **Steam → Library → ICARUS → Manage → Browse local files**. Open **Icarus → Content → Paks → mods**. Create **mods** if it is missing.
3. Copy **IcarusPadSupport_P.pak** into **mods**. Replace the previous controller PAK. Keep only one copy active, including copies inside merged PAKs.
4. Keep older controller builds and separate controller add-ons outside **mods**.

[Helicopter & Gyrocopter Mounts](https://www.nexusmods.com/icarus/mods/394), [Dova Base Locks](https://www.nexusmods.com/icarus/mods/325) and [AntiCheat](https://www.nexusmods.com/icarus/mods/420) are optional. Install each original mod separately if you want it. Its controller support is included and takes effect on the next launch. You can keep the same controller file when adding or removing those mods.

Controller navigation looks for the installed lock and admin menus when they open. The flight controls and lock shortcut use shared game assets. Changes to those assets or to a mod's menus can affect compatibility.

Other mods that replace the same menus or keybindings can take priority. To uninstall, remove the controller PAK. Changes made in Settings can remain saved.

## 🎮 Controller setup

For Xbox, open **Steam → Library → ICARUS → Properties → Controller**. Set the per-game override to **Disable Steam Input** and launch normally. Use one controller path at a time.

For a PlayStation controller, try direct input if Windows already exposes it as an Xbox-compatible gamepad. Otherwise try **Enable Steam Input** with Steam’s standard **Gamepad** template. Avoid keyboard and mouse templates. Icon choice controls the artwork and does not add a controller driver.

Open **Settings → Controls → General**. Choose **Controller** for **Input Type** and **Xbox** or **PlayStation** for **Controller Icons**. Apply the settings. Select **Keyboard** to return to keyboard prompts and keyboard rebinding. You may need the mouse for initial setup.

The buttons at the ends of the **Settings** tabs show your current **Previous Menu** and **Next Menu** assignments. Change them in **Controls → Keybindings**. The D-pad, confirm and back stay reserved for navigation.

Open **Settings → Control Scheme** to see current buttons for gameplay, shortcuts, menus and items. The guide follows your selected layout and saved controls. A grey **UNBOUND** label means that shortcut needs a button. You can still open the inventory, map and crafting pages through **View / Share**.

## ⚙️ Change a control

- In **Controls → Keybindings**, point at a binding or focus it. Press **A / Cross** to start. Press the new button, or move a stick for a movement axis.
- Inventory, Crafting, Tech, Map, Destroy Building Piece, Toggle Menus, hotbar slots, Hands, Hide UI, Hide Quest UI, Photo Mode and Bestiary shortcuts support two-button combinations. Hold the first button, press the second and release both. To clear a combination, bind a single button instead.
- With the defaults, start a pair with either bumper, **D-pad Up**, **D-pad Right** or **View / Share**. If the first button fires an action immediately, choose another or reassign that action first.
- For example, **LB + A** or **L1 + Cross** can select a hotbar slot while **A / Cross** alone still jumps. If a pair is taken, the row names the action. Release both buttons and try another pair. **RB / R1 + D-pad Up** is reserved for deconstruction.
- Press **Menu / Options** or **Esc** to stop listening. **Cancel** keeps a conflicting assignment. **OK** can remove it from the other action. Check both rows before leaving.
- Find **Controller Sensitivity** in **Gameplay → General**, just below **Interact Timer Length**. The same slider appears below **Mouse Sensitivity Y** in **Controls → General**. Stick look runs from 0.25× to 6×. Mouse sensitivity stays separate.
- On a controller slider, tap **A / Cross** to edit, adjust with **D-pad left / right** and confirm again to save. **B / Circle** cancels the edit. You can also hold **A / Cross**, move the left stick horizontally and release to save. A mouse drag still saves on release.
- **Pad Aim Speed** scales controller look while you hold the current **Alt Fire** button. The range is 0.1× to 2×. Toggle aiming and aiming with the mouse are separate.
- **Pad Look Deadzone** ignores small stick movements. **Pad Look Curve** ranges from linear at 0 to a softer center at 1. Set **Pad Invert Y** to 1 to reverse vertical look. These settings leave menu movement alone.
- **Pad Mount Sensitivity** changes camera and steering response while riding. On supported aircraft it adjusts the view. Use **0.25×** for slower movement or increase it up to **6×**.
- If the circle drifts, raise **Pad Cursor Deadzone**. Increase **Pad Cursor Acceleration** for gentler starts. Set **Pad Cursor Precision** to **1** for finer control near targets. You can still cross empty space quickly at full stick travel.
- Check **Interact**, **Alternate Interact**, **Drop Item** and both hotbar directions before playing. Assign a free button to any **UNBOUND** action you need.

## 🧭 Menus and items

**Reading tooltips** — Move the circle with the **left stick** and pause over an item, buff, recipe, talent or Tech Tree entry. This includes storage and crafting benches. Move away to dismiss the tooltip.

**Using the D-pad** — Follow the gold outline. Press **A / Cross** to select the highlighted control and **B / Circle** to go back. In a dialog, check the highlighted choice before confirming.

**Xbox View** (two overlapping rectangles) or **PlayStation Share / Create** opens the last menu page. Use **LB / RB** or **L1 / R1** to cycle through Inventory, Crafting, Tech, Talents, Map and Accolades. Assign **Inventory** in Keybindings if you want a direct shortcut.

On the main menu and character list, move **up / down** and press **A / Cross** to select. From the character list, move right to **Select Character**. Use **left / right** for world cards. Point at a server row and release **A / Cross** on the same row to select it. The game handles join conditions and prompts.

In Settings, use the bumpers to switch tabs. **D-pad left and right** also change tabs while a tab heading is selected. Point with the **left stick** and press **A / Cross** to activate a focused button. To change **Previous Menu** or **Next Menu**, choose a free button. Confirm, back and the D-pad stay reserved. Trying to assign one of those buttons ends capture and keeps your previous page button. An empty page binding uses the default bumper or the free bumper if you switched sides. Check **Control Scheme** to see the active page buttons.

Use **D-pad up / down** to scroll a settings page. You can also hold **A / Cross** over the right edge of the list and move the left stick vertically. Point at a choice and press **A / Cross** to cycle through it. **B / Circle** uses Back when a dialog or editor isn’t active. During binding capture, use **Menu / Options** to cancel.

Open **Load** and move through the save list with **D-pad Up / Down**. The list scrolls as the selection reaches the edge. Select the prospect with **A / Cross**, then choose **Load**. In the Launch popup, check which button is highlighted. Focus starts on **Cancel** unless the pointer is over **Launch**. Use **D-pad left** to move to **Launch** or point with the **left stick**. Press and release **A / Cross** to confirm. Press **B / Circle** while holding confirm to cancel that press. Press Back again to leave the dialog.

| Action | Xbox | PlayStation |
|---|---|---|
| Point and hover | Left stick | Left stick |
| Confirm / back where supported | A / B | Cross / Circle |
| Scroll a list without section shortcuts | LT / RT | L2 / R2 |
| Scroll a horizontal list | D-pad left / right | D-pad left / right |
| Drag a standard scrollbar | Hold A and move left stick | Hold Cross and move left stick |
| Previous / next tab | LB / RB | L1 / R1 |
| Move between inventory slots | D-pad | D-pad |
| Pick up and drop using the D-pad | Tap A, move, tap A | Tap Cross, move, tap Cross |
| Drag a stack | Hold A, release over the slot | Hold Cross, release over the slot |
| Cancel a carry or drag | B | Circle |
| Quick transfer / item menu | Y / X | Triangle / Square |
| Transfer items of the same type | Hold LS click and press Y | Hold L3 and press Triangle |
| Take half / take one | Hold LS / RS click before grabbing | Hold L3 / R3 before grabbing |

To remove a cancellable buff, point at the **×** on its icon under **Status Effects**. Press and release **A / Cross** on the same ×. Move away before releasing to cancel.

Point at a wide list with the left stick, then press **D-pad left / right**. A focused horizontal list also works when the pointer is away from it. The list must be wider than its window.

To drag a visible scrollbar, point at the bottom bar of a horizontal list or the right edge of a vertical list. Hold **A / Cross**, move the left stick along the track and release. **B / Circle** while holding confirm cancels the drag. The server browser and some other lists use different scroll controls. The shared drag gesture doesn’t cover those lists.

From a focused **Inventory** or **Crafting** header, press **D-pad down** to enter the grid. Use all four directions to move by slot. Tap **A / Cross** to pick up a stack and tap again at its destination. Press **B / Circle** to cancel before switching panels.

To swap different items in the same inventory, pick up a full stack and choose an occupied slot. Both items must fit their new slots.

When looting, check whether **Take All** is highlighted before pressing **A / Cross**. To move one stack from a bench, container or loot bag, press **RT / R2** from your pack, highlight the stack and press **Y / Triangle**. Use **LT / L2** to return to your pack.

To drop an item into the world from personal Inventory or Crafting, hold **A / Cross** on the stack, point at **Item Drop Area** with the left stick and release. You can also carry it with a tap and confirm over that area. Use **B / Circle** to cancel. This shortcut is disabled in orbit.

Look for **Options / Split** in the shortcuts below the items. Inventory and personal crafting use two lines. Storage and stations use three.

Use the **D-pad** to travel between visible slots. Press **down** from the bottom of the inventory to reach the hotbar, then move **left / right** along it. Press **up** to return. Scroll first if the destination is outside the panel.

For item options, highlight a stack and press **X / Square**. Use **D-pad up / down** in the list and release **A / Cross** on **Split**, **Consume**, **Repair** or another available action. **B / Circle** backs out. Split uses the game’s usual stack split.

Point at **Type** and use **A / Cross** or **D-pad left / right** to cycle sort modes. Press **Sort** separately. For a whole container, use the game's **Take All** control or assign **Loot All** to a free button in Controls.

In the container's mount list, use **A / Cross** on a highlighted creature to move it between **Nearby** and **Allowed**. Check the list before choosing **OK** to apply it.

For a stick drag, point at the source stack first. Hold the stick click for the amount you want, then hold **A / Cross** to pick it up. Release the stick click, move to the destination and release **A / Cross** to drop. These item buttons stay fixed when you change gameplay bindings. The circular pointer slows down near common buttons and item slots.

## 📖 Field Guide and Accolades

Assign **Open Field Guide** in Controls to see the shortcut on creature and fish unlock notices. The shortcut stays hidden while unassigned.

In the **Field Guide**, use the **D-pad** to browse. Use **LT / RT** or **L2 / R2** to jump between sections. For the small **Set** list on an item page, put the circle over the icons and use **D-pad Up / Down**. Press and release **A / Cross** on a category, recipe or linked ingredient to open it.

At a **Contact Device**, browse with the **D-pad** and scroll with the bumpers. Press **A / Cross** to select.

In **Accolades**, move down from the category row or point at a tile. Press **A / Cross** to keep its details open. **B / Circle** closes the details. Moving to another tile also dismisses them.

## 🌳 Tech and Talents

Use **LB / RB** or **L1 / R1** for the main pages. Use **LT / RT** or **L2 / R2** inside Tech and Talents to change tiers or trees. Pan with the **right stick** and move between nodes with the **D-pad**. You can also drag the bottom bar in Tech or the right bar in Talents. Point at a node with the **left stick** or follow the gold outline. Press and release **A / Cross** on the same node to spend a point. Moving away or pressing **B / Circle** while holding confirm cancels the press.

- **Player and Solo Talents** support **X / Square** to request a refund outside a prospect. The game checks eligibility and cost.
- **Tech** points can be spent in a prospect. The character-screen tree is read-only. There is no controller refund for Tech.

**B / Circle** cancels a drag before backing out of a menu. In the world it uses your saved gameplay binding.

## 🛠️ Crafting and map

- In personal crafting, press **RT / R2** to move from your inventory to recipes to the craft controls. **LT / L2** goes the other way. At a bench, the triggers also let you reach the device inventory. Available sections depend on the station. Keep page changes on the bumpers to leave both triggers free. Finish or cancel an item move before changing sections.
- In Recipes, use **A / Cross** on a category, **Craftable**, **Sort** or **Search**. You may need a keyboard to type.
- If **Craft** is unavailable, the section can still open on a quantity button or another enabled control. Use the **D-pad** within a section. In the craft controls, move through Craft, the quantity buttons, the queue and its available actions. Press **A / Cross** to activate the focused button.
- Use the **D-pad** to highlight a recipe. Press and release **A / Cross** to craft it when the ingredients, queue and station allow it. At some stations, first focus a recipe with the stick. Press **B / Circle** to cancel a held confirmation.
- For a preview before crafting, use the **left stick** to point at a recipe. Press and release **A / Cross** over the same tile. Move to the quantity arrows or **Craft** and confirm again. Automatic machines choose their own recipe.
- Over the map, use the **left stick** to point, the **right stick** to pan and **LT / L2** or **RT / R2** to zoom out or in. Press and release **A / Cross** on the map to add or remove a marker.
- The recipe, item and map buttons use fixed controls. The page buttons follow your menu bindings.

## 🏕️ In the world

| Default | Xbox | PlayStation |
|---|---|---|
| Move / look | Left / right stick | Left / right stick |
| Sprint / crouch | LS / RS click | L3 / R3 |
| Interact / alternate | X / Y | Square / Triangle |
| Jump / reload | A / B | Cross / Circle |
| Aim / use tool or fire | LT / RT | L2 / R2 |
| Cycle numbered slots | Tap LB / RB | Tap L1 / R1 |
| Hotbar wheel | Hold LB | Hold L1 |
| Suit light / backpack | D-pad left / right | D-pad left / right |
| Map / camera | D-pad up / down | D-pad up / down |
| Open menus / pause | View / Menu | Share or Create / Options |

Tap a hotbar button to cycle through **1–9 and 0**. Use **D-pad Right** to reach the large backpack slot **G** directly. **Hands** keeps its own assignment.

The **hotbar wheel** includes all ten numbered slots and the **LARGE** slot at the upper left between **0** and **1**. Close the inventory and hold **LB / L1**. Point the **left stick** at a slot and release the bumper. Center the stick before releasing to cancel.

The default layout uses **Y / Triangle** for Alternate Interact. Hold that button when the object offers pickup. If the hint reads **UNBOUND**, check for another action using the same button before assigning it.

## 🐾 Mount inventory and skills

On a mount's **Inventory** tab, press **D-pad Down** to enter cargo. Use **LT / RT** or **L2 / R2** to move between your backpack and the available cargo, heavy cargo, saddle and attachment slots. Use the **D-pad** within a grid. Use the page bumpers to switch tabs.

On **Skills**, point at a skill with the left stick. Press and release **A / Cross** over the same skill. Press **B / Circle** before releasing to cancel. The game checks available points, requirements and ownership.

## 🔌 Wire and pipe networks

Open the network inspector with your wire or pipe tool. Use the **left stick** to point or the **D-pad** to move between visible controls. Press **A / Cross** to expand a group, toggle a device or assign priority. Use **LT / RT** or **L2 / R2** to scroll. **B / Circle** closes the inspector.

## 📡 Beacon, sign and painting icons

Open the icon list on a beacon, sign or painting and use **D-pad left / right** to browse. On a sign, select **Icons** first. The selection wraps at either end. Use **A / Cross** to choose an icon and move to **OK**. Confirm again to save. Use **up** to return to the list, **down** for OK or **B / Circle** to leave without saving.

## 🔨 Building and upgrades

- **Change shape or size** by holding **Reload** (B / Circle) for a quarter second while placing a piece. Point the **left stick** at the variant, then release Reload. For half or quarter floors, equip **Wood Halfpieces** or **Stone Halfpieces**. The available sizes depend on the piece.
- **Rotate** by tapping Reload to switch rotation mode. Use **Fire** (RT / R2) to place.
- **Deconstruct** by aiming at a fully repaired piece in reach. You can leave your hammer and building pieces in your pack. Hold **RB / R1**, then hold **D-pad Up** with it for half a second. Release either button early to cancel. The wheel stays closed. Tap **RB / R1** by itself for the next slot.
- The default combination works even if **Map** is unbound. If you assigned a single button to **Destroy Building Piece**, press that button instead. Check the **Deconstruct** prompt for your current shortcut.
- **Upgrade a wall** by bringing the crafted replacement wall in your inventory. Equip the hammer and repair the existing wall with **Fire**. Hold **Reload**, point the left stick at the material and release. Aim at the repaired wall and press **Alt Fire** (LT / L2). A successful replacement uses the new wall.

## 🛰️ Loadout, Workshop and Bio-Lab

Use **LB / RB** or **L1 / R1** to change between **Home**, **Loadout**, **Workshop** and **Bio-Lab**.

- **Loadout** — Use the triggers to move between panels. Browse with the D-pad and check the highlighted item or drop before selecting it.
- **Workshop** — Pan with the right stick and select a node with **A / Cross**. When buying, selling or exchanging currency, check the amount and the highlighted choice before confirming.
- **Bio-Lab** — Press **LT / L2** to reach your weapons or **RT / R2** for the shop or upgrade slots. Highlight the weapon or recipe and press **A / Cross** to inspect it.

While spectating, use **Fire** and **Alt Fire** to switch players.

Some actions start unassigned. Bind them in Controls. Some fixed instructions and custom panels still need a keyboard or mouse.

## 🔒 Optional locks and admin menu

With Dova Base Locks installed, look at a lockable object and hold **LB + RB** or **L1 + R1** together for about 0.35 seconds. In the lock and admin menus, use the **left stick** for the cursor or the **D-pad** for focus. Select with **A / Cross** and go back with **B / Circle**. Keep a keyboard available for PINs and text fields. Keyboard players can still hold **Shift** with their Interact key and press **Esc** to close. Avoid binding other actions to this pair. The standard hotbar uses individual bumper releases.

In **Dova Locks** and **Ward**, use the **D-pad** to move down the page and left or right across a row. To drag a scrollbar, point at the track, hold **A / Cross** and move the **left stick**. Press **B / Circle** before releasing to cancel the scroll.

With AntiCheat installed, find **Admin Menu & Anti Cheat** in **Settings → Controls**. If the row shows **UNBOUND**, assign a free controller button. To use F8, switch to Keyboard and assign **F8** if it is free. Some messages from the original mod still mention F8. Use the key you assigned. Your existing permissions still apply. You may need a keyboard for PINs and other text.

If you plan to remove AntiCheat and want to reuse one of its shortcuts, change the assignment first. A saved binding can still appear as a conflict after that menu disappears. Cancel a conflict if you want to keep the old shortcut.

## 🚁 Optional aircraft

Aircraft controls match **Helicopter Mount 0.5.2 (Corners)**. Steer with the **left stick** and look with the **right stick**. Hold **LB / L1** while moving the right stick for Free Look.

| Default | Xbox | PlayStation |
|---|---|---|
| Climb / descend | RT / LT | R2 / L2 |
| Boost | LS click | L3 |
| Headlights | RB | R1 |
| Hover (helicopter only) | RS click | R3 |
| Show or hide flight hints | D-pad Right | D-pad Right |
| Change camera | D-pad Down | D-pad Down |

Check the aircraft actions in **Settings → Controls**. An assigned flight button takes priority. Otherwise climb, descend, boost and headlights follow **Fire**, **Alt Fire**, **Sprint** and **Next Menu** respectively. Clearing a flight binding can leave its shared or default button active.

To sort aircraft cargo, point at the field beside **Sort**. Use **A / Cross** or **D-pad left / right** to choose **Type**, **Weight**, **Stack** or **Name**. Select **Sort** to apply it.

Keep a **parachute** on your hotbar. Release **Jump** after leaving the aircraft, then press it again while falling. The default is **A / Cross**. If you changed Jump, use your new button. The aircraft mod still decides when you can exit and deploy.

## 🤝 Shout-outs

Thanks to everyone who sent feedback and screenshots, especially those who caught the scrolling and inventory issues.

Also by me · [Proximity Voice Chat](https://www.nexusmods.com/icarus/mods/447)

*Unofficial community mod. ICARUS was developed by [RocketWerkz](https://store.steampowered.com/developer/rocketwerkz).*
