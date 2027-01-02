Wurm HUD Remastered 0.14.3

Ten selectable Wurm Unlimited client components in one installation.
No server mod is required. The interface supports English, Brazilian
Portuguese, German and Russian. Player names, item names, enchantments and
verbatim server messages retain the wording supplied by the game/server.

When at least one component is enabled, Remastered skips the client's
periodic System.gc() request in World.tick when it recognizes the original
14,400-tick condition. Automatic memory collection and other explicit requests
remain available. To restore the original timer for comparison, start the
client with -Dremastered.keepPeriodicGc=true and restart after changing it.
Waypointer reuses its road index when the downloaded file matches the
currently loaded data for that world.

CHANGED IN 0.14.3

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

CHANGED IN 0.14.2

- High-res Icons adds artwork for 147 more icon slots, including 102
  status effect icons.
- Skill cards now show the same interactive action tables in Overview
  and Actions. Recipe choices and material names have been corrected.

CHANGED IN 0.14.1

- Skill cards now show elapsed action time for mining, digging, crafting
  and other timed tasks. Next hour uses that time for continuous work.
  Queuing delays and breaks between actions still count in Skill Tracker.
- Better Farming keeps its per-tile timing. Foraging and milking apply
  the initial timer adjustment once per action.
- Item icons now use the embedded catalogue without the old replacement
  pack. Waypointer and Keybinder work without the original reference mods.

CHANGED IN 0.14.0

- Skill cards now show action comparisons, recipe choices and training
  estimates in Overview. Status shows the effects of active bonuses, the
  equipment you carry and the current target. Select an item to compare
  enchantments and runes. The comparison leaves your equipment unchanged.
- Compatibility checks cover SkloGraphics 1.1.3 in both load orders,
  including the Interface menu and ground items in the crafting window.

CHANGED IN 0.13.1

- SkloGraphics 1.1.2 external window hooks can now install in either load order.
  Use windowed mode with modern styling and external windows enabled in
  SkloGraphics. Window eligibility still follows the selected interface.
- Two new Sklotopolis loading screens are available in settings and rotation.
  Northern Lights is by Heather and Santa clause style wagon is by Axeblade.
  Credits stay below the SkloGraphics progress bar without its dark overlay.
- Use the SkloGraphics emoji button in chat. Shift+Up and Shift+Down select
  from the caret to the beginning or end of the field.
- Right-click the Events tab to unlock the window. Delayed window contents
  receive their styling on first display. Timers toggles the same manager
  from the menu and the keyboard.
- Turn off Loot Map hunting beside the map and minimap selectors in
  SkloGraphics compatibility. Tracking changes immediately and keeps its data.

CHANGED IN 0.13.0

- Open Main menu > Wurm HUD Remastered > SkloGraphics compatibility.
  Choose Remastered, SkloGraphics or Vanilla separately for third-person view,
  the map, the minimap and inventory windows. Inventory windows include
  chests and bags. Restart the client completely after changing these choices.
- The Build Menu now treats the Christmas tree recipe as requiring a whole
  tree and selects the required wood automatically.

CHANGED IN 0.12.1

- The queue monitor counts the current action toward your character's limit.
  If all eight slots are occupied, six more clicks leave the count at eight.
  The extra clicks never appear as slots open up. The monitor clears as soon
  as the last action finishes.
- When you select several targets, the monitor records only as many actions
  as there are free slots. A command that handles all targets together still
  uses one slot.

CHANGED IN 0.12.0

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

CHANGED IN 0.11.3

New model-based artwork and bindings cover cabinets and their unfinished
forms, plaques, black bear trophies, adamantine and glimmersteel boulders,
trash heap states, the Freedom wagon and the loaded Wagoner wagon.

All 110 catalogued painting models share one framed landscape icon, including
the Requiem picture recipes and their unfinished variants. Cargo icons use
matching model information during loading. If the client first sees a cargo
item without its model, its standard icon is available.

The icon catalog includes 3,502 unique artwork families at 64, 32 and 16 px.

CHANGED IN 0.11.2

The icon catalog includes 3,552 unique artwork families in three sizes.
Additional confirmed corpse, unfinished furniture, still, wagon and food
variants use new or shared reviewed artwork.

Food preparation names, fillets, named piles, egg variants, lamps, trellises,
fishing rods and other server-generated names now resolve to their icons.
Recipe and Novus crafting-name bindings have also been expanded.

Guard corpses use the known kingdom artwork when their exact model is
unavailable. Hot stills and damaged food storage bins use the available
native inventory metadata to select the corresponding state.

CHANGED IN 0.11.1

The icon catalog now includes 3,542 families in three sizes. New bindings
cover inventory and crafting items, including server-mod furniture, storage,
vehicles and tools. Butchered corpses use the same icon as intact corpses
for the reviewed species. Model-specific variants use matching live client
model data when it is available.

CHANGED IN 0.11.0

Right-click Body and choose Manage > Friends. Pin or sort friends, check
their server and last known status, save notes of up to 40 characters and
manage requests. Choose PM, type a message and press Enter to send it and
continue in the private tab. Unknown activity stays unknown.

Use Permissions to review individual access to vehicles, houses, animals,
containers and gates. For a locked container, first open Manage Item on it
in the same session. Search shows personal entries returned by the server.
Group access may be missing. Removing a friend leaves object rights intact.

