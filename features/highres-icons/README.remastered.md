# High-res Icons in Wurm HUD Remastered

Compared with the latest public standalone release: [High-res Icons v0.2.5](https://github.com/chamomilo/wurm-high-res-icons/releases/tag/v0.2.5).

Detailed 32 x 32 runtime item icons retain material colours, animated rarity
highlights and magic shimmer across supported item views.

- The completed old and modern fishing collections add distinct rods, poles,
  lines, hooks, landing net, reel components and assembled reels. Material masks
  preserve cotton line, stone sinkers, leather grips and fixed fittings.
- Finished tools and separate parts have matching artwork: mallet, hammer,
  pickaxe, rake and shovel, with distinct wooden/metal shovel blades. The rake
  uses six widely spaced teeth. Leatherworking knife and blade are separated
  from cutlery; the stone chisel follows the metal stone-cutting tool.
- Training equipment, weapons, ammunition and unfinished parts have additional
  artwork, including different axe/maul sizes and heads. Sickle and blade follow
  the curved game model and wrapped grip. Separate short-bow states are selected
  only when the client supplies a distinguishing name or model marker.
- Shared icons are resolved using confirmed names, models or standard weights.
  Ambiguous renamed items and generic recipe labels keep the existing icon.
- Runtime icons, mappings and masks are embedded under the module's own prefix
  in the sole Remastered JAR. The module switch controls resource activation;
  saved icon, material and effect settings remain compatible.

The runtime catalogue includes 3,502 reviewed artwork families (1,275 item and
2,227 world-object families), each at 64/32/16 px with the applicable material masks.
All 110 catalogued painting models share a framed landscape icon. Cargo states
use the matching native model when it is available during loading.
Reviewed butchered corpses share their intact counterparts' icons. Bed, tapestry,
table and trophy variants use their current model when the client has matching
data for the same object. The expanded bindings also cover inventory and crafting
items from supported server mods.
Food preparation names, named piles, fillets and fixed recipe results reuse
their reviewed artwork. Additional bindings cover lit lamps, trellis ages,
fishing rods with fitted reels, and Novus crafting results and ingredients.
Exact native metadata selects the artwork; ambiguous or unavailable matches
retain the existing icon. New artwork continues in the separate development
library. Masters, source references and unfinished masks are excluded from ZIPs.

Install and configure this component using the [Remastered guide](../../README.md).
