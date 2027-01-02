# Wurm HUD Remastered 0.14.3

<!-- sklotopolis-guide -->

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/01-wurm-hud-remastered.png" alt="Wurm HUD Remastered">
</p>

**Hello, Sklotopolis!**

We’ll happily spend weeks digging a tunnel through a mountain. After five minutes of digging through menus, we’re already asking each other, *“Why the hell is this still so hard?”*

Hats off to the people who made Wurm. You gave us a world we still want to live in after all these years. Some of the windows, though, still look like someone went out for lunch halfway through making them and never came back.

Improving items without mods can be a bloody nightmare. Want to bind a few actions to one key? Ha! First you install Custom Actions. Then you learn your way around the console. It’s little things like these that get on our nerves every single day.

We’re a few players here on **Sklotopolis**. We started **Wurm HUD Remastered** because we want to spend our evenings enjoying Wurm. Every time we trip over an old limitation or a half-finished feature, we ask what we wish the game would do for us right then.

Sometimes it’s as simple as *“Why are all the wagons the same colour?”* Or *“I just made an entire suit of plate armour out of gold. Why is it grey?”*

Left your wagon somewhere in the woods? Click the compass, pick your wagon and follow the line back. Hunting treasure? Read your Loot Map and the route to your next clue lights up on the ground. Wondering what a full Carbs bar actually does for you? Hover over it.

That’s what **Remastered** means to us. We rethink each job, add what’s missing and put it all in one client mod.