Apply to all adds selected rights to compatible objects in the current
list. Check the preview before confirming. Bulk changes skip explicit
denials. Each object is saved separately. Stopping leaves completed changes
in effect. Check unconfirmed changes in the original object editor.

The icon catalog now includes 3,181 ready families in three sizes.

CHANGED IN 0.10.15

The updater waits for Wurm to release its files. If installation or
rollback fails, it stops without relaunching the client. A failed
rollback no longer blocks the next check for updates.

Leaving the launcher before HUD initialization, including a Steam login
error after the mods have loaded, no longer counts as a failed HUD start.
Both version numbers share one line. A rollback shows the backup version.

If an older updater keeps restarting, click Skip update, then close Wurm
and its launcher. Extract wurm-hud-remastered.zip into WurmLauncher and
replace the descriptor and JAR. Keep your settings and saved data.
Start Wurm from Steam and enter the game once.

CHANGED IN 0.10.14

High-res Icons adds 278 item icon families. The catalogue contains 1,160
item and 1,877 world-object families with 16, 32 and 64 px artwork.

All five shield designs now face forward. The medium shield's gold inlay
keeps its colour when the wood or metal is tinted.

The cookbook uses the new artwork in 122 recipe rows whose labels differ
from the item names.

CHANGED IN 0.10.13

Right-click a pinned item to choose Small (44 px) or Medium (70 px).
Large (102 px) is available for items with a matching high-resolution
catalogue icon. Existing Standard pins keep their size as Medium.
Each pin remembers its own size after a restart.

The updater reserves a separate row for the installed and new versions.
An older installed updater draws its own window during the download.
On 0.10.10 or earlier, the old text size buttons can still appear once.

CHANGED IN 0.10.12

With Waypointer enabled, right-click Body and choose Manage. Carts and
Wagons opens Vehicles. Animals opens My Animals. Use Manage beside Track
to open the selected vehicle's or animal's permissions when available.

My Animals shows Hitched, Branded and Cared. Click the cross next to
Branded or Cared and confirm to remove the brand or stop caring for that
animal. Only actions available on the server are enabled.

Waypointer loads each tab on first use. A vehicle you are driving keeps
its position when turning. The Build menu uses the selected bridge part's
ID to distinguish construction targets with identical names.

CHANGED IN 0.10.11

Published versions from 0.6.0 through 0.10.4 can update directly to
0.10.11 using the compatibility download. Enter the game once after the
update. The next startup with updates enabled adopts the fixed JAR name.

Version 0.10.10 selects wurm-hud-remastered.zip automatically. This is
also the manual download for everyone, including players on 0.3.29,
0.4.3 and 0.4.10, which predate automatic updates.

The new startup window shows both versions on one line and removes the
text size buttons. You will see it on launches after installation.

CHANGED IN 0.10.10

Older automatic updaters can download this transition release. Let the game
reach the HUD. On the next startup with automatic updates enabled, Remastered
switches to the fixed JAR name. It keeps existing settings and compares the
numeric parts of the GitHub release tag for future updates.

For manual installation use only wurm-hud-remastered.zip. The versioned ZIP
is for older automatic updaters. The unpublished 0.10.8 build requires a
manual update because it used a different internal layout.

Inventory and Character keep new icons while the renderer uploads them.
Huge shod clubs, backpacks and dragon armour use their reviewed artwork.
Piles of garlic use a basket. Missing material colours retain base artwork.

CHANGED IN 0.10.9

Remastered brings its own controls, fonts and textures. They update with
the mod and use a private namespace, independent of other mods' UI libraries.

The icon catalog adds 289 world-object families and removes 550 after
review. It now contains 882 item and 1,877 world-object families.

This release introduced the fixed archive name wurm-hud-remastered.zip.

CHANGED IN 0.10.8

Waypointer releases objects that leave view while keeping saved marks.
Containers rebuild affected groups once per batch of item changes.
Inventory search reuses results until the query or inventory view changes.

CHANGED IN 0.10.7

Build Menu Cooking requests the native result for the selected tool and
ingredient. Place a knife in Tool store and meat in Material store to see
the server's dicing action.

Adding an unfinished bridge section selects its exact recipe and uses the
remaining materials reported by the server.

Left-click the loading background to advance the slideshow. Cathedral at
Draynor Village by Spyrian on Infinity 6 (Sklotopolis) shows the exterior
and interior consecutively, for 2.5 seconds each.

CHANGED IN 0.10.6

Vanilla Build, next to Wiki, opens Wurm's original crafting window. The
Remastered Build Menu retains the selected recipe and material stores.

Gemcutter requires 0.20 kg of Rift crystal. The displayed requirement and
auto-pickup use the same weight.

Quick Turn keeps the drawbar on the wagon's centerline through turns and
after leaving a cave. The drawbar still follows terrain and bridge slopes.

CHANGED IN 0.10.5

Quick Turn uses the native wagon and camera positions in caves, including
the eye position used for third-person orbit. The articulated drawbar follows
terrain or bridge support and stays stable when the hitched animals change pose
on level ground.

CHANGED IN 0.10.4

High-res Icons adds 1,000 reviewed world-object families. The installed
catalog contains 882 item and 2,138 world-object families, each at 64/32/16
pixels with the applicable material masks.

Fighting HUD uses new pictograms for offered and active special moves, with
a separate automatic-readiness icon and sickle-specific artwork.
It clears stale stance chances after rejected moves or mount changes and
shows both equipped weapons in the combat tooltips.

