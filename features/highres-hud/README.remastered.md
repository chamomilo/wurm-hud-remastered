# High-res HUD in Wurm HUD Remastered

## Manage Friends in 0.11.0

Right-click Body and choose Manage → Friends. Sort by name, last seen,
server or category. The star pins a row locally. Press Enter in the note
field to save the note and category together. In PM, Enter sends the first
message and moves the cursor to the private chat tab.

Open Permissions to choose an object or Apply to all. The preview shows
the changes for each object. Bulk changes preserve other grants and skip
personal denials. Management includes all ordinary use rights. The server
processes each object separately. Stopping leaves completed changes in effect.

Search lists personal entries reported by the server. It can omit inherited
rights. To include a locked container, open Manage Item on it during the
current session. Removing a friend leaves their object permissions in place.

Double-click a recognized world container to run the native Open action. World
and Select tooltips no longer ask for weight. Inventory and container-window
rows still show the weight supplied by the server.

## Fighting HUD in 0.10.4

Offered and active special moves have pictograms for their native move IDs.
Automatic combat shows a readiness pictogram before a move starts. A sickle
uses dedicated artwork where available. Hover for the move's effects, wind-up,
estimated success chance and stamina cost.

## Performance recorder

Open **Performance recorder** from the in-game main menu. Select **Start
recording** to sample Windows process CPU, memory and available GPU and paging
counters once a second. The recorder continues when the window is closed.
Reopen it and select **Stop recording** to finish, or let it stop automatically
after 15 minutes. Each session has a UTC-stamped folder under
`%USERPROFILE%\.chamomilo\wurm-hud-remastered\diagnostics`. The same folder
contains `frame-timings.csv` with UTC end times and durations in nanoseconds for
frame intervals, frame rendering, the client tick, world rendering, HUD window preparation, map
refreshes, map drawing, and window output. `gc-pauses.csv` records JVM garbage
collection events with UTC start and end times and durations in milliseconds.
Frame intervals measure time between frame starts. The other measurements can
overlap and should be compared individually. For a freeze or black scene, note
the approximate time and whether the HUD stayed visible.

## Remastered 0.9.4

Visible gems and eligible inventory or container items, including tools, are
checked quietly for magic. Confirmed items have a rarity-colour name glow and
a localized hint. Results last for the login session and are refreshed after
casts, dispels and item updates. Manual Examine stays visible in Events.
Narrow saved chat windows reopen with room for both channel tabs and controls.

## Remastered 0.9.3

Bulk Transfer can take matching items of any quality from the same storage,
highest quality first. The chat rename and private-chat prompts focus the
visible text field on opening. Confirmed enchantments make inventory names glow
in their rarity colour. Fighting HUD tracks confirmed auto-combat stance,
refreshes hit chances and displays expected pre-armour damage and estimated
combat ratings.

## Remastered 0.7.0

Mining artwork has a lossless native upload-alignment fix; all skill images were
audited. Skill cards add Faith/Favor/Alignment, Ivan guidance and the small-maul
QL90 iron / Venerable troll sample. Every invocation starts on Overview. Religion
uses confirmed own-player messages; pray once if unknown, rather than treating the
unused client enum as Atheist. Build supports nested backpack tool auto-pick,
visible hammer Repair buttons with a texture-independent fallback, expected base
Next QL, required-metal highlighting and single-stage Continue hiding. Container
weights appear in inventory and world/Select when server metadata is available.

Compared with the standalone baseline: [High-res HUD v0.8.7](https://github.com/chamomilo/Wurm-HighRes-HUD/releases/tag/v0.8.7).

The unified Inventory, Containers, Character, Chat, Events, Build/recipes,
Healthbar, Select bar and Fighting HUD retain their native gameplay actions.

- Postbox is available on world objects whose native server menus offer mail.
  Inspect complete recursive incoming manifests and enchantments, accept/pay
  or return whole packages, or accept the current known-price list together.
  Received items enter the actual mailbox and retain normal inventory actions.
  Sending supports several roots and filled containers, one recipient, per-root
  COD and an authoritative server quote followed by an explicit Send action.
  Native forms remain the transport; no server mod or invented item IDs are used.

- K opens the skill browser with cards for all 138 skills, groups and
  characteristics. Click a skill or use Build skill help to open its card.
  Overview, Status, Actions, Skillgain, Titles, Relations and Wiki share the same
  structure. Cards include themed artwork, current-state calculations, skill
  milestones and links to related skills. Skillgain shows gain chance and gain
  amount separately, current modifiers and gain per hour when inputs permit.
- Remastered owns the windows it replaces when SkloGraphics is also installed.
  Character, Skills, Chat, Events, Menu, Rename and Journal use the Remastered
  presentation while retaining native models, input, history and saved state.
  Unrelated SkloGraphics features remain available. Remastered uses its own
  embedded controls and resources in both hook orders.
- Mod-authored interface text supports English, Brazilian Portuguese, German
  and Russian, including skill explanations and generated calculation labels.
  Original external Wiki excerpts keep their source language.
- Pin any carried inventory or equipment item, including nested bag contents,
  through Pin to HUD in its normal context menu. One left click activates the
  exact item as a tool; a double click opens a container. Right click keeps its
  native actions and adds Unpin from HUD, Small (44 px) and Medium (70 px).
  Large (102 px) uses the matching 64 px catalogue icon at 96 px inside
  the frame. Items with only a stock or older 32 px icon omit Large.
- Pins can be dragged and retain item IDs, sizes and positions per server and
  character. Unavailable items keep their saved shortcut. The actual active
  tool has a green inner outline, a clockwise travelling bright segment, a lower
  marker and a translucent face; inventory and hotkey changes update it too.
- Repeated Build/Continue clicks and numbered Build queue buttons reserve exact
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
and combat knowledge paths are preserved. Required default resources load from
the single JAR; no loose portrait profile file is installed.

Install and configure this component using the [Remastered guide](../../README.md).