**One install. One settings window. Switch on just the modules you want.**  
[Download Wurm HUD Remastered on GitHub](https://github.com/chamomilo/wurm-hud-remastered/releases/latest)

## Map and minimap

**Map.** “Meet me at the east docks.” Which turn was it again? Drop a waypoint, start the navigator and follow the coloured line all the way there. Switch settlements, their boundaries and roads on or off to see just what you need.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/waypoint.png" alt="Full map of Novus with deed boundaries and a cyan navigation line from the white player arrow to East docks">
  <br><em>On Novus, follow the cyan line from the white arrow. Turn left at the crossroads, then right for the docks.</em>
</p>

<a name="hud-map"></a>

<details>
<summary><strong>Find a deed, set a waypoint and share a destination</strong></summary>

Press **M**. Use **Deeds** to show settlements and their boundaries, **Roads** to see the highway network and **Marks** to show your own markers. Search for a deed by name or browse the other Sklotopolis maps.

Left-click an empty spot to create a waypoint. Click the compass, find your destination and choose **Nav**. Use **Share** and **Paste Shared** to help a friend find the same spot.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/waypoint-beam.png" alt="A bright cyan waypoint beam rises above a field in front of a covered wagon on Novus">
  <br><em>Close the map and you can still see where you’re headed. The cyan beam marks the exact spot in the field.</em>
</p>

Just want a note on the map? Right-click a spot and give it a name.

</details>

**Minimap.** Keep the next turn in sight while you ride. Make the minimap bigger or smaller, zoom in on a junction or let the map turn with you. Hover for details and choose whether to see nearby creatures, containers or both.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/mini-map.png" alt="Rotated in-game minimap of Sklotopolis Novus with diagonal roads and deed boundaries, red and green creature markers and blue container stars">
  <br><em>Riding through Novus with the minimap turned to face the way you’re looking. The roads rotate, the labels stay level.</em>
</p>

<a name="hud-minimap"></a>

<details>
<summary><strong>Resize, rotate and see what’s under your cursor</strong></summary>

Press **M** and choose **Mini Map**. Drag the lower left corner to resize the window. Scroll to zoom. Click the compass arrow in the lower right to switch between north up and heading up. Labels stay horizontal as you turn.

Hover over a tile for its coordinates and terrain, or over a marker to see the name of a creature, container, deed or waypoint. In **Mobs** and **Containers**, switch **Show on map** on or off independently.

Switch between **Ground** and **Cave** at the bottom. Set a contour interval to see the slopes around you, or set it to zero to hide the lines.

</details>

## Waypointer

**Water divining.** Use a pendulum as usual. Waypointer reads its English responses in Events. Blue tiles show possible springs on the surface, on received open cave floors and on Remastered maps. Red marks previous readings. Amber means the latest readings disagree with earlier ones. The temporary marker suggests where to take the next reading. A single possible tile still needs a check. Green means the server confirmed a spring.

Open **Waypointer → General → Water divining** to turn the helper on or off. In the console, `wp water` shows progress and `wp water nav` starts navigation to the marker. `wp water undo` removes the last reading. `wp water reset` clears the search. Use `wp water range 10` for a server with material bonuses disabled, or `wp water range auto` to detect the material again. A range of 9, 10, 11 or 12 applies to new readings. The search follows you underground and ends after 15 minutes without a new reading, when you change characters or when you leave the server.

Thanks to [Axeblade](https://github.com/axeblade346/WurmUnlimitedMods/tree/62327e57ea68adc30f200311f96c51c0b204e633/WaterDivining) for the idea and for investigating compatibility with SkloGraphics and bdew's Custom Actions. Axeblade credits Wurmpedia for pendulum clues and bdew for the compass example. Remastered uses its own search and rendering code.

**Waypoints.** Found a good clay pit? Mark the spot where you’re standing or drop a waypoint anywhere on the map. Give the pit a shovel icon and your deed a little house. When it’s time to head home, pick the house and follow the moving line through the trees.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/waypoints.gif" alt="Moving yellow dashes lead from a horse-drawn wagon across a field and into the woods">
  <br><em>Follow the yellow dashes across the field and into the woods.</em>
</p>

<a name="hud-waypoints"></a>

<details>
<summary><strong>Choose a marker, start navigation and set a welcome chime</strong></summary>

Click the compass, open **Waypoints** and choose **Add… → Here** to save your current spot. To mark a place you haven’t reached yet, press **M** and left-click an empty spot on the map.

Pick a house, a shovel or a tall beam under **World style**. Make the beam bright red or choose your own colour. Use **On/Off** to show or hide each marker without losing it. Click **Nav** to follow the route and **Stop** to end navigation.

Set **Arrival radius** to 20 metres on your home waypoint and you’ll hear a welcome chime as you ride up to the gate. Set it to zero for a quiet arrival.

</details>

**Loot Maps.** Treasure hunting gets a lot quicker. Read your map, follow the navigation line and read again where it ends. The navigator looks for a quick route between readings, following trails through the hills and skirting the water. When you reach the final spot, a shovel shows you where to dig.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/loot-map.png" alt="Orange navigation line from a forest road to the next Loot Map reading in the hills">
  <br><em>Follow the orange line to your next reading. Each clue brings you closer to the dig.</em>
</p>

<a name="hud-loot-maps"></a>

<details>
<summary><strong>From the first reading to the final dig</strong></summary>

Waypointer reads the direction and distance clues in Events and updates the next target for you. It uses known roads, slopes and water to find the fastest route it can. Routes can change as new terrain comes into view.

Once the game confirms the spot, the marker changes to a shovel. Use your shovel on the Loot Map, deal with the ambush and open the chest.

</details>

**All your teleports in one place.** Heading home, travelling through a portal or joining a hunt? Open the **Teleport** tab, choose your destination and go. No console commands to remember.

<a name="hud-teleports"></a>

<details>
<summary><strong>Choose a destination and check event times</strong></summary>

Click the compass and open **Teleport**. Check **All Routes** for available trips, prices and cooldowns. Unavailable options are grey. Choose **Home Locations** to pick where you land.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/teleport-home.png" alt="Home destinations including Haven and Outside Haven">
</p>

In **Events**, check when a teleport opens and closes in your own time zone. The hunt can keep going long after the teleport closes. An **≈** marks an estimate.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/04-sklotopolis-events.png" alt="The Events list showing local start, opening and closing times">
  <br><em>In this example, the hunt continues for half an hour after the teleport closes.</em>
</p>

</details>

**Animals and vehicles.** Can’t find your horse or remember where you left the cart? Set a waypoint and follow the navigation line back to it. You can also see which horses are hitched, branded or cared for.

<a name="hud-animals-and-vehicles"></a>

<details>
<summary><strong>Track a cart or a horse</strong></summary>

Right-click **Body** and choose **Manage → Carts and Wagons** or **Manage → Animals**. Or just click the **compass** and open the **Vehicles** or **My Animals** tab.

Refresh the list and click **Track** to mark your horse or cart. Click **Nav** to draw a line to it. If it goes out of sight, the line leads to its last known position. The game’s permissions apply when looking for an animal.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/my-animals.png" alt="Two example horses in My Animals with status, tracking and management controls">
</p>

</details>

**Nearby creatures, containers and items.** Show **only diseased animals** when you’re tending the herd, or **only trolls** when you’re out hunting. Turn on **Show on map** to see them on both the full map and the minimap. You can add containers too. Pick everything in the same window, with no console commands to remember.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/show-on-map.png" alt="The same stretch of road on the full map and minimap, with green horse dots, red wolf dots and blue stars for crates">
  <br><em>Full map on the left, minimap on the right. Here the green dots are horses, the red dots are wolves and the blue stars are crates.</em>
</p>

<a name="hud-nearby"></a>

<details>
<summary><strong>Choose what appears on your maps</strong></summary>

Open **Mobs** or **Containers**, enter names separated by commas and exclude anything you don’t want. Switch on **Show on map** for either list or both. Change a filter and the markers update automatically.

Green means a peaceful species, red means an aggressive one and a blue star marks a container. Hover over a marker to see its exact name. The markers follow movement as long as your client can see the target.

For loose items, search the **Objects / Items** tab. Choose **Add to monitor** to keep a filtered list handy while you play.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/monitor.png" alt="Nearby horses and wolves listed by distance, with the closest horse marked">
  <br><em>The first horse is already marked. Choose Clear to stop tracking it.</em>
</p>

</details>

**Animal Highlighter.** One sick horse in a field of fifty? Spot it in seconds. Open **Creatures Highlight**, choose **Diseased**, pick a colour and switch it on. Every diseased animal in sight gets a bright outline in your chosen colour.

<a name="hud-animal-highlighter"></a>

<details>
<summary><strong>Highlight a specific animal by age or get a waypoint for each match</strong></summary>

Looking for young horses? Select horses under **Exact animal**, choose **Young** under **Exact age** and link the two filters with **&**. Pick an outline colour, click **Apply color** and switch the rule **ON**. Now you can pick out the young horses at a glance.

For **Diseased**, **Champion** and **Unique**, you can also turn on **Auto-mark**. Each matching creature gets its own waypoint as soon as it comes into range. Auto-mark works even with the outline switched off.

</details>

**Tree Hunter and tile highlights.** Looking for a sprouting oak? Pick the species and growth stage, then see the matching trees around you. You can also spot ripe crops and ground your horse can’t cross.

<a name="hud-tree-hunter"></a>

<details>
<summary><strong>Pick trees, bushes, harvests and meteorites</strong></summary>

In **Tiles Highlight**, switch on **Tree Hunter** and choose a colour. You can combine species, age, pruning, harvest and sprout filters.

**Got a tree farm?** Set **Age** to **Overaged**. The trees ready for the axe light up, so you can leave the younger ones growing. Grab your hatchet and chop, chop, chop!

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/tree-hunter.png" alt="Tree Hunter switched on with Age set to Overaged and all other filters set to Any">
</p>

**Don’t ride past another meteorite.** With **Chime** and **Auto-mark** on, you’ll hear a chime and get a waypoint as soon as a fallen meteorite comes into view. You can ride on and come back for it later.

</details>

**Archaeology.** Read your completed report with **Get direction** and the navigator starts automatically. Follow the line straight to your next clue and zero in on the cache faster.

<a name="hud-archaeology"></a>

<details>
<summary><strong>Follow the trail from the report to the cache</strong></summary>

Each time you get a new direction, the same waypoint moves and the route updates. Already found a cache for that deed? Waypointer remembers the exact tile on that server and can guide you back to it. You can also turn on a chime to hear when a report is complete.

</details>

## High-res HUD

**New interface.** All the Remastered windows share the same colours, fonts and controls. Make chat easier to read or turn your inventory almost transparent so you can see what’s happening behind it. Adjust the font size and opacity in each window and see the change instantly.

<a name="hud-interface"></a>

<details>
<summary><strong>Adjust a window without leaving the game</strong></summary>

Click **−** or **+** to change the reading size one step at a time. Drag the green slider next to them to adjust opacity. In Chat and Events, look beside the channel tabs. Each window has its own controls, so you can enlarge chat and keep your inventory compact.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/character.png" alt="In-game Character window with minus, plus and the green opacity slider in the title bar">
  <br><em>Look in the top right, just before the minimise button. The same controls work across Remastered windows.</em>
</p>

</details>

**Multi-language interface.** Enjoy the HUD in your own language. You’ve asked for **English, Brazilian Portuguese, German and Russian** so far. Missing yours? Just ask. We’d be happy to add it.

<a name="hud-languages"></a>

<details>
<summary><strong>Switch languages while you play</strong></summary>

Open **Main menu → Wurm HUD Remastered** and choose your language in the first row. The menus, buttons and tooltips update while you play. Player names and messages from the server stay exactly as you received them.

</details>

**Inventory, equipment and pins.** Pin your bag of vessels to the HUD. Whenever you need a jug or a bowl, double-click the pin to open the bag. Drag the vessel back onto the pin to put it away. One click on a tool pin activates that exact tool, even if it’s tucked inside a bag.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/pins.png" alt="In-game HUD with pins for a bag, rope, barrel, axe, shovel and pickaxe">
  <br><em>Small pins for the bag and rope, bigger ones for the barrel and axe. You choose the size and position of each pin.</em>
</p>

<a name="hud-inventory"></a>

<details>
<summary><strong>Set up your own tool row</strong></summary>

Right-click a carried or equipped item and choose **Pin to HUD**. Drag the pin into place. Choose Small, Medium or, for supported high-resolution icons, Large. A green outline shows which tool you’ve selected.

Right-clicking still opens the item’s usual actions. Pins remember their size and position, and they follow your character between Liberty, Novus, Caza and Infinity. Map waypoints stay with their own map.

</details>

**Build Menu.** One clay bowl for yourself or a whole batch for the village? Pick what you want to make once. The new Build Menu finds the clay in your bags. Click **Craft** for one bowl or choose a number to queue a batch.

<a name="hud-build-menu"></a>

<details>
<summary><strong>Queue a batch or choose the next part of a big build</strong></summary>

Check how much material you have and your chance of success before you start. The numbered buttons use your free action slots and reserve materials for each attempt, so the same lump of clay can’t be counted twice.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/build-menu.png" alt="Clay bowl in the Build Menu with inventory auto-pick, clay stock, success chance and queue buttons from 1 to 10">
  <br><em>One click on Build for a single attempt. The buttons just below it let you queue up to ten.</em>
</p>

Working on something unfinished? Pick a part in **Remaining to finish**. Continue adding that part until you run out or choose a different one.

For a bigger project, search recipes by name or material. Expand the knarr, find its stern and click **Craft** to open that part in the Build Menu. Go back and the recipe is still open where you left it.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/03-knarr.png" alt="The knarr recipe expanded down to the stern, with its Craft button">
</p>

</details>

**Skills.** What do you actually gain from another ten points of Foraging? Open a skill card and compare what you can do now with what comes next.

<a name="hud-skills"></a>

<details>
<summary><strong>Explore 138 illustrated skill, group and characteristic cards</strong></summary>

Press **K** and double-click a skill, or open its card from Build. Check action times, estimated chances and factors affecting skill gain. Follow related skills and look up titles in the card. The **Wiki** button at the bottom opens the full Wurmpedia article in your browser.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/02-foraging.png" alt="Foraging card with an illustration, current skill and quality limits for finds">
</p>

</details>

**Chat and Events.** Read your favourite chats right on the game screen. Keep working at the forge and catch the reply about that spare cart, even with the chat window tucked away.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/chat.png" alt="Example Village and Local messages in green and gold over a Wurm workshop">
  <br><em>Two channels, two colours. You can follow both conversations without switching tabs.</em>
</p>

<a name="hud-chat"></a>

<details>
<summary><strong>Put only the channels you want on screen</strong></summary>

Right-click a chat tab and choose **Show on HUD**. Pick a colour for that channel. Scroll back through the feed with the wheel. You can also adjust the reading size and opacity of Chat and Events separately.

</details>

**Health bar.** Your character comes to life in an **animated 3D portrait** beside your health and stamina. Ever wondered why you should keep **Carbs** full? Hover over any gauge to see what it does, your current level and how it’s affecting you right now.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/health.png" alt="Chamomilo’s in-game portrait beside the health, stamina, water, food, nutrition, sleep bonus and Favor bars">
  <br><em>Chamomilo on the road. While you’re riding, the Disembark button appears just below your gauges.</em>
</p>

<a name="hud-health-bar"></a>

<details>
<summary><strong>What does a full Carbs bar actually do?</strong></summary>

At full **Carbs** you use about **33% less water**. That’s fewer stops for a drink on a long ride. Hover over Carbs to see how much water you’re saving at your current level.

**Calories** slow stamina drain. **Proteins** slow food consumption. **Fats** help Favor regenerate faster and make your sleep bonus last longer. Each tooltip shows the effect at your current level.

Click your portrait to change pose, use the wheel to zoom or right-click for display options. You can also toggle your sleep bonus directly from the bar.

</details>

**Select bar.** See what you’ve selected and what you can do with it. Pick a creature and its **animated 3D portrait** appears alongside its health and quick actions. Want the view back? Switch off the **Pin** next to × and the bar hides five seconds after you move the pointer away.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/select.png" alt="In-game Select bar with a mount at full health two metres away, five quick actions and a pin just left of the close button">
  <br><em>Two metres away and at full health. The little brass pin in the top right controls auto-hide.</em>
</p>

<a name="hud-select-bar"></a>

<details>
<summary><strong>Inspect a target, use quick actions and control auto-hide</strong></summary>

Drag the portrait to turn the model, scroll to zoom and right-click for the selected target’s usual actions. Scroll over the shortcut row to see more actions. The thin bar below shows progress.

Move the pointer back over the bar to keep it open. The five seconds start again when you leave. Turn **Pin** back on to keep the bar on screen.

</details>

**Fighting HUD.** Are your blows landing, or is that troll parrying them? The HUD tracks the blows you trade and recommends a stance. Hover over **Footing**, **Distance** or **Combat Focus** to see what fighting uphill costs you, how far is too far and exactly what you gain by focusing.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/fighting.png" alt="In-game fight against an aged raging troll with 72% health, an estimated 71% hit chance and a recommendation to attack from the left">
  <br><em>Against this troll, switching from right to left gives an estimated 7% better chance to hit. Green marks your stance and gold marks the recommendation.</em>
</p>

<a name="hud-fighting-hud"></a>

<details>
<summary><strong>Read the fight, find better ground and see what Focus adds</strong></summary>

**Should you move?** Hover over **Footing** to see how standing below your opponent affects your combat rating. Hover over **Distance** to check your range in metres and the penalty for being too far away or too close. Move into optimal range and that penalty disappears.

**Is another level of Focus worth it?** In automatic combat, hover over your Focus level to see your current bonuses. Hover over the **Combat Focus** button to compare all five levels and see which one comes next. At level 4 you deal 10% more melee damage. At level 5 you take half the incoming melee damage. Getting hit can lower your Focus.

**Every exchange counts.** With combat learning enabled, the HUD records the incoming and outgoing blows it can identify in your combat log. It distinguishes hits, misses, parries, glancing blows, shield blocks and dodges. You can see the number of observations and kills behind the figures.

**Where should you aim?** Compare hit, parry and glance chances. As you fight similar opponents, the HUD uses those encounters to estimate damage after armour. Hover over a stance arrow for the chance of switching to it. Locked stances are left out of the recommendation.

Hover over a special move to see what it does, how long it takes to wind up and how much stamina it costs. For weapon moves you’ll also see an estimated chance of success.

</details>

**Postbox.** Before you pay for a parcel, look inside the backpack, open the little box inside it and check the enchants on the needle.

<a name="hud-postbox"></a>

<details>
<summary><strong>Inspect a delivery before paying</strong></summary>

Right-click a working mailbox and choose **Postbox**. In Incoming, expand the parcel and select an item to see its quality, damage, expiry and enchantments supplied by the server. Looking is free. Accepting or returning applies to the whole package.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/postbox.png" alt="An enchanted needle inside a small box inside a mailed backpack, with the charge shown before acceptance">
</p>

</details>

**Friends and permissions.** Keep your closest friends at the top of the list, see who’s around and on which server, answer friend requests and start a private chat, all in one window.

<a name="hud-friends"></a>

<details>
<summary><strong>Organise your friends list, send a PM and manage access</strong></summary>

In **Events**, open the **Friends** tab and click **Manage friends** below the list. You can also right-click **Body** and choose **Manage → Friends**. Pin or sort friends, check their last known status and add a short note such as “Lent me the cart at the east gate”. Choose **PM**, type your first line and press Enter to continue in a private tab.

Need to let a friend through the gates? Open **Permissions**, review their individual rights and preview changes to several objects at once. Group access may be missing from the list. Removing a friend leaves existing permissions in place.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/friends.png" alt="Friends window with Mira online on Novus, a note about the cart and her permissions for the wagon Pioneer1">
  <br><em>Mira can ride along without needing permission to drive the wagon or open its hold.</em>
</p>

</details>

## Keybinder

**One key, many actions.** Point at a field and tap your farming key. Your rake comes out and you start farming. Want to harvest and replant too? Put the whole sequence on that key.

Every sequence starts with your keypress. No scripts, no automated movement, no unattended play. **Just a simpler, smarter keybinder.**

When Keybinder creates your first bindings file, it adds 11 disabled examples from the mod, including the **Q** menu, **E** multi-key and **F** sprout sequence. Select your own tools and containers before enabling them. Updates keep your saved bindings and leave deleted examples out, even if you cleared the entire list.

<a name="hud-keybinder"></a>

<details>
<summary><strong>Capture actions, build a sequence or fit a whole menu on one key</strong></summary>

**Teach it by doing.** Click **Capture Action** and perform the action once, even from a server mod’s menu. Choose the tool and target and save. No action IDs to look up or files to edit.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/05-capture-action.png" alt="Keybinder waiting for you to perform an action through its menu">
</p>

**Chain actions.** Use the tool on your belt, find one in a bag or work empty-handed. Target the object under your pointer, your selection, a nearby tile or a 3×3 area. Each press queues only what fits in the free slots.

**Quick Button.** Press the key, click an action and it runs straight away. Use the same key to pray, drink water, open your inventory or your wagon’s cargo hold, or turn on climbing. You can pick something different every time.

**Multi Button.** Hold the key to choose an action, then tap it to run it. Each tap repeats your choice until you switch. Use the same key to chop down trees, dig or farm a 7×7 area. Heading to the orchard? Hold the key, choose **Pick sprout** and you’re ready to go without opening the settings.

**Use the mouse wheel.** Try scrolling to push and pull a piece of furniture, then hold Ctrl and scroll to turn it.

**Archaeology Identify** switches between brush and chisel for you.

**Keep your shortcuts.** Import your Wurm binds, sort and edit them in game, and choose which ones to use for each character and server.

</details>

**Smart Improve.** Bind Smart Improve to **F**, hover over an item and press **F**. It finds the right tool or material on your toolbelt or in your inventory and uses it to improve the item. Need a different tool for the next step? Just press **F** again.

<a name="hud-smart-improve"></a>

<details>
<summary><strong>Set up Smart Improve and choose where it looks for tools</strong></summary>

In **Keybinder**, bind **Smart Improve** to **F** and set the target to **Hovered object**. Keep your pointer on the item. Each time you press the key, Smart Improve checks what the item needs for that step.

With **First toolbelt, then inventory**, you can keep your favourite tools on your belt and leave the rest in your inventory. Prefer to use only the tools you’ve put on your belt? Choose **Take tools only from toolbelt**.

</details>

**Queue monitor.** Did that last Mine click count? See the running action and what’s waiting behind it, including the tool and target when known.

<a name="hud-queue-monitor"></a>

<details>
<summary><strong>See how many actions actually fit</strong></summary>

The current action takes a slot. If you have room for eight actions, clicking fourteen times still gives you eight. The monitor clears when the last action finishes.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/farming-queue.png" alt="Farming in progress, with harvest and replant, repair and pray waiting in the queue">
  <br><em>Still working the field? You can see at a glance that the repair is already queued.</em>
</p>

</details>

## Alarm Clock

**Reminders while you play.** Get a nudge to eat, drink, pray or spend your Favor when it fills up. Need to check the forge in ten minutes? Add a reminder of your own.

<a name="hud-alarm-clock"></a>

<details>
<summary><strong>Set your own alarms and choose how they get your attention</strong></summary>

Choose when food or water is low enough to warn you. Turn on reminders for prayer and meditation, or use **New alarm** for a one-off or repeating timer.

Pick a chime, a message in Events, an on-screen reminder or an animated clock. Alarms keep working when you close the list.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/06-favor.png" alt="A full Favor reminder with a custom message, colour and chime">
</p>

</details>

**Time lock.** Want to finish the roof in daylight? Keep the sky at noon on your screen while your clock and alarms keep real Wurm time.

<a name="hud-time-lock"></a>

<details>
<summary><strong>Set the light for your own client</strong></summary>

Open Alarm Clock, set an hour and minute and enable **Lock time**. Hover over the clock to compare the two times. Turn it off to see the current sky again. The server calendar keeps running.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/time-lock.png" alt="Alarm Clock showing Game time 22:15 and Lock time enabled at 12:00">
  <br><em>It’s 22:15 in Wurm, but you still have the midday sun to work by.</em>
</p>

</details>

## How Wurm looks and feels

**High-res Icons.** We’ve made new high-resolution icons for **over 3,000 objects in Wurm**. Even in a packed backpack you can spot your mallet, pickaxe or sickle at a glance.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/remastered-vs-original.png" alt="Original and Remastered icons for a backpack, mallet, pickaxe, sickle, great helm and compass">
  <br><em>Same six items at the same display size. Original Wurm icons above, Remastered icons below.</em>
</p>

<a name="hud-icons"></a>

<details>
<summary><strong>Recognise parts, materials and rare items</strong></summary>

Tools and their loose parts have matching artwork. The catalogue covers items and world objects in three sizes. Supported icons show material colours, rarity and enchantment effects. If the client can’t tell two variants apart, the original icon stays available.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/high-res-icons.png" alt="Backpack, hatchet, pickaxe, mallet, sickle, helmet and other high-resolution icons">
</p>

</details>

**Material Colors.** Ever made a whole suit of gold plate only to see grey armour? Now it finally gleams gold. An iron pickaxe looks darker than a steel one, and a copper shield has that warm copper colour. You can tell the materials apart on the items themselves and on their inventory icons.

It works for wood too. Build a wagon from lingonberry and the frame is deep red. Build the same wagon from birch and it’s pale.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/wood-lingonberrywood.png" alt="Covered wagon with a deep red lingonberry frame and wheels">
  <br><em>Lingonberry</em>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/wood-birchwood.png" alt="The same covered wagon with a light birch frame and wheels">
  <br><em>Birch</em>
</p>

<a name="hud-materials"></a>

<details>
<summary><strong>Compare the materials in your inventory</strong></summary>

There are colours for 14 metals and 26 kinds of wood. On supported equipment, furniture and vehicles, only the relevant parts change. The wagon keeps its canvas cover and fittings. A blade can change colour while its leather grip stays the same.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/four-metals.png" alt="Pickaxe, shield, breast plate and great helm icons in iron, steel, copper and gold">
  <br><em>Which pickaxe is steel? Look at the head. The wooden handle stays the same.</em>
</p>

</details>

**Third Person View.** With **Orbit**, Wurm renders the world around the camera, wherever you fly it. Glide through a mine entrance, look around underground, swoop back into daylight and dive straight back in.

<a name="hud-third-person"></a>

<details>
<summary><strong>Take the camera from the surface into a mine and back</strong></summary>

Hold Orbit to swing around your character and zoom out for a better view of your build. In flying freelook, the view switches between the surface and the cave as the camera passes through the entrance. Your character can stay right where you left them.

The camera adjusts around obstacles and remembers your view and zoom. With Keybinder enabled, you can put the camera controls on your favourite keys.

</details>

**Quick Turn.** A wagon used to sit level even halfway up a steep hill. Now it tips back on the climb, noses down on the descent and leans left or right across a slope. Turn the horses and the wagon swings round with them straight away.

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/quick-turn.png" alt="Four horses pulling Chamomilo’s covered wagon across a steep grassy slope on Novus">
  <br><em>Look at the driver’s bench. The whole wagon leans with the hillside.</em>
</p>

<a name="hud-quick-turn"></a>

<details>
<summary><strong>What changes when you drive</strong></summary>

Covered wagons, large carts, creature transporters and ship transporters follow the slope of the ground or bridge deck. The drawbar follows the team, and the driver’s view follows the wagon through the turn.

The small cart keeps its usual stance. Underground, vehicles use their usual positions. Speed, steering and collisions still work as they do in Wurm.

</details>

**Startup Screen.** You share your best screenshots on the Sklotopolis Discord. **We put them on your Wurm startup screen!**

<p align="center">
  <img src="https://raw.githubusercontent.com/chamomilo/wurm-hud-remastered/forum-media/07-a-day-of-climbing.jpg" alt="An armoured climber overlooking a mountain valley at sunset">
  <br><em>A Day of Climbing · Original screenshot by FlpSilva, Sklotopolis</em>
</p>

<a name="hud-startup-screen"></a>

<details>
<summary><strong>Choose a favourite or let all 20 scenes rotate</strong></summary>

Pick a scene by name or choose **Random** to see a different view as Wurm loads. Left-click the picture to skip ahead. The original contributors are credited on the community scenes.

</details>

## Connection Fix

When the server closes the connection, Wurm shows its usual disconnect screen so you know it’s time to reconnect.

<a name="hud-connection-fix"></a>

<details>
<summary><strong>When the fix applies</strong></summary>

This module is on by default. It passes a closed server connection to Wurm’s own disconnect handling. You still choose when to reconnect.

</details>

## How to get started

For Wurm Unlimited with Java 8 and Ago’s Client Mod Launcher. Everything runs on your client. Choose English, Brazilian Portuguese, German or Russian in the shared settings.

**1.** Close Wurm and WurmLauncher. Back up your settings, bindings and saved mod data. Check the included **README.txt** for existing mods to disable before launch.  
**2.** Download [**wurm-hud-remastered.zip**](https://github.com/chamomilo/wurm-hud-remastered/releases/latest/download/wurm-hud-remastered.zip). Extract that one archive into **WurmLauncher**, merging the mods folder.  
**3.** Start the game and open **Main menu → Wurm HUD Remastered**. Pick the modules you want. Fully restart the client after changing module switches.

We’d love to hear from you. **Which job in Wurm still takes far too many clicks?** Tell us what you’re doing and which bit gets in the way.

## Which mods can I retire?

If you use these mods for the jobs below, you can cross them off your download list. Turn on the corresponding features in Remastered and you’re ready to go.

- **WurmESP / WurmEspRevisited** — Give creatures coloured outlines and automatically mark Uniques, Champions or diseased animals.
- **Scanner** — Get an alert when a matching animal, Unique or treasure comes into range.
- **Waypoints** — Save a spot, share it with a friend and follow a line back to it.
- **Thource’s Minimap Mod** — Keep a rotating map beside you as you ride, with creature and container markers you can switch on and off.
- **Custom Actions** — Bind a favourite action, a sequence or a quick menu to one key.
- **i2improve (I2I) and Improved Improve** — Let Smart Improve pick the right tool or material for each improvement step.
- **TimeLock** — Keep daylight on your screen while the server clock keeps ticking.
- **Connection Fix** — See Wurm’s disconnect screen when the server closes the connection.

**SkloGraphics compatibility.** Like the SkloGraphics camera and the Remastered minimap? Keep both. You can choose which mod handles each feature they share. Release checks cover SkloGraphics 1.1.3 in both load orders. External windows still depend on the SkloGraphics options, window type and display mode.

<a name="hud-sklographics"></a>

<details>
<summary><strong>Choose your camera, map, minimap and inventory windows</strong></summary>

Open **Main menu → Wurm HUD Remastered → SkloGraphics compatibility**. Pick **Remastered**, **SkloGraphics** or **Vanilla** separately for each of the four settings. Remastered is the default.

The inventory setting also covers chests and bags. Choosing Vanilla for the minimap hides it. Restart the client completely to apply your choices.

</details>

<!-- /sklotopolis-guide -->

## Documentation and release history

Ten selectable Wurm Unlimited client components in one installation, with one
local settings page and one product version.

When at least one component is enabled, Remastered skips the client's
periodic `System.gc()` request in `World.tick` when it recognizes the original
14,400-tick condition. Automatic memory collection and other explicit requests
remain available. To restore the original timer for comparison, start the
client with `-Dremastered.keepPeriodicGc=true` and restart after changing it.
Waypointer reuses its road index when the downloaded file matches the
currently loaded data for that world.

<details>
<summary><strong>Installation, settings and component reference</strong></summary>

## Install or update manually

**Upgrading from 0.10.4 or earlier?** Install `wurm-hud-remastered.zip`
manually once. These clients cannot fetch the current download automatically.
From 0.10.9 onward, automatic updates use the same ZIP as manual installs.
If you already updated through a compatibility download, enter the game once
and restart with automatic updates enabled to finish the migration.

Requires Wurm Unlimited, Java 8 and Ago's Client Mod Launcher. No server mod is
required. Close the entire game client and WurmLauncher before installation.

1. Back up bindings, waypoints, alarms, camera state and mod settings.
   For existing Keybinder users, follow the migration instructions below.
2. Rename old standalone loader descriptors from .properties to
   .properties.disabled: WU-third_person_view, alarmclock, armor-material-colors,
   highres-hud, highres-startup, keybinder, wurm-highres, wurm-waypointer,
   wurm-vehicles-quick-turn and connectionfix.
   Keep predecessor standalone healthbar/selectbar/fighting HUD disabled too.
   Preserve their folders and user data; renamed descriptor settings are read.
3. Extract wurm-hud-remastered.zip into WurmLauncher, merging mods and
   replacing the Remastered descriptor and JAR if present.
4. When manually upgrading from 0.10.4, remove
   `mods/wurm-hud-remastered/wurm-hud-remastered-0.10.4.jar` once. For a
   0.10.5, 0.10.6 or 0.10.7 build, remove its corresponding versioned JAR
   in the same folder. Keep `wurm-hud-remastered.jar` and all saved data.
   For earlier manual upgrades, remove the JAR matching the old version
   (for example `wurm-hud-remastered-0.4.10.jar`) from that same folder.
   The fixed JAR name is already in use in 0.10.8.
5. Start through Client Mod Launcher.

The ZIP contains exactly three files:

    README.txt
    mods/wurm-hud-remastered.properties
    mods/wurm-hud-remastered/wurm-hud-remastered.jar

One JAR contains all ten components' code and their bundled resources.
Resource activation follows each component's switch. Keep the existing
`mods/wurm-hud-remastered/` directory during upgrades. The installer replaces
only the loader descriptor and JAR in mods. Avatar2 remains a separate mod.

## Moving from standalone Keybinder

On the first start with Keybinder enabled, Remastered copies the default
bindings, account states, backups and transfer files from `mods/keybinder/`
into `mods/wurm-hud-remastered/keybinder/`. Keep the old folder until you
have verified the migration. Explicit custom paths remain in effect.

1. Close the entire game client and WurmLauncher. Make a backup outside the
   installation folder of mods/keybinder and these settings files, if present:
   mods/keybinder.properties (or mods/keybinder.properties.disabled),
   mods/keybinder.config and ~/.chamomilo/mod-settings/keybinder.properties.
   Here ~ means your user home directory, such as C:/Users/YourName on Windows.
2. Check that the backup contains these data files:

       mods/keybinder/keybinds.properties
       mods/keybinder/keybinds.properties.accounts

   The first file stores your binding definitions. The .accounts companion
   stores which bindings are enabled for each account; older installations may
   not have it. If you chose a custom Keybind file, back up that actual file
   and its .accounts companion instead, and note the configured path.
3. Rename only the standalone loader descriptor:
   mods/keybinder.properties -> mods/keybinder.properties.disabled.
   If it is already disabled, leave it disabled. Remastered reads settings from
   the renamed descriptor, including a custom dataFile path. Preserve the
   mods/keybinder folder and the settings files backed up in step 1.
4. Follow the manual installation steps above, merging the ZIP into the same
   WurmLauncher folder. The ZIP contains no saved bindings and does not replace
   your Keybinder data files.
5. Start through Client Mod Launcher. In Main menu > Wurm HUD Remastered, check
   that Keybinder is enabled; if you change its module switch, restart the
   entire client. Log in with your usual account and check the binding list,
   assigned keys and enabled states before deleting any backup.

If the list is empty, check Keybinder's Keybind file setting in the Remastered
settings page against the new default or your custom file. A path change takes effect after
a complete client restart and does not move or merge files. Close the client
before copying or restoring data; keep the definitions and .accounts companion
from the same backup together. Retain the original backup if you need to return
to an older standalone version, because newer saves may use a newer format.

For a different game folder or computer, copy the saved definitions and their
.accounts companion, if present, into the corresponding location before
starting the client. Preserve the settings from step 1 and check any custom
path on the destination. Back up destination data before replacing it.

To add old bindings to an existing Remastered collection, use Export all in
the old Keybinder, if available, then Import file in Remastered and select the
exported .keybinder file. Import file expects an exported .keybinder file, not
keybinds.properties. Imported bindings start disabled for review. Check their
keys, tools and targets, resolve key conflicts and enable the bindings you
want to use. Exact item or world-object references may need to be selected
again, especially for a different character or server.

## Common settings and language

Open Main menu > Wurm HUD Remastered or enter remastered settings in the console.
The first row selects English, Brazilian Portuguese, German or Russian for the
whole interface. All enabled modules use this choice, including hover hints.
It is saved once and applied on the HUD thread. For the shared dictionary and
layout checks, see [Interface translations](tools/localization/README.md).

The **SkloGraphics compatibility** group selects the 3rd person view, map,
minimap and inventory windows independently. Each defaults to **Remastered**. Choose
**SkloGraphics** to use that mod's implementation, or **Vanilla** for
the original client behavior. Vanilla has no extra minimap. Restart the
client completely after changing these choices.

The inventory choice covers the player inventory, chests and bags together.
Remastered inventory windows require the High-res HUD module and its inventory
window switch. The Remastered camera requires the Third Person View module.
Both Remastered maps use Waypointer. Disabling a required module leaves its default selection
to SkloGraphics if available. Choosing a different map keeps waypoint tracking,
deed search and compass features available. Use `minimap`, `minimap on` or
`minimap off` in the console to control the Remastered minimap with any full
map. Full map access through M and the game menu follows the map selection.

Shared client integration delivers server events to observers before display filters. Examine metadata is tied to its outgoing request, exact target and recipient; an unrelated vehicle response cannot modify a selected creature. Managed wheel bindings, camera zoom and map/portrait scrolling have explicit ownership. Module switches still require a full restart.

Module switches, including Quick Turn and Connection Fix, precede the
enabled components' settings.
All modules default to enabled. Module switches apply after a complete client
restart; a disabled module is not constructed and installs no hooks. Other
settings identify immediate application or restart requirements.

The default storage root is `mods/wurm-hud-remastered/` in WurmLauncher.
It contains `remastered.properties` (language, module switches, UI state,
camera, alarms and history), `keybinder/`, `waypointer/`, `highres-hud/`,
`combat-knowledge/` and `diagnostics/`. Back up this folder before reinstalling.
Each game installation has its own settings.

On first use the shared file is imported from `~/.chamomilo/remastered.properties`
if the destination is missing. Modules import missing legacy settings sections
and copy their saved data once when enabled. New files take precedence. Old
files stay untouched. Explicit custom data locations and native game files
retain their configured paths.

Settings and language are local. With automatic updates enabled, Remastered
checks GitHub for a new stable release at startup. Features such as Waypointer
also use the network to retrieve map data.

## Cumulative component guide

### Keybinder

Compared with the standalone baseline: [Keybinder v1.0.3](https://github.com/chamomilo/wurm-keybinder/releases/tag/v1.0.3).

Create action chains, Quick menus and Multi variants on a key, with tool and
target selection and the existing command catalogues.

- The queue monitor recovers actions already running when a binding starts and
  follows consecutive server timers. Current retains the sent command name and
  shows the actual game timer phase in parentheses. A brass divider separates it
  from planned actions in both expanded and collapsed views.
- Tool and target details belong to a correlated outgoing single-target command.
  Later tool selections or hover changes cannot rewrite the running row. Area
  requests keep their sent tool and initial target in Current without a duplicate
  planned row, including old bindings with only an area leaf. Repeated tile timers
  retain that context, labelled Sent. Missing observations and conflicting or
  expired matches show unknown
  details. Uncertain matches cannot trigger a remembered queued cancellation;
  clicking Current still explicitly stops the running action.
- Captured menu actions retain their full server menu path, including nested
  area commands. World targets use their display names and exact dispatched IDs.
- The complete action catalogue and spell target declarations were audited.
  Corrected contexts include crafting-window targets, ground equipment, trellis
  sprouts, rift objects, conches, creature Cure spells and Stand up.
- A server prayer charm can have a different action ID from built-in altar Pray.
  Use Capture Action on its actual menu action. Captured Pray keeps that server
  ID and exact target, uses empty hand and hides the irrelevant Tool field.
- Rename executes without consuming a native action-queue slot or adding a
  monitor row, including when the action queue is full.
- Gameplay actions chosen from a catalogue reopen in the same catalogue with
  their action, tool and target selections. This metadata survives duplication
  and export/import. Existing Custom steps stay custom until explicitly changed.

Keybinder preferences are saved in the shared configuration. The old
`mods/keybinder.config` is a read-only import source. The HUD tag is inside
the Remastered JAR.

### Waypointer

Compared with the standalone baseline: [Waypointer v1.10.11](https://github.com/chamomilo/wurm-waypointer/releases/tag/v1.10.11).

Keep waypoints, compass navigation, the full map and minimap, deeds and highways,
tracking, Loot Maps, archaeology, scanners and creature/tile highlights. Large
lists retain viewport-based controls, filtering, sorting and bulk actions.

- Tree Hunter replaces the single Overaged trees rule with a compact framed
  panel, five multi-select filters, a colour picker and one On/Off switch.
  Match age, pruning, harvest, sprouting and species using native tree data
  already received by the client. Chosen filters and colour persist.
- Native modern and legacy render queues skip an indexed draw when its index
  data is unavailable in both GPU and CPU memory. Healthy draws and native
  callbacks continue. This contains the reported shadow-map null-buffer crash;
  it does not identify or repair the producer of missing geometry.
- Coalesced incidents are written by the existing diagnostics worker to
  mods/wurm-hud-remastered/waypointer/waypointer-diagnostics-*.log, without render-thread file IO.
- Moving-creature classification reuses fixed parsing data and bounded tracking
  identities to reduce temporary allocations and GC pressure. Existing tracking
  IDs, account/server isolation, modifier rules and saved records are preserved.
- Diagnostics distinguish client ticks, render queues and frame output. A
  background worker can capture the active stack during a long call. Brief black
  flashes or reappearance of older frames still need live verification; this
  release does not claim a confirmed repair of their presentation/GPU cause.

Open Waypointer with its compass. General settings are now in Main menu >
Wurm HUD Remastered. The default waypoint files, maps, deeds, archaeology data
and navigation logs are imported from `wurm-waypointer-data/` and
`mods/wurm-waypointer/` into `mods/wurm-hud-remastered/waypointer/`.
Network-backed map and deed features retain their existing behaviour.

### High-res HUD

Compared with the standalone baseline: [High-res HUD v0.8.7](https://github.com/chamomilo/Wurm-HighRes-HUD/releases/tag/v0.8.7).

The unified Inventory, Containers, Character, Chat, Events, Build/recipes,
Healthbar, Select bar and Fighting HUD retain their native gameplay actions.

- K opens the skill browser with cards for all 138 skills, groups and
  characteristics. Double-click a skill or use Build skill help to open its card.
  Cards include Overview, Status, Actions, Skillgain, Titles, Relations and Wiki,
  themed artwork and links to related cards. Action tables compare the current
  value with skill milestones. Skillgain separates gain chance and gain amount,
  and lists current influencing factors. Status identifies calculation inputs.
- Enabled Remastered windows override overlapping SkloGraphics presentation.
  Chat and Events retain native channel models, history, input and saved bounds.
  Remastered controls and assets come from the UI embedded in its own JAR.
- Native offscreen-buffer cleanup retires each GPU allocation once, including
  when Offscreen and FBO finalizers run in different GC cycles. It preserves
  shared scene-depth textures and the separate texture/renderbuffer namespaces.
  This prevents a late finalizer from deleting newer resources with reused
  numeric handles. The hook applies when High-res HUD is enabled; disappearance
  of the reported world-only black/stale-frame flashes still needs live testing.
- Pin any carried inventory or equipment item, including nested bag contents,
  through Pin to HUD in its normal context menu. One left click activates the
  exact item as a tool; a double click opens a container. Right click keeps its
  native actions and adds Unpin from HUD, Small (44 px) and Medium (70 px).
  Large (102 px) uses the matching 64 px catalogue icon at 96 px inside
  the frame. Items with only a stock or older 32 px icon omit Large.
- Pins can be dragged and retain item IDs, sizes and positions per server and
  character. Unavailable items keep their saved shortcut. A selected pin has
  a green inner outline, a clockwise travelling bright segment, a lower marker
  and a translucent face. Selecting another world object or inventory row clears
  this state; activating the item again by pin, inventory or hotkey restores it.
- Repeated Craft/Continue clicks and numbered Build queue buttons reserve exact
  item IDs and required masses up to the character's action limit. A numbered
  batch is rejected as a whole if stock or free slots are insufficient. Tools
  remain reusable. Reservations survive intermediate results and appended
  actions, then clear when the queue finishes or is cancelled.
- Auto-pick includes suitable materials inside bags and surplus stock for
  multiple crafts, while preserving manual choices and avoiding duplicates.
  The native hand is added automatically for recipes that need it. Mortar uses
  1 kg each of clay and sand; liquid ingredients reserve only the required mass.
- Glowing server-added metal name prefixes are recognized. Actual temperature,
  mass and the chosen result metal still determine whether material is usable.
- Metal recipe variants share one catalogue row. Multiple options use a localized
  metal suffix; a single option shows its metal and is selected immediately.
  Only catalogued metals are offered. Selection switches the concrete recipe,
  requirements and model, including gold/silver altars. Material-neutral
  assemblies inherit their parts' options; alloy inputs keep their own metals.
- For an unfinished item, select a row in Remaining to finish or a material
  in the store. Continue and queue buttons keep using that component type until
  another is chosen. If it runs out, crafting stops. Reordering the store
  restores automatic selection. An altar can be left needing only its bowl.
- Crafting separates material rarity inheritance from random rarity. Drum Roll
  chance shows the inactive window-opening rate, 1/3600 per second. The random
  outcomes in an active window display Rare 48%, Supreme 4%, Fantastic 0.01%.
  Rare materials do not turn the window-opening trigger into a guaranteed event.
- Recipe catalogue text is 15 px. The selected row's magnifier copies its name
  into name search. Inventory, store and catalogue search fields have a brighter
  orange surface and an amber focus marker. Auto-pick and empty-store help are
  easier to find and support all four interface languages.
- Independent minus/plus controls change window reading text in one-pixel steps
  within +/-2 px. Buttons keep their dimensions. Chat/Events have compact 32 px
  opacity controls. Existing per-window opacity and minimized channel strips
  remain available.

The bundled 2702-recipe catalogue remains a manual Sklotopolis Novus snapshot;
unfinished requirements follow the server. Existing pins, portrait overrides
and combat knowledge are imported into Remastered. Required default resources load from
the single JAR; no loose portrait profile file is installed.

### Alarm Clock

Compared with the standalone baseline: [Alarm Clock v0.3.10](https://github.com/chamomilo/wurm-alarm-clock/releases/tag/v0.3.10).

Keep food, water, prayer, meditation, Favor and custom reminders, including
All on / All off, saved preferences, chimes and reminders while the list is closed.

- The alarm window displays actual game time and adds Lock time with separate
  HH:MM fields. ASCII digits, hours 0-23 and minutes 0-59 are validated. The
  initial lock value is 12:00, with locking off. Valid edits apply immediately.
- TimeLock changes the local sky and lighting while the real calendar and alarm
  deadlines continue. Turning it off immediately restores the normal sky.
- The draggable brass HUD clock has 42 px and 84 px size choices, scaled for the
  viewport. Independent hands follow real game time, including fractional hour
  movement, while a time lock is active. Ringing reminders use the same artwork.
- Hover shows actual time, optional locked time, then enabled alarms and their
  countdowns. Food, water and Favor show their condition when no exact countdown
  is available. Time digits and editors use aligned, centred 20 px body text.

New controls and hints support English, Brazilian Portuguese, German and
Russian. Clock and lock preferences are saved beside the existing alarms.

### Third Person View

Compared with the standalone baseline: [Third Person View v0.5.0](https://github.com/chamomilo/WU-3rd-person-view/releases/tag/v0.5.0).

The published camera behaviour is preserved: third person, held orbit, flying
freelook, smooth zoom, head animation, collision handling and the existing tp
console commands. Its Keybinder command catalogue remains available when the
camera and Keybinder modules are enabled.

- Camera settings now appear in the common local Remastered page. The camera
  view, zoom, orbit direction, existing overrides and saved state are retained.
- One restart-only module switch controls construction and hook installation.
  Disable it and restart the whole client to omit the camera completely.
- The embedded component keeps the original camera commands and uses the
  shared updater and settings file.

No new camera modes or gameplay changes are introduced beyond the published
camera release. A legacy state.properties is read only to import missing camera state.

### High-res Icons

Compared with the standalone baseline: [High-res Icons v0.2.5](https://github.com/chamomilo/wurm-high-res-icons/releases/tag/v0.2.5).

The catalogue supplies inventory, container, equipment, toolbelt and pin icons.
The client keeps its native atlas. Shared cells require a matching name,
template, model or other item metadata. Bare ambiguous IDs keep the native
texture. Material masks and rarity styles work independently of the atlas.

Rare, Supreme and Fantastic use the same configured RGB values for native
rarity text and the animated highlights. Glow, pulse and row backgrounds
remain optional when item artwork is disabled. Magic shimmer animates the
two dedicated sprites for magic water skins and Santa sacks. The effect
can be toggled independently of rarity without loading an external pack.

The runtime catalogue includes 4,146 reviewed artwork families (1,342 items,
2,403 world objects, 51 named atlas slots, 11 wound types, 102 status icons,
45 additional stock atlas cells, 24 server pack cells, two Valrei markers and 166 direct interface drawings),
each at 64/32/16 px with the applicable masks. The harvest almanac also uses
128 px illustrations. The bridge planner, settlement plan and map keep their
native control sizes. Both the map annotation picker and the SkloGraphics
map use the same 30 markers when icon replacement is enabled.
The map also recognises `map.start` and `map.battlecamp` when requested.
The 24 extra `resource2` icons use the cell number when a model is unavailable.
An identified model keeps its own artwork.
All 1,425 stock item templates have artwork, including the 258 that originally
used the question mark. The shared cell 60 stays available for unknown objects.
Supply depots and rift plants with identical names use the matching world model.
The target panel uses the blue crystal for the three rift devices that share
a name and model. A known template ID still selects each device's own icon.
Both generic unfinished items share the same drawing. Guard towers, garden
gnomes, rift stones and crystals use the matching model variant.
The 147 status definitions in `buff.xml` share 102 icon numbers. The native
loader uses those numbers directly, preserving shared effects and their colours.
Nine further symbols on the effects sheet and 36 cells on the object sheets
have no confirmed use. They match only by number and introduce no item aliases.
Body parts, inventory groups
and ingredient categories use their own identities when they share an icon
number. A lit torch, candle, lantern or oil lamp can use its dedicated cell
or the ordinary cell with a matching lit state. Saved group pictograms take
precedence over the default inventory and group artwork.
The 55 bridge sections and 11 wound symbols use dedicated atlas cells across
languages. The wooden abutment and crown have distinct silhouettes. Bridge
combinations with the shared placeholder 60 keep their existing appearance.
It covers the crafting hand, GM sign, lit and unlit wagoner campfires, 14 identified
fragment materials and four fishing rods equipped with both a reel and line.
Paintings share a framed landscape icon, and cargo variants use model information
when the client supplies it.
Food preparation names, named piles, fillets and fixed recipe results reuse
their reviewed artwork. Server-generated names also have additional bindings
for lamps, trellises, fishing rods and Novus crafting results.
Exact native metadata selects the artwork; ambiguous or unavailable matches
retain the existing icon. New artwork continues in the separate development
library. Masters, source references and unfinished masks are excluded from ZIPs.

### Material Colors

Compared with the standalone baseline: [Material Colors v0.5.3](https://github.com/chamomilo/wurm-material-colors/releases/tag/v0.5.3).

Supported world equipment, held/dropped items, shields, helmets, worn armour,
wooden furniture, containers, parts, piles and vehicles retain material colours.

- The supported SkloGraphics configuration now uses palettes and masks only.
  Keep 14 metal and 26 wood palettes, reviewed world masks, neutral armour and
  plank textures, and worn plate/chain material colouring.
- Remove Material Colors' reflections, glints, cave-light compensation, custom
  shaders and reflection metadata in opacity/player atlases. SkloGraphics owns
  those effects; Wurm keeps its normal shader programs and texture compositor.
- Remove obsolete reflection controls and custom pack selection so old saved
  options cannot reactivate a shader pack. The reviewed bundled masks load from
  the module's embedded resource prefix. Existing custom/stock masks take
  precedence where supported; fabric, leather and painted details are preserved.

Existing palette/mask settings and user data remain in use. Complete client
restart is required to stop hooks left in a previous standalone session.

### Startup Screen

Compared with the standalone baseline: [Startup Screen v0.5.2](https://github.com/chamomilo/wurm-highres-startup/releases/tag/v0.5.2).

Illustrated 1920 x 1080 JPEG loading screens retain the native loading text,
progress display and reconnect controls. Legacy 3840 x 2160 custom packs remain supported.

- The 22 images include Northern Lights by Heather and Santa clause style wagon
  by Axeblade, both from Sklotopolis. Other credited scenes include
  A Day of Climbing (FlpSilva), Avallone Docks (Encode), and A Fine Work (Mlemow),
  whose pinto horse looks into the dug pit, plus Need a brew ? (Wolfbane),
  showing a copper-still cellar. Troll King Slayer (Cudlekinz) adds an arena
  battle with a gold title and the credit Cudlekinz | Sklotopolis.
  Silverlake sermons at Revival event (Opene/Sklotopolis) preserves the Revival
  congregation after removing the source screenshot's interface. Death
  (Red Leaf | Sklotopolis) uses a deep abyss, layered clouds and falling fragments.
  Cathedral at Draynor Village (Spyrian, Infinity 6 server of Sklotopolis) shows
  the exterior and interior consecutively. Horses looking so... (Heather)
  shows two grey horses looking back at a third in a forest paddock.
  Titles and source credits are on the images and preserved with the
  embedded collection.
- Choose a named screen or Random. Left-click the loading background to
  advance without waiting for the timer. The cathedral views get 2.5 seconds
  each and stay together. Selecting the cathedral by name holds on its interior
  after the first transition. Other named scenes stay fixed. Random starts with a
  never-shown or least-recently-shown usable image. Subsequent slides normally get
  five seconds and exclude images
  shown this loading session, then prefer those not shown on today's local date.
  If needed, today's images return; after exhausting the session, its flags reset
  and rotation continues. Reconnect begins a new loading session. The common
  config stores each actual presentation's UTC timestamp and current-session
  flag. Fixed selections are recorded too; discarded prefetch is never recorded.
- Images decode asynchronously and load directly from the single Remastered
  JAR. Settings are on the common local page and apply after a full restart.

Existing screen preferences remain compatible. No separate image JAR or loose
startup image directory is needed.

Compact PNG artwork keeps source alpha and window opacity. The pin is
256 x 234, the clock and compass layers are 256 x 256, and shared
material tiles repeat at 128 x 128. Native frames, buttons and icon
atlas geometry are preserved. Other PNGs use lossless compression.
The Full HD loading images use baseline JPEG encoding.

### Quick Turn

Quick Turn 1.0.1 is integrated with a separate On/Off block in Remastered settings.
The switch requires a complete client restart; disabled modules install no hooks.
Cart/wagon, hitch, rider and particle presentation retain the original behavior.
Native movement, collision, camera and outgoing packets remain under game control.
Boats, ridden creatures, dragged carts and passenger-only seats are excluded.
Legacy numeric tuning is read, while the Remastered switch owns startup enablement.
The existing vqt status/on/off commands remain temporary session controls and are
available in Keybinder with localized captions. Disable the standalone descriptor.

### Connection Fix

Connection Fix is on by default. When the server closes the TCP connection,
Remastered sends that event through Wurm's normal disconnect handling. The
Connection Fix switch takes effect after a complete client restart. If present,
rename `mods/connectionfix.properties` to `connectionfix.properties.disabled`
before starting the suite.

## Validation and source

The release build checks component regressions, native UI/input/layout probes,
four-language layouts, geometry, resource bytes and activation isolation. It
also runs fresh packaged shared-loader scenarios and the complete
actual ModLoader lifecycle with all components enabled and all disabled.
The SDK is pinned to high-res UI 0.4.15 and embedded exactly once, retaining
font and component notices. The ZIP whitelist is checked against all three files.

Each component has a README.remastered.md in its features directory with the
same cumulative guide. This public repository contains documentation and the
installation ZIP. Full project sources and development research remain local.
Use this root guide for Remastered installation, settings and package contents.

Sources, research, previews, experimental icon caches and disposable files are
excluded from the installation ZIP. Required licence notices remain in the JAR.
Live GPU rendering and server gameplay require manual verification in the game.


## Interface compatibility

Enabled Remastered interfaces take priority over overlapping SkloGraphics UI.
SkloGraphics remains responsible for other interfaces and world rendering.
Remastered ownership is checked with the supplied SkloGraphics in both hook
orders using only the embedded Remastered UI. Native IDs, inventory
models, chat history/input and server form answers are retained.

K and the Skills menu open the Remastered skill browser. Build skill help opens
the corresponding card. Rename forms, Journal entry pages, standalone Character,
Equipment and the native Menu bar use the shared presentation. Mod-owned text
supports English, Brazilian Portuguese, German and Russian. Original server
content, player/item names and external Wiki text retain their original wording.

</details>

<details>
<summary><strong>Release history</strong></summary>

## Changes in 0.14.3

- Moving large item selections takes less work while the client waits
  for the server. Crafting panels reuse unchanged material and tool lists.
- Waypointer looks up moving objects by ID and groups automatic marker
  saves. Keybinder can find action targets without scanning every bag.
- Opening the Skills list skips the full inventory scan. Skill cards
  still use current equipment and item details.
- Automatic camera and alarm saves and combat statistics updates use a
  background writer. Each completed fight still gets its own archive.
- Item icons, character equipment, chat, portraits and wagon drawbars
  now create fewer temporary objects.

## Changes in 0.14.2

- High-res Icons adds artwork for 147 more icon slots, including 102
  status effect icons.
- Skill cards now show the same interactive action tables in Overview
  and Actions. Recipe choices and material names have been corrected.

## Changes in 0.14.1

- Skill cards now show elapsed action time for mining, digging, crafting
  and other timed tasks. Next hour uses that time for continuous work.
  Queuing delays and breaks between actions still count in Skill Tracker.
- Better Farming keeps its per-tile timing. Foraging and milking apply
  the initial timer adjustment once per action.
- Item icons now use the embedded catalogue without the old replacement
  pack. Waypointer and Keybinder work without the original reference mods.

## Changes in 0.14.0

- Skill cards now show action comparisons, recipe choices and training
  estimates in Overview. Status shows the effects of active bonuses, the
  equipment you carry and the current target. Select an item to compare
  enchantments and runes. The comparison leaves your equipment unchanged.
- Compatibility checks cover SkloGraphics 1.1.3 in both load orders,
  including the Interface menu and ground items in the crafting window.

## Changes in 0.13.1

- SkloGraphics 1.1.2 can install its external window hooks before the HUD
  controllers link native window classes. Use windowed mode and enable modern
  styling and external windows in SkloGraphics for supported windows.
- The loading screen aligns the image credits below the progress bar and
  removes the two SkloGraphics gradients on Remastered artwork.
- Select Northern Lights by Heather or Santa clause style wagon by Axeblade
  individually or as part of the random rotation.
- The SkloGraphics emoji picker works in chat. Shift+Up and Shift+Down select
  to the beginning and end of the field. Right-click a tab to unlock Events.
- Native windows with delayed content receive their styling on first display.
  The Timers menu and command toggle the same manager.
- Loot Map hunting is a live setting beside the two independent map selectors.

## Changes in 0.13.0

- Choose Remastered, SkloGraphics or Vanilla separately for third-person view,
  the map, the minimap and inventory windows. Open **Main menu → Wurm HUD
  Remastered → SkloGraphics compatibility** and restart the client after
  changing your choices. Inventory windows include chests and bags.
- The Build Menu now treats the Christmas tree recipe as requiring a whole
  tree and selects the required wood automatically.

## Changes in 0.12.1

- The queue monitor counts the current action toward your character's limit.
  If all eight slots are occupied, six more clicks leave the count at eight.
  The extra clicks never appear as slots open up. The monitor clears as soon
  as the last action finishes.
- When you select several targets, the monitor records only as many actions
  as there are free slots. A command that handles all targets together still
  uses one slot.

## Changes in 0.12.0

- In Waypointer, open Teleport on Sklotopolis to see travel options, known
  costs and repeat limits. Unavailable routes are grey. Click a named Home
  destination to travel. The mod checks the fresh server list before
  submitting your choice. Unexpected dialogs remain under your control.
- The event list checks the Sklotopolis calendar every minute and listens for
  in-game opening notices. Times are local. An estimated opening is marked
  with ≈. The event end and teleport closing time are separate. The server
  selects the active destination when you use /eventteleport.
- Waypointer checks nearby portals, inventory items and available actions
  without changing your active tool. Review charges and one-time transfers
  in the confirmation window.
- Item pins, character preferences and Keybinder activation follow your
  character between Liberty, Novus, Caza and Infinity. Waypoints remain
  specific to each map. A character on Mythmoor keeps separate settings.
- Back up mods/wurm-hud-remastered/ before updating. Remastered copies
  existing settings and default module data there on first use. Check your
  bindings and waypoints before archiving old folders. Custom paths remain
  in effect.
- The voting window includes the Sklotopolis emblem. The startup screen
  collection now includes "Horses looking so..." by Heather, Sklotopolis.

## Changes in 0.11.3

- Added model-based artwork and bindings for upper and lower cabinets, unfinished
  cabinets, plaques, black bear trophies, adamantine and glimmersteel boulders,
  trash heap states, the Freedom wagon and the loaded Wagoner wagon.
- All 110 catalogued painting models now share a single framed landscape icon,
  including the Requiem picture recipes and their unfinished variants.
- Cargo icons use matching model information during loading. When the client
  first sees a cargo item without its model, its standard icon is available.
- The catalog includes 3,502 unique artwork families at 64, 32 and 16 px.

## Changes in 0.11.2

- The icon catalog includes 3,552 unique artwork families in three sizes.
  Additional confirmed corpse, unfinished furniture, still, wagon and food
  variants use new or shared reviewed artwork.
- Food preparation names, fillets, named piles, egg variants, lamps, trellises,
  fishing rods and other server-generated names now resolve to their icons.
  Recipe and Novus crafting-name bindings have also been expanded.
- Guard corpses use the known kingdom artwork when their exact model is
  unavailable. Hot stills and damaged food storage bins use available native
  inventory metadata to select the corresponding state.

## Changes in 0.11.1

- The icon catalog includes 3,542 families in three sizes, with expanded
  inventory and crafting bindings for furniture, storage, vehicles and tools.
- Reviewed butchered corpses use the same artwork as their intact counterparts.
  Other model-specific variants use matching live item model data when available.

## Changes in 0.11.0

- Right-click Body and choose Manage → Friends. Pin or sort friends, check
  their server and last known status, write a 40-character note and manage
  friend requests. Select PM and press Enter to send the first line and
  continue in the private chat tab.
- Use Permissions to review one object or add selected rights across the
  current list. Check the preview and confirm before applying. Each object
  is checked separately. Previously completed changes stay in effect if you
  stop the operation. Explicit denials are skipped in bulk.
- The server lists manageable vehicles, houses, animals and gates. For a
  locked container, first open Manage Item on it in the same session.
  Search shows the server's personal entries and may omit group access.
- The icon catalog now includes 3,181 ready families in three sizes.

## Changes in 0.10.15

- The updater waits for Wurm to release its files. If installation or
  rollback fails, it stops without relaunching the client. A failed
  rollback no longer blocks the next check for updates.
- Leaving the launcher before HUD initialization, including a Steam login
  error after the mods have loaded, no longer counts as a failed HUD start.
- Both version numbers share one line. A rollback shows the actual backup
  version.

If an older updater keeps restarting, click **Skip update**, then close
Wurm and its launcher. Extract `wurm-hud-remastered.zip` into `WurmLauncher`
and replace the descriptor and JAR. Keep your settings and saved data.
Start Wurm from Steam and enter the game once.

## Changes in 0.10.14

- High-res Icons adds 278 item icon families. The catalogue now has 1,160 item
  and 1,877 world-object families, each with 16, 32 and 64 px artwork.
- All five shield designs now face forward. The gold inlay on the medium
  shield keeps its colour when the wood or metal is tinted.
- The cookbook now selects the new icons for 122 recipe rows whose labels
  differ from the item names.

## Changes in 0.10.13

- Right-click a pinned item to choose **Small**, **Medium** or, when the
  item has a matching high-resolution icon, **Large**. Medium keeps the
  former Standard size. Each pin remembers its own size after a restart.
- The updater reserves a separate row for both versions so the progress
  bar can repaint without clipping the text. The installed version draws
  the download window. Clients on 0.10.10 or earlier can still show the
  old text size buttons while downloading this update.

## Changes in 0.10.12

- With Waypointer enabled, right-click **Body** and choose **Manage → Carts and Wagons**
  to open **Vehicles**. Click **Manage** beside **Track** to open the game's
  permissions for that vehicle or ship. Tracking is optional.
- **Body → Manage → Animals** opens **My Animals**. Check **Hitched**,
  **Branded** and **Cared** there. Click the cross beside a brand or care
  status and confirm to remove it when the server allows the action.
  **Manage** opens permissions for animals you can manage.
- Waypointer now loads tabs when you first open them. Turning a vehicle
  you are driving no longer makes its position jump to the map origin.
- The Build menu uses the selected bridge part's ID to distinguish
  construction targets with identical names.

## Changes in 0.10.11

- Published versions from 0.6.0 through 0.10.4 can update directly to
  0.10.11 using the compatibility download. Enter the game once after the
  update. The next startup with updates enabled adopts the fixed JAR name.
- Version 0.10.10 selects `wurm-hud-remastered.zip` automatically. This
  is also the manual download for everyone, including players on 0.3.29,
  0.4.3 and 0.4.10, which predate automatic updates.
- The new startup window shows both versions on one line and removes the
  text size buttons. You will see it on launches after installation.

## Changes in 0.10.10

- Automatic updates from 0.10.4 use a one-time compatibility download.
  Let the game reach the HUD. At the next startup with updates enabled,
  the updater switches to the fixed JAR name and keeps your settings.
  Future checks compare the numeric version in the release tag.
- For manual installation, download only `wurm-hud-remastered.zip`.
  The versioned ZIP is for older automatic updaters. The unpublished 0.10.8
  build requires a manual update because it used a different internal layout.
- Inventory and Character now keep newly prepared icons while the renderer
  uploads them. This restores the reviewed artwork for items such as huge
  shod clubs, backpacks and dragon armour. Piles of garlic use the basket
  artwork. Items without a material colour use their base artwork.

## Changes in 0.10.9

- Remastered brings its own controls, fonts and textures. They update with
  the mod and use a private namespace, independent of other mods' UI libraries.
- The icon catalogue adds 289 world-object families and removes 550 after
  review. It now contains 882 item and 1,877 world-object families.
- This release introduced the fixed archive name `wurm-hud-remastered.zip`.

## Changes in 0.10.8

- Waypointer releases objects that leave view while keeping saved marks.
- Containers rebuild affected groups once per batch of item changes.
- Inventory search reuses results until the query or inventory view changes.

## Changes in 0.10.7

- **Cooking** in Build Menu shows the native result for the selected tool and
  ingredient. Adding an unfinished bridge section selects its exact recipe.
- Left-click the loading background to advance. The Cathedral at Draynor
  Village by Spyrian shows the exterior and interior consecutively for 2.5
  seconds each.

## Changes in 0.10.6

- **Vanilla Build**, next to **Wiki**, opens Wurm's original crafting window.
  The Remastered Build Menu retains the selected recipe and material stores.
- Gemcutter requires 0.20 kg of Rift crystal. The displayed requirement and
  auto-pickup use the same weight.
- Quick Turn keeps the drawbar on the wagon's centerline through turns and
  after leaving a cave. The drawbar still follows terrain and bridge slopes.

## Changes in 0.10.5

- Quick Turn uses the native wagon and camera positions in caves, including
  the eye position used for third-person orbit.
- The articulated drawbar follows terrain or bridge support and stays stable
  when the hitched animals change pose on level ground.

## Changes in 0.10.4

- High-res Icons adds 1,000 reviewed world-object families. The installed
  catalogue now contains 882 item and 2,138 world-object families, each at
  64/32/16 pixels with the applicable material masks.
- Fighting HUD uses new pictograms for offered and active special moves,
  with a separate automatic-readiness icon and sickle-specific artwork.
- Fighting HUD clears stale stance chances after a rejected move or a change
  in mount. Its combat tooltips explain the current estimates and show the
  primary and off-hand weapons when both are equipped.
- Quick Turn follows the fitted chassis with a raised, forward driver's eye
  on supported wagons and transporters. Third-person orbit shares that origin.
- Waypointer reuses unchanged marker lists and refreshes affected terrain
  chunks. Once a second it also checks a 7 × 7 area around each loaded player
  and the tile beneath each loaded creature, including neighboring tiles that
  affect rendering.
- Performance recorder adds per-frame timings and garbage-collection records
  in `frame-timings.csv` and `gc-pauses.csv`.

## Changes in 0.10.3

- Fighting HUD marks locked stances and excludes them from recommendations.
- Combat Focus shows the current melee or bow bonuses on the HUD, with
  per-level gains and totals in the tooltips.
- Special-move tooltips show the move's effects, wind-up, estimated success
  chance for weapon moves, and stamina costs as units and percentages.
  Ready manual moves can be activated from the HUD.

## Changes in 0.10.2

- Manual combat is selected on each character's first login with the update.
  Use Autofight on the Quick Bar to change the mode. Wurm remembers the choice.
- Fighting HUD colours stance arrows and shows estimated chances in automatic
  combat when the target and weapon are known. The automatic special-move
  slot shows readiness and the move in progress.
- Expected Damage shows damage after armour as a share of target health.
  Focus level 4 adds 10% outgoing melee damage and 8 combat rating.
- Distance and footing update combat rating and chance to hit as you move.
  The distance tooltip shows the combat rating penalty.

## Changes in 0.10.1

- Fighting HUD shows stance-change chances in manual combat, marks
  unavailable stances in grey, and highlights an active automatic special
  move. Tooltips show combat-style effects, weapon range, footing, and
  special-move timings.
- Combat Focus becomes available during automatic combat. Its button
  explains all five levels, and the indicator shows the current bonuses.
- Target health shows the current and maximum values. Expected Damage
  works with the huge shod club and shows damage as a share of maximum
  target health.

## Changes in 0.10.0

- Fighting HUD records stance-arrow packets, combat context, and raw target
  health during creature fights. After each fight it saves compact local
  snapshots and updates Knowledge by world, type, age, and condition.
- Fighting HUD estimates damage after armour from comparable combat
  observations. The analysis tooltip shows the estimate before armour.
- Chat remembers closed channel tabs. Restore them under Chat channels in
  Remastered settings.
- The Performance recorder window on Windows saves process CPU and memory
  samples to the local Remastered diagnostics folder.
- Quick Turn aligns wagons, large carts, and creature and ship transporters
  with surface slopes and adjusts supported drawbars to the hitched team.

## Changes in 0.9.5

- Fighting HUD colours the stance arrows by the server-reported chance of changing stance and shows the exact percentage on hover. Distance shows weapon range in words, and Footing shows a diagonal arrow with the height advantage in its tooltip.
- Waypointer widens the Mobs name column by 20%. The waypoint editor fits its full action row and can delete the saved waypoint, stop its navigation and close the window in one click.

## Changes in 0.9.4

- Inventory and container windows quietly check visible gems and eligible
  items, including tools, for magic. Confirmed rows keep their rarity-colour
  glow and localized hint during the session. Casts, dispels and item updates
  trigger a recheck, and manual Examine still appears in Events.
- Waypointer's surface navigation line stays visible through trees and shrubs
  while terrain and structures still occlude it.
- Hovering Waypointer dropdowns shows the full current choice without a stack overflow.
- Narrow saved chat windows reopen with room for both channel tabs and controls.

## Changes in 0.9.3

- **As much as I can carry, any QL** in Bulk Transfer takes matching items
  from the same storage in descending quality order until the destination
  reaches its limit. The original single-row maximum remains the default.
- The chat rename and private-chat prompts visibly focus the text field as
  soon as they open.
- Inventory names glow in their rarity colour when an enchantment is
  confirmed. Visible gems are checked automatically, and Examine can reveal
  the glow on tools and other items.
- Fighting HUD shows the confirmed stance in auto combat and updates hit
  chances after stance changes. It also shows expected weapon damage before
  armour and compares estimated combat ratings.
- Waypointer removes the automatic meteorite waypoint when the server
  removes the fully mined meteorite.

## Changes in 0.9.2

- Fighting HUD shows the attack figure and a preliminary BEST zone when a
  target is selected. During manual combat BEST ranks server-available zones.
- The damage index uses observations for the equipped loadout, including the
  sickle, and shows a dash until there are hit samples for that loadout.
- Fighting HUD reads the shield from its equipment slot, including renamed
  shields, and shows its equipped status before it has block observations.

## Changes in 0.9.1

- In Waypointer's Creatures Highlight tab, **&** links the exact animal and age
  filters. The switches move together, each list counts matches within the
  other selection, and creatures matching both use the animal outline color.
- Chat channels publish to the HUD by default. Their HUD switches and colors are
  saved locally. The chat window folds on window activation or movement, and the
  pin beside **Clear messages** keeps it open.
- **Rename** and **Default name** in the channel menu manage local display names.
  The private-chat and rename prompts use high-res UI frames and focused text
  fields directly below their labels.

## Changes in 0.9.0

- Chat channels can copy new messages into a transparent HUD area. Right-click
  a channel to enable **Show on HUD** or choose a color. Messages start with the
  channel in brackets, followed by the chat time, sender and message. Personal
  conversations use `[private]`. The chat window's text size also applies to
  the feed. Scroll with the mouse wheel and use **Clear messages** in the chat
  window to clear the HUD history.
- Select **+** after the last chat tab, enter a character's name and press Enter
  to open their private conversation.
- Waypointer's Tiles Highlight tab places Tree Hunter in the right column and
  Meteors immediately below Harvestable areas on the left.

## Changes in 0.8.2

- Keybinder's Plant, Plant in center and Sow select planting material inside the
  configured container using the server's actual available actions. Seeds,
  flowers, sprouts, seedlings and server-specific materials need no name/icon
  whitelist. Private asynchronous queries preserve native/SkloGraphics popup
  requests. The container stays active and other containers are not searched.

## Changes in 0.8.1

- Go to sleep uses direct YES/NO actions with the original native answer.
- Keybinder's initial container fix supports native sprouts for Plant and
  Plant in center. Version 0.8.2 extends this to server-approved planting
  materials and Sow.

## Changes in 0.8.0

- The full map's title and status text now sit directly on the wooden top/bottom
  frame in the shared ivory text colour, without separate black plates. The
  toolbar also overlays the map without a black strip. Terrain gains 86 pixels
  of height at the same window size.
- Overflowing map controls have fixed left/right arrow buttons. Wheel/drag
  scrolling remains available; increasing the window width returns the strip
  to its first button. Close is fixed to the upper-right frame corner and stays
  reachable independently of toolbar scrolling.
- Title/status full hints and new scroll-arrow hints cover all four languages.
- Tree Hunter's Species list now includes all 10 native bush species alongside
  the existing 15 trees. Bushes use the same age/pruning/harvest/sprout filters;
  saved tree selections retain their IDs and bushes have separate stable IDs.

- Drag the full map by its wooden frame; map-body gestures continue to pan.
- Show on map includes its marker legend: red/green circles for Mobs and a blue
  star for Containers, with measured room for all four localized captions.
- Creature species and age selectors refresh loaded counts on opening. Only
  nonzero counts have a suffix; zero-count options remain selectable. Rule
  captions also omit zero suffixes. Counts ignore outline enable/disable state.
  Exact animal/age each use one ordinary row: switch, narrow dropdown, swatch,
  Color. Their localized names are the empty/default choices, without headings.
- Startup rotation uses persistent presentation history and session/date filters;
  all settings and feature state now share one config with legacy migration.
- Stone-wall continuation retains the trowel as a reusable tool and can fill the
  native action queue without treating the trowel as one consumable component.
- Inventory items can be dropped onto Pin to HUD container shortcuts through
  the original client transfer handler, preserving multiple selection and Shift
  quantity prompts, including nested/equipped containers and compact shortcuts.
- Name sorting in inventory/equipment and container windows ignores the native
  rarity prefix. Full names, rarity colours, grouping and numeric sorts remain
  intact; an ordinary custom name containing the word rare keeps that word.
- The combined release also includes the expanded skill research cards, formulas, conditions and localized Overviews.
- Go to sleep uses two direct YES/NO actions instead of radio choices and Send;
  each retains the original native question and answer handling.

## Changes in 0.7.4

- Added Show on map before Add to monitor on Containers. Matching loaded
  containers appear as blue stars on the full map and mini-map. This layer
  uses the same received catalogue and update interval as Mobs, with independent
  toggles and filters, live positions and no tracking requests or saved marks.
- Route Statistics adds three NAV LINE style buttons and a green NAV toggle.
  Separate off-road, road and highway rows start at 8/16/24 km/h and learn actual
  movement speeds for the current vehicle or walking. Measured speeds drive ETA;
  stops, teleports and terrain/transport transitions do not contaminate samples.
- Added Silverlake sermons at Revival event, credited to Opene/Sklotopolis,
  after removing the source screenshot's interface. The startup library now has
  17 screens. Death keeps its existing ID and Red Leaf/Sklotopolis credit, with
  new layered artwork showing a deep abyss and the feeling of falling.

## Changes in 0.7.3

- Fixed full-map resizing being undone by the native fixed-size reset on every
  rendered frame. The lower-left grip keeps independent width/height changes
  and stable top/right anchors; other servers retain their native map behavior.

## Changes in 0.7.2

- Integrated 579 newly completed world-object icon families from the development
  library: 2,020 ready families total, at 64/32/16 pixels with reviewed masks.
- Fixed the crash when dragging items into Postbox. Single items, multiple
  selections and filled containers use the physical mailbox inventory.
- Restored world hover text, including food storage bin names and creature
  descriptions, by fixing an access error in the container-weight hook.
- Fixed shared-loader access to terrain artwork that stopped the cave map and
  repeatedly interrupted the HUD. Dropdown hovers no longer recurse, and
  Keybinder waits for a connection before requesting the creation catalog.
- Manual Examine replies reach Events, including drink quality supplied by the
  server, even when several items are selected or a background probe was pending.
- Once a second, both maps receive the entire surface tile buffer already sent
  by the server. Other players' terrain edits and tile-state changes update too;
  exact receipt coordinates prevent wrapped buffer slots appearing elsewhere.
- Surface mini-map zoom-out now covers up to 480 tiles per side, three times
  the previous limit, for enlarged windows.
- Mini-map contour interval, north/heading orientation, size and zoom persist
  in local settings across window recreation, reconnects and client restarts.
- The full map uses one lower-left resize button with independent width/height
  and a 480x360 minimum. The former four-corner resize mechanism is removed.
- Skill tracker gain headings follow Recent/Session mode immediately, with
  localized full-caption hints in narrow columns.
- Native model-name decoding uses a private copy, preventing concurrent readers
  from corrupting resource paths.
- Map texture updates preserve the renderer's texture bindings. This fixes a
  state leak that could interfere with the HUD; cave-map output and underground
  stability still need verification in the game.
- Includes the previously integrated crafting, Skills, maps, Quick Turn,
  loading-screen and reviewed icon updates described below.

## Changes in 0.7.1

- Integrated all 1,441 ready icon families, including young lemon, orange, willow
  and the repaired walnut wood mask. All three raster sizes and approved material
  masks are embedded in the single JAR. Unfinished masks remain excluded, and
  ambiguous native metadata retains the existing icon.

## Changes in 0.7.0

- Integrated Quick Turn 1.0.1, with its own restart-only On/Off block. It keeps
  cart/wagon, hitch, rider and particle steering behavior and session vqt commands.
  Disable the standalone wurm-vehicles-quick-turn descriptor before installation.
- Both maps use compact terrain artwork. The main map has an outside frame,
  one lower-left resize button, default size on reopening, and a single toolbar row with
  horizontal mouse scrolling. The mini-map adds a resize grip and north/heading
  compass switch; terrain, marks, routes and deed borders rotate while text stays
  horizontal. Center, player arrow and navigation origin use continuous positions.
- Mobs can show their filtered loaded list on both maps: peaceful types are green,
  aggressive types red, independently of attitude/Fo. Exact names appear on hover.
  Updates are bounded and do not request server tracking. Exact animal and Exact
  age each have their own selector, On/Off and color. Waypoints moves Delete to a
  left cross, removes Copy, and fits non-Name columns before allocating Name.
- Added Faith, Favor and Alignment cards with Ivan guidance. Religion uses
  confirmed own-player messages instead of the unused Atheist default. Pray once
  if your deity is initially unknown. Every card opens on Overview. Small maul
  Parry includes a Venerable troll / iron QL90 reference with assumptions on hover.
  Mining's diagonal image corruption is repaired losslessly; all 138 skill images
  have been audited for native upload row alignment.
- Build auto-picks backpack tools before/after metal selection. Damaged store rows
  have a visible animated hammer Repair button, including a missing-texture glyph.
  Next QL estimates expected successful-action base quality. Single-stage recipes
  hide Continue. Required metal is red and requirements wait for its selection.
  Container hovers show available weights in inventory and world/Select.
- Precious-metal requirements were audited per recipe: gold, silver and electrum
  are the WU group. Small anvils correctly require 2 kg; recipes specifying 100 g
  precious components retain those quantities. There is no universal 1/10 rule.
- Added Death to the 16-screen startup collection, based on Red Leaf's Sklotopolis
  screenshot, with the interface removed and new horror artwork. Credits remain.
- New captions and generated hints cover all four languages. Full regression,
  native layout/input, older-SDK, both SkloGraphics hook orders, packaged module
  gates and actual ModLoader lifecycle checks passed. Live GPU/server checks
  remain manual; see the installable README.txt checklist.

## Changes in 0.6.1

- Fixed toolbelt icon recursion that could abort HUD rendering after login.
- Missing, unreadable or invalid new catalog icons retain the existing item icon.
- Added execution checks for native toolbelt icon/size calls, both belt sizes,
  dragging, disabled replacement and incomplete-catalog fallback.

## Changes in 0.6.0

- Postbox adds a client-only mail workspace to native mailbox context menus.
  Incoming, Send and physical-mailbox views use high-res UI and native inventory
  behavior. Expand pending containers and inspect their supplied enchantments
  before accepting anything. Accept/pay or return individual packages, or accept
  and pay for the current list together when its complete cost is known.
- Prepare one item, several items or filled/nested containers for one recipient.
  Set COD and G/S/C/I prices directly in each item row; the name column is one
  third of its former width. Request the authoritative server postage quote
  with those prices retained, then use the separate final Send button. Editing or
  cancelling a quote never sends items. Changing contents invalidates the quote.
- Mail arrives in the physical mailbox. Take it into inventory before receiving
  another batch. Pending manifests have local Inspect; received/outgoing real
  inventory items retain native right-click actions and Examine.
- Postbox captions, hints and status templates support English, Brazilian
  Portuguese, German and Russian. Server messages and item/enchantment names
  retain their original text. See README.txt for the complete mail workflow.
- Includes the recent Timers -> Alarm Clock menu correction, startup update
  progress window, recipe history/Craft action and world-tool crafting fixes.

## Changes retained from 0.5.4

- Troll King Slayer now includes its bottom title and the source credit
  Cudlekinz | Sklotopolis in the collection's gold serif style.

## Changes retained from 0.5.2

- The recipe browser keeps per-session Back/Ahead history, including expanded
  recipes, selection and scroll position; closing clears it.
- Selected craftable recipe rows have a Craft action beside the magnifier.
  New controls and hints are localized in all four interface languages.

## Changes retained from 0.5.1

- Ground crafting updates preserve weight and damage separately. Floor looms and
  other heavy world tools remain usable after crafting batches.

## Changes retained from 0.4.10

- A single completed click in the skill browser opens the selected skill card.
- Child-skill headers show an explicit hierarchy, for example Mauls -> Small maul.
  Item names keep their original wording without a parent-skill prefix.
- Weapon overviews explain the effects on attack speed, damage and parrying.
- The attack summary uses the shorter Damage factor label. Table cells wrap
  without hiding values; text aligns left, numbers right, and cells align at top.
- Parry shows a calculated chance against a Venerable troll for the current
  fighting style. Its hover explains the reference opponent and assumptions:
  a ready weapon, neutral stance, current matching weapon QL or QL 50 if absent.
  The weapon's attempt gate is no longer presented as the final parry chance.
- Small Maul includes all six crushing/universal combat moves for the current
  server-assigned kingdom in Actions and Overview. Other kingdoms are hidden.
  The list shows skill requirements, duration and stamina cost; stance
  requirements are available on hover. A skill above 19 is required to begin.
- Updated text and layouts cover English, Brazilian Portuguese, German and
  Russian, including narrow windows and all five reading-size settings.

## Earlier corrections included in this update

This release also includes compact server forms and automatic scrollbar hiding,
blank skill-card fixes, the Metal altar caption, the compact bulk transfer form,
SkloGraphics expanded cave-buffer support, and the Timers menu mapping to Alarm
Clock. Keybinder, crafting, Waypointer, native camera behavior and the
startup screens retain the integrated updates described in the sections below.

[Download the latest ZIP](https://github.com/chamomilo/wurm-hud-remastered/releases/latest)

</details>