On supported wagons and transporters, Quick Turn moves the driver's view
forward and above the drawbar attachment. The view follows the chassis over
slopes and uses the same origin in third-person orbit.

Waypointer reuses unchanged marker lists and updates affected terrain chunks.
Once a second it checks a 7 x 7 area around each loaded player and the tile
under each loaded creature, with neighboring tiles as needed for rendering.

Performance recorder adds frame-timings.csv for game tick, HUD, map, world
rendering and frame output timings. gc-pauses.csv logs garbage collection.

CHANGED IN 0.10.3

Fighting HUD marks locked stances and excludes them from recommendations.
Combat Focus shows current melee or bow bonuses, with per-level gains and
totals in the tooltips.

Special-move tooltips show effects, wind-up, estimated success chance for
weapon moves, and stamina costs as units and percentages. Ready manual
moves can be activated from the HUD.

CHANGED IN 0.10.2

Manual combat is selected on each character's first login with the update.
Use Autofight on the Quick Bar to change the mode. Wurm remembers the choice.

Fighting HUD colours stance arrows and shows estimated chances in automatic
combat when the target and weapon are known. The automatic special-move slot
shows readiness and the move in progress.

Expected Damage shows damage after armour as a share of target health.
Focus level 4 adds 10% outgoing melee damage and 8 combat rating.
Distance and footing update combat rating and chance to hit as you move.
The distance tooltip shows the combat rating penalty.

CHANGED IN 0.10.1

Fighting HUD shows stance-change chances in manual combat, marks unavailable
stances in grey, and highlights an active automatic special move. Tooltips
show combat-style effects, weapon range, footing, and special-move timings.

Combat Focus becomes available during automatic combat. Its button explains
all five levels, and the indicator shows the current level's bonuses.

Target health shows the current and maximum values. Expected Damage works
with the huge shod club and shows damage as a share of maximum target health.

CHANGED IN 0.10.0

Fighting HUD records stance-arrow packets, combat context, and raw target
health during encounters with creatures. Completed fights update Knowledge
by world, creature type, age, and condition. The HUD uses the existing model
until the fight ends. It shows a learned damage range after armour when
there is enough combat-log evidence.

Compact fight snapshots are saved in mods/wurm-hud-remastered/combat-knowledge.
Only attributable non-lethal hits with
usable health readings contribute to measured damage.

Chat remembers closed channel tabs. Open Chat channels in Remastered settings
to show them again.

The Performance recorder window on Windows captures process CPU and memory
usage and writes it to the local Remastered diagnostics folder.

Quick Turn aligns wagons, large carts, and creature and ship transporters
with surface slopes. Supported drawbars flex between the vehicle and the
hitched team.

CHANGED IN 0.9.5

Fighting HUD colours stance arrows by the chance reported by the server and
shows the exact percentage on hover. Distance shows the weapon range state,
and Footing uses a diagonal arrow with a height advantage tooltip.

Waypointer widens the Mobs name column by 20%. The taller waypoint editor
can delete the saved point, stop its navigation and close in one click.

CHANGED IN 0.9.4

Inventory and container windows quietly check visible gems and eligible items,
including tools, for magic. Confirmed rows keep their rarity-colour glow and
localized hint during the session. Casts, dispels and item updates trigger a
recheck, and manual Examine still appears in Events.

Waypointer's surface navigation line stays visible through trees and shrubs
while terrain and structures still occlude it.
Hovering Waypointer dropdowns shows the full current choice without a stack overflow.

Narrow saved chat windows reopen with room for both channel tabs and controls.

CHANGED IN 0.9.3

Bulk Transfer offers "As much as I can carry, any QL" for matching items in
the same storage. It takes the highest quality first and continues while the
destination has room. The original single-row maximum starts selected.

The chat rename and private-chat prompts focus the visible text field as
soon as they open. Inventory names glow in their rarity colour when an
enchantment is confirmed. Visible gems are checked automatically, and
Examine can reveal the glow on tools and other items.

Fighting HUD shows the confirmed stance in auto combat, updates hit chances
when it changes and shows expected weapon damage before armour and estimated
combat ratings. Waypointer removes the automatic meteorite waypoint when
the server removes the fully mined meteorite.

CHANGED IN 0.9.2

Fighting HUD shows the attack figure and a preliminary BEST zone when a
target is selected. During manual combat BEST uses the server's available
zones. The damage index uses observations for the equipped loadout, including
the sickle, and shows a dash until there are hit samples for that loadout.
The shield status follows the shield slot, including renamed shields. It
shows whether the shield is equipped before block samples are available.

CHANGED IN 0.9.1

In Waypointer's Creatures Highlight tab, use & to join the exact animal and
age filters. Either switch controls the pair. Each list shows how many loaded
creatures match its options and the selection in the other list. The joint
outline uses the animal color and requires both selections.

Chat channels publish to the HUD by default, including the first message in a
new channel. The HUD preference and color for each channel are saved locally.
The chat window starts collapsed. It folds when another window is activated or
when movement starts. Use the pin beside Clear messages to keep it open.
Rename and Default name in a channel's right-click menu set or clear its
local display name, which is saved alongside the channel's HUD preferences.
The private-chat and rename prompts use high-res UI frames and focused text
fields directly below their labels.

CHANGED IN 0.9.0

Right-click a chat channel and select Show on HUD to copy new messages into the
transparent area above the chat. Each line starts with its channel in brackets,
then shows the chat time, sender and message. All private conversations use
[private]. The chat window's text size controls apply to the HUD feed too.
Messages color offers ten presets. Use the mouse wheel over the messages to
review recent lines. The usual mouse clicks still reach the world or its windows.
Clear messages in the chat window clears the HUD feed only.
Select + at the end of the chat tabs, enter a character's name and press Enter
to open their private chat. The + tab always follows the last conversation.
In Waypointer's Tiles Highlight tab, Tree Hunter has its own right column and
Meteors is directly beneath Harvestable areas on the left.

CHANGED IN 0.8.2

Keybinder Plant, Plant in center and Sow select material inside the configured
container using the server's actual available actions. Seeds, flowers, sprouts,
seedlings and server-specific materials need no name/icon whitelist. Read-only
asynchronous queries preserve native and SkloGraphics popup requests. The selected
container stays active, and other containers are not searched.

CHANGED IN 0.8.1

Go to sleep uses direct YES/NO actions and the original native answer. The
initial container planting fix covers native sprouts; 0.8.2 extends it to
server-approved planting materials and Sow.

MAP, STARTUP AND COMMON SETTINGS IN 0.8.0

The full map title and status now sit on the existing wooden frame in the shared
ivory UI text colour. Both black caption plates are removed. The terrain gains
86 pixels of height without increasing the window size. Long captions use an
ellipsis with full localized hints; the lower-left resize grip remains clear.
There is no black backing under the upper controls: the map extends behind them.

When the toolbar overflows, fixed left/right arrow buttons scroll its contents.
Wheel/drag scrolling is retained. Increasing the window width returns the strip
to the first button. The Close button is fixed to the upper-right frame corner,
independent of the toolbar and always reachable. All new hints are localized.

Tree Hunter's Species list now includes all ten bush species supported by the
pinned client, alongside all fifteen trees. Normal, mycelium and enchanted bush
tiles use the existing age/pruning/harvest/sprout filters. Existing saved tree
IDs are retained; bushes have separate IDs. Legacy received data keeps unknown
fruit status unknown. New species labels are translated in all four languages.

All mod settings, language, window state and feature preferences now share
mods/wurm-hud-remastered/remastered.properties. A module imports its old settings
only when it has no records in that common file. Existing common records win;
legacy files remain untouched and are no longer written. Waypoint and keybind
data retain their separate files and custom paths. Map caches and explicit
diagnostic exports are stored separately from settings.

Random startup screens begin with a never-shown or least-recently-shown usable
image. Later five-second slides exclude the current session's shown images and
prefer those not shown today (local date). If necessary today's images return;
when all usable images are exhausted, the session flags clear and rotation
continues. Reconnect starts a fresh loading session. Only actual presentation
updates the timestamp and flag, including fixed choices; decoding does not.
The history table is in the common config.

Drag the full map by its wooden frame. Show on map contains red/green circles
for Mobs and a blue star for Containers. Species and age selectors refresh
loaded counts on opening; zero suffixes disappear without hiding any options.
Stone-wall continuation keeps the inventory trowel in Tools and reuses it for
queued actions. Expanded skill research cards and localized Overviews are also
included in this combined release.

Exact animal and Exact age are now two standard rows: ON/OFF, narrow dropdown,
swatch and Color. Their names replace Choose animal/Choose age as defaults;
there are no separate headings or extra selector rows.

Drag inventory items onto a Pin to HUD container to move them into that exact
container through the original client drop handler. Multiple selection and
Shift quantity prompts are preserved. Nested/equipped containers and compact
pins work without opening or activating the container.

Inventory name sorting ignores the native rare/supreme/fantastic prefix, so
rarity does not move a type into a separate alphabetical group. Full visible
names, rarity colours, native groups and numeric columns are preserved.
An ordinary custom name containing rare is not rewritten.

Go to sleep now has two direct YES/NO buttons, without radio choices or Send.
Each action uses the original native answer, including its hidden question ID.
Both captions and the title follow the selected interface language.

ADDED IN 0.7.4

Containers now has Show on map immediately before Add to monitor. Toggle it to
show the loaded containers matching the current filters as blue stars on both
the full map and mini-map. Mobs and Containers can be enabled independently.
Both use the same received catalogue and 250ms filter refresh, without extra
tracking requests, saved waypoint creation or a separate loading radius.
Moving containers retain live coordinates; cave/surface markers stay separated.
Changing the list filters updates its enabled layer. The layer resets on session
teardown, like Mobs.

Route Statistics has three NAV LINE style buttons and a green NAV toggle.
Disable NAV here to pause navigation; enable it again to resume the same target.
Off-road, road and highway speeds start at 8/16/24 km/h. Movement samples learn
actual speeds independently for walking and each vehicle during the session.
Measured speeds update ETA. Stops, teleports and surface/transport transitions
are excluded; an unmeasured surface keeps its default estimate.

The startup collection now contains 17 screens. Silverlake sermons at Revival
event is credited to Opene/Sklotopolis and uses the supplied scene with its
interface removed. The short settings caption keeps the complete title and
credit in the hint. Death retains its ID and Red Leaf/Sklotopolis credit with
new deep, layered abyss artwork conveying a fall into oblivion.

The avatar portrait investigation is deferred as requested; no portrait changes
are included.

FIXED IN 0.7.3

Full-map resizing now survives rendered frames. Native WorldMap.update no longer
resets this custom map to 926x645 after every pointer movement. Use the lower-left
grip to change width and height independently; the top and right edges stay fixed.
Other servers retain their native fixed-size map behavior.

FIXED IN 0.7.2

Includes 579 newly completed world-object icon families from the development
library. The installed catalog now contains 2,020 ready families: 882 item and
1,138 world-object families, with 64/32/16-pixel artwork and reviewed masks.
Unfinished artwork remains excluded.

Drag single items, several selected items or filled containers into Postbox
without the inventory-handler crash. Incoming mail lists and quote forms no
longer act as physical inventory drop targets.

World hover text is restored, including food storage bin names and creature
descriptions. Container weights continue to use the available server data.

Cave-map artwork now loads correctly through the shared game loader, preventing
the repeated HUD rendering error. Hovering dropdowns no longer overflows the
stack. Keybinder waits for the connection before requesting the recipe catalog.

Manual Examine replies remain visible in Events, including drink quality sent
by the server. This also applies with several selected items and pending
background metadata requests.

Both maps refresh from the entire received surface tile buffer once a second,
including terrain edits made by other players and changes in tile state. This
uses existing server data without additional requests. Exact packet coordinates
prevent wrapped buffer slots from appearing at unrelated map locations.
Surface mini-map zoom-out now covers up to 480 tiles per side instead of 160,
so enlarged mini-map windows can show a wider area.
Its contour interval, north/heading orientation, size and zoom are saved locally
in mods/wurm-hud-remastered/remastered.properties.
They survive window recreation, reconnects and restarts; saved dimensions fit
the current HUD. Surface and cave zoom ranges remain independent.

The full map has one lower-left resize button, matching the mini-map treatment.
Drag horizontally or vertically to resize those axes independently, down to a
480x360 minimum. The old four-corner resize mechanism has been removed.

The skill tracker's gain heading follows Recent/Session mode immediately.

Model-name decoding no longer modifies shared storage, preventing concurrent
readers from corrupting native resource paths.

Map texture updates preserve the renderer's texture bindings. The corrected
state leak could disrupt the HUD; check the cave map and underground stability
in your game session after updating.

This ZIP includes all previously integrated crafting, Skills, maps, Quick Turn,
loading-screen and reviewed icon updates below.

NEW IN 0.7.1

All 1,441 ready icon families are integrated: 882 item and 559 world-object
families, each at 64/32/16 pixels with approved material masks. This includes
young lemon, orange and willow, and the repaired walnut wood mask. Exact native
metadata selects artwork; ambiguous matches retain the existing icon. Unfinished
masks and source masters remain in the separate development library.

NEW IN 0.7.0

Quick Turn is integrated as a separate component with its own On/Off settings
block. The switch applies after a complete client restart. It preserves the
standalone numeric tuning and vqt console commands; console On/Off is temporary.
Disable the standalone wurm-vehicles-quick-turn.properties before installation.

Both maps use compact terrain artwork. The main map has an outside frame,
one lower-left resize button and a single-row toolbar that scrolls horizontally with
the mouse wheel or dragging. It reopens at its default size. The mini-map has
a lower-left resize grip and lower-right compass switch for north up / heading
up. Terrain, markers, routes and deed borders rotate together; labels stay
horizontal. Following uses continuous player coordinates with smooth easing.

Mobs has a Show on map switch for the current filtered list. Both maps show
peaceful types in green and aggressive types in red, independently of attitude
and Fo effects. Points follow loaded client actors; hover shows the exact name.
No server tracking requests are added. Exact animal and Exact age each have
their own highlight selector, On/Off and color. Waypoints has a left-hand delete
cross, no Copy column, and measured widths before allocating space to Name.

Skills includes Faith, Favor and Alignment with deity-specific guidance,
including Ivan. Religion uses confirmed own-player server messages instead
of the client's unused Atheist default. If initially unknown, pray once to
identify your deity; priest status needs a confirming server message. Opening
any skill card selects Overview. Small maul Parry includes a Venerable troll
sample with an iron QL90 small maul and full assumptions in its hover. Mining's
diagonal image corruption is fixed without changing its source pixels; all
138 skill images have been checked for the same upload-alignment defect.

Build auto-picks tools from nested backpacks, including before choosing metal.
Damaged stored items have a square hammer Repair button. Next QL estimates
expected successful-action base quality, with assumptions in its hover.
Single-stage recipes hide Continue. Required metal is red until selected,
and ingredient requirements stay hidden until then. Container hovers include
weight in inventory and world/Select, using available server data. Unknown
nearby containers may need one bounded metadata request; unknown is not zero.

Recipe-specific precious-metal quantities are preserved. On this Wurm Unlimited
baseline, the precious group is gold, silver and electrum. There is no general
one-tenth multiplier: small anvils require 2 kg for every supported metal;
recipes specifying 100 g precious lumps retain that reduced requirement.

Start Screens adds Death, based on Red Leaf's Sklotopolis screenshot, with
the interface removed and new horror artwork. The collection now has 16 screens.

FIXED IN 0.6.1

Fixed toolbelt icon recursion that could interrupt HUD rendering after login.
Items without a new catalog icon keep their existing icon. Failed or invalid
new textures also fall back to the existing icon.

NEW IN 0.6.0: POSTBOX

Right-click a working mailbox and choose Postbox. It has three views:
Incoming, Send mail and In the mailbox. Mail service availability, prices,
recipient checks and item restrictions remain controlled by the server.

Postbox works with spirit houses, cottages, mansions and castles, including
renamed objects and server variants that actually offer native mail actions.
A matching display name alone does not turn an ordinary container into mail.

Receiving and inspecting mail

1. Open Postbox on the mailbox you intend to use. Its physical inventory must
   finish loading. Empty an occupied mailbox before requesting incoming mail.
2. On Incoming, refresh the list. Expand containers and select any item to see
   the sender, quality, damage, expiry and supplied enchantment names/powers.
   Selecting or inspecting an attachment does not accept it or spend money.
3. Use Accept / pay for the selected package, or Return package to refuse it.
   A container and everything inside it form one package. Selecting a child
   still acts on that whole package. Already-returned mail cannot be returned
   again when the server omits that option.
4. Accept and pay for all covers every package in the CURRENT server list,
   including free items, COD and returned-mail retrieval charges whose exact
   prices were supplied. The list count and aggregate bank charge are shown.
   The action is unavailable if the mailbox is occupied, an operation is in
   progress, the balance is insufficient or a complete price/balance is unknown.
   It never selects only the affordable items or silently pays for unseen pages.
5. Accepted mail goes into the PHYSICAL MAILBOX, not straight into your bags.
   Open In the mailbox, then use Take into inventory or ordinary inventory
   actions. Empty it before refreshing/receiving the next batch. Servers may
   limit one incoming list to 100 top-level packages.

The server sometimes leaves charge cells blank. Postbox shows an unknown
amount instead of inventing free postage. Receiving one such package requires
an explicit warning confirmation authorizing the server-defined charge.

Before receipt, right-click offers Inspect mail manifest. The pending form
has no real world item ID, so ordinary server Examine is unavailable there.
After receipt, and for owned outgoing items, the real inventory retains normal
right-click actions and Examine. Unprovided weight/model/hidden properties
are not fabricated. Expiry and return rules follow the server.

Sending one item, several items or a filled container

1. Choose Send mail. Drag the actual items from your inventory into the mailbox
   using normal inventory transfer. Filled containers and nested contents stay
   together. Inspect them through their normal inventory menus as needed.
2. Use Prepare shipment. Enter one recipient for the whole batch. Each listed
   top-level row has its own COD checkbox and G/S/C/I price fields. The item-name
   column uses one third of its previous width; full names remain in hints.
   Unchecked COD means normal postage paid by the sender. Quality/damage help
   distinguish equal item names. Enter COD prices directly in their item rows.
   Every physical top-level mailbox item is included. Take unwanted items out
   before preparing the shipment, especially previously received mail.
3. Use Calculate postage. The server validates the recipient/items and returns
   its actual quote beside the same rows, retaining your entered prices.
   Use whole G/S/C/I amounts, 0 through 99 in each field.
   The recipient pays your COD price plus postage;
   you receive your price. Normal postage is charged to the sender.
4. Review the recipient, contents, server postage and payment modes. Only the
   final Send shipment button dispatches the goods. Enter, Inspect, editing,
   changing tabs, closing and cancelling do not send a shipment.
5. If the mailbox contents change, prepare a fresh quote. Repeat transaction
   clicks are blocked. Follow the operation status and actual server messages;
   a submitted request is not advertised as successful delivery or acceptance.

Mail sends game items, including supported inscribed paper/papyrus. It does not
add an unsupported email-text composer or delivery/read tracking. The server
can reject coins, unfinished items, locked/unavailable goods and other restricted
contents. One batch has one recipient; use separate batches for other people.

INSTALL OR UPDATE MANUALLY

Upgrading from 0.10.4 or earlier? Install wurm-hud-remastered.zip manually
once. These clients cannot fetch the current download automatically.
From 0.10.9 onward, automatic updates use the same ZIP as manual installs.
If you already updated through a compatibility download, enter the game once
and restart with automatic updates enabled to finish the migration.

Requires Wurm Unlimited, Java 8 and Ago's Client Mod Launcher.
Download: https://github.com/chamomilo/wurm-hud-remastered/releases/latest

1. Close the entire game client AND WurmLauncher. Back up bindings, waypoints,
   alarms, camera state and mod settings outside the installation directory.
2. Disable duplicate standalone loader descriptors by renaming .properties to
   .properties.disabled: WU-third_person_view, alarmclock, armor-material-colors,
   highres-hud, highres-startup, keybinder, wurm-highres, wurm-waypointer,
   wurm-vehicles-quick-turn and connectionfix.
   Keep predecessor standalone healthbar/selectbar/fighting HUD disabled too.
   Preserve their folders and saved data. Avatar2 stays a separate mod.
3. Extract wurm-hud-remastered.zip into WurmLauncher, merging mods and
   replacing the Remastered descriptor and JAR if present.
4. When manually upgrading from 0.10.4, remove the superseded
   mods/wurm-hud-remastered/wurm-hud-remastered-0.10.4.jar. For a build from
   0.10.5 through 0.10.7 remove its corresponding versioned JAR. Keep saved data.
   For earlier manual upgrades remove the JAR matching the old version
   (for example wurm-hud-remastered-0.4.10.jar) from that same folder.
   Future versions replace wurm-hud-remastered.jar at the same path.
5. Start through Client Mod Launcher. Open Main menu > Wurm HUD Remastered.
   Module switches apply after a COMPLETE client restart. Check your existing
   data before deleting any backup.

In SkloGraphics compatibility, choose Remastered (default), SkloGraphics
or Vanilla separately for 3rd person view, map, minimap and inventory windows.
The inventory choice covers the player inventory, chests and bags. Restart
the client completely. Vanilla uses the standard client and adds no minimap.
Remastered inventory windows require High-res HUD with inventory enabled.
Remastered maps require Waypointer. Use the minimap console command to toggle
the Remastered minimap with any full map.

Water divining (Waypointer > General, enabled by default)
Use a pendulum and wait for its English reply in Events. Blue tiles indicate
possible springs. Red marks previous readings and amber warns of conflicting
clues. The marker suggests a reading. Green means a confirmed spring.
A failed reading excludes nothing. The assistant sends no actions.
Use wp water for status, wp water nav to navigate, wp water undo to remove
one reading or wp water reset to clear the search. Use wp water range 10
for servers without material bonuses, or wp water range auto for detection.
Ranges 9 to 12 affect new readings. Searches follow you into caves. They
clear after 15 minutes without a new reading, on character changes and on
disconnect.
Thanks to Axeblade for Water Divining inspiration and compatibility reports
for SkloGraphics and bdew's Custom Actions. His references include Wurmpedia
for pendulum messages and bdew for the compass example. The Remastered
implementation was written independently.

Connection Fix is enabled by default. When the server closes the TCP
connection, the client uses its normal disconnect handling. The switch is
under Modules in Remastered settings.

The ZIP contains exactly three files:

    README.txt
    mods/wurm-hud-remastered.properties
    mods/wurm-hud-remastered/wurm-hud-remastered.jar

One JAR contains all code, enabled modules' resource packs and the pinned
high-res UI SDK. No research, scripts, logs, screenshots, loose assets,
experimental packs or saved player profiles are included.

Saved data and upgrades

Keep mods/wurm-hud-remastered when updating. Back up this folder before a
reinstall. Remastered imports the previous user-home/.chamomilo/remastered.properties
if the new shared file is missing. Camera state is part of that shared file.
Each installation now has its own settings.

On their first enabled start, modules copy existing default data into
mods/wurm-hud-remastered. Keybinder uses keybinder/ for bindings and account
states. Waypointer uses waypointer/ for marks, maps, deeds and logs imported
from wurm-waypointer-data and mods/wurm-waypointer. HUD data uses highres-hud/
and combat-knowledge/. Performance captures go to diagnostics/.
Current files win. Original files are left untouched. Custom data paths
stay in effect. Check your data before archiving old
folders, especially if a standalone mod still uses them.

Keybinder adds 11 disabled examples when it creates a new bindings file.
Choose your own tools and containers before enabling them. Updates keep
your saved bindings and leave deleted examples out, even after you clear
the entire list.

Moving from standalone Keybinder

Keep mods/keybinder and its keybinds.properties and
keybinds.properties.accounts files. If a custom Keybind file was configured,
back up that file and its .accounts companion instead. Older accounts may not
have the companion. Back up mods/keybinder.properties (or its disabled copy),
mods/keybinder.config and ~/.chamomilo/mod-settings/keybinder.properties too.
Here ~ means your Windows user home directory.

Rename only the standalone loader descriptor; do not delete its data folder.
Remastered reads the old settings and bindings in the same WurmLauncher folder.
No export/import is needed for this migration. If bindings appear empty, check
Keybinder's Keybind file setting against the new default
mods/wurm-hud-remastered/keybinder/keybinds.properties or your custom path.
Restart the client after editing the path. A path
change does not move or merge files. Restore matching backup files together
while the client is closed.

THE INCLUDED COMPONENTS

- Keybinder: existing bindings, action queues and account selections.
- Waypointer: waypoints, compass and navigation with preserved saved data.
- High-res HUD: inventory/containers, Chat, Events, Build/recipes, Skills/cards,
  character/equipment, menu, health/select/fighting panels, pins and Postbox.
- Alarm Clock: alarms and timers; HUD Settings > Timers opens Alarm Clock.
- Third Person View: the native-compatible camera controls and saved state.
- High-res Icons: the reviewed integrated item-icon pack.
- Material Colors: the supported material palettes and masks; SkloGraphics
  retains unrelated lighting, shaders and world effects.
- Startup Screen includes 22 loading screens with credits.
- Quick Turn: responsive cart/wagon visual steering, hitch/rider/particle follow.
- Connection Fix: native disconnect handling when the server closes the connection.

Settings are on the local shared page. Default data stays under mods/wurm-hud-remastered.
Recent integrated changes also include the startup update progress window,
per-session recipe Back/Ahead history, the recipe Craft action, and the fix
that keeps floor-loom damage separate from its crafting weight.

Enabled Remastered interfaces take priority over overlapping SkloGraphics UI.
Other SkloGraphics interfaces and effects remain available. The shared window
chrome supports reading size changes and opacity without changing game data.

CHECK IN GAME AFTER INSTALLING

For 0.8.0:

1. Open the full map. The title and lower status sit directly on the wooden
   rails without black plates. Terrain reaches the lower rail; labels stay clear.
2. Shrink the window until controls overflow. Both arrows appear, scroll the
   strip on completed clicks and stop at the endpoints. Release outside an arrow
   to cancel. Wheel scrolling and horizontal dragging still work.
3. Scroll the narrow toolbar, then widen the window slightly and fully. The
   first button returns to the left; arrows disappear once all controls fit.
4. With the strip scrolled, use the upper-right frame Close button. Reopen the
   map and check lower-left resizing, fixed top/right anchors and normal panning.
5. Check all four languages at narrow/default sizes. Long status text has a
   full hover hint, the title clears Close and the footer clears the resize grip.
6. In Tree Hunter, open Species and scroll to the bushes. Select a bush plus a
   tree, apply age/harvest filters and enable the finder. Matching received tiles
   should highlight. Switch languages and restart: saved species remain selected
   (the finder itself still requires manual activation after a restart).

For 0.7.4 and the retained map-resize fix:

1. Resize the full map with its lower-left grip in both axes. Dimensions survive
   movement and rendered frames; top/right anchors stay fixed. Reopen the map.
2. On Containers, filter the list and enable Show on map. Blue stars appear on
   both maps for matching loaded containers, with names on hover. Disable this
   layer while Mobs stays enabled; its animal markers remain visible.
3. Open Route Statistics during navigation. Click all three NAV LINE styles:
   the selected style and route rendering change together. NAV starts green;
   turn it off and on to pause and resume the same target from this window.
4. Travel steadily for several seconds on off-road, road and published highway
   surfaces. The corresponding default 8/16/24 km/h row becomes measured and ETA
   updates. Stopping must not overwrite the travelling speed with zero.
5. Change vehicle or dismount: a new transport starts with its own defaults.
   Return to the previous transport to restore its session measurements.
   Reconnect to verify session cleanup and ordinary map/navigation behavior.
6. Choose Silverlake sermons, restart and inspect its picture/title/credit.
   Repeat with Death: the abyss has visible depth and the original credit.
   Check Random rotation, narrow settings and all four interface languages.

Earlier integrated fixes:

1. Drag one item, several selected items and a filled container into Postbox's
   Send and Mailbox inventory views. The client stays open and the selected
   items move into the physical mailbox with their nested contents retained.
2. Drop over Incoming and a draft/quote form: no transfer occurs. Preparing or
   cancelling a quote never sends mail; only the separate final Send does.
3. Hover a renamed food storage bin, a ground item and a creature. Their names
   and original server descriptions remain visible; known weights still appear.
   Hover dropdowns in server forms: the selected value appears without freezing.
   Examine a drink manually: the server's description and QL reach Events.
4. Enter a cave, enable Cave view, walk and mine. Check received terrain and
   updates with contours on/off. HUD text, icons and windows should stay stable.
5. Leave and re-enter the cave, then reconnect. Repeat the hover and Postbox
   checks and confirm normal inventory transfers and toolbelt actions.

Earlier integrated changes:

1. Disable the standalone Quick Turn descriptor manually. Toggle the integrated
   Quick Turn block and restart: enabled carts/wagons turn promptly with their
   hitch/rider; disabled mode uses native steering. Check boats and ridden horses.
2. Open Mining and other skill cards: images are straight and each opening starts
   on Overview. Inspect Faith/Favor/Alignment, pray to Ivan and check confirmed
   deity. Inspect small maul Parry and its sample assumptions.
3. Choose small anvil: metal is required/red, requirements are hidden until a
   selection, the backpack mallet auto-picks, Continue is absent and Next QL is
   numeric after materials/skills are known. Click Repair on a damaged tool.
4. Hover filled containers in inventory and world/Select: weights appear when
   metadata is known, without counting nested contents twice. Ordinary Open and
   inventory transfers still work.
5. Check terrain artwork on both maps, lower-left resize buttons, scrolling main toolbar,
   default main-map size on reopen and the mini-map compass toggle. Turn/move:
   points, routes and deed borders rotate together; labels remain horizontal.
6. Test Show on map with filtered peaceful/aggressive mobs and exact-name hovers;
   Exact animal/age colors; waypoint delete cross. Select Death at the next start.
   Check narrow windows, four languages, SkloGraphics, bindings, timers and Postbox.

Native parser/serializer, UI/layout, regression and loader checks are automated.
Live server transactions, real GPU rendering and delivery require these manual
in-game checks. No game installation files are changed by the build process.

GUIDES, CREDITS AND LICENCES

Component guides: https://github.com/chamomilo/wurm-hud-remastered
The public repository contains documentation; project source/research stays local.
Original namespaces, saved data and required notices are preserved in the JAR.
The embedded high-res UI SDK is pinned to 0.4.15 and included once.

Startup artwork credits remain on the images. The collection includes
A Day of Climbing (FlpSilva), Avallone Docks (Encode), A Fine Work (Mlemow),
Need a brew ? (Wolfbane), Troll King Slayer (Cudlekinz | Sklotopolis),
Death (Red Leaf | Sklotopolis), Silverlake sermons at Revival event
(Opene/Sklotopolis), Cathedral at Draynor Village (Spyrian, Infinity 6 server
of Sklotopolis), Horses looking so... and Northern Lights (Heather |
Sklotopolis), and Santa clause style wagon (Axeblade | Sklotopolis).
Compact terrain artwork comes from the user-supplied Thources Minimap 1.0.0
reference archive. Its executable mod classes are not included.
See the published component guides and embedded notices for original projects.
