# Zombies Build Kit Base resource pack

This resource pack supplies shared Zombies Build Kit item models, textures, HUD fonts, gameplay audio, generated shared models, and reusable Panzer presentation assets. It requires the matching ZBK base pack datapack.

The base pack assets live under `assets/zbk/`. Use `zbk:` for the base pack item models, fonts, textures, and sounds. The matching datapack keeps its `zombies:` gameplay function and dialog IDs.

The base pack also overrides Minecraft HUD sprites to hide the vanilla hearts, hunger icons, and experience bar behind the ZBK HUD. These transparent sprites cover normal and special heart variants and belong in the base pack so every map gets the same HUD behavior.

The GUI atlas definition at `assets/minecraft/atlases/gui.json` registers the hotbar texture a second time under the reserved sprite ID `zbk:diagnostic/hotbar_layout_probe`. This unused sprite changes atlas packing to work around purple hotbar rendering observed on Minecraft 26.2 without Axiom. Keep its ID and texture reference intact to preserve the tested layout workaround. It reuses the existing artwork and requires no client mod or separate diagnostic pack. Resource packs that change GUI atlas contents can affect this workaround; test the final pack stack after changing those contents.

Magenta stained glass panes use the empty `zbk:block/invisible` model as invisible collision blocks for Build Kit mechanics. The override lives in the base pack so map datapacks can use the same block consistently.

The base pack replaces the zombified piglin ambient, hurt, and death sounds with zombie recordings under `assets/minecraft/sounds/mob/zombie/`. It silences the zombified piglin angry sound and all wolf ambient, growl, hurt, death, pant, whine, and shake sounds; footsteps are unchanged. It also supplies the zombie and zombified piglin textures used by shared enemies, the hellhound wolf textures under `assets/minecraft/textures/entity/wolf/` used by dog rounds, and the supplied Richtofen mannequin skin at `assets/minecraft/textures/entity/player/richtofen.png`. The base pack mannequin profiles reference the zombie and Richtofen textures by their vanilla resource paths, so keep these files in the base pack for every map.

Dog rounds equip players with a carved pumpkin whose head model is hidden, so the fog comes from the pumpkin overlay. The base pack replaces that overlay at `assets/minecraft/textures/misc/pumpkinblur.png` with the ZBK dog round fog.

The base pack sound events include round and game cues, dog and teleporter effects, menu music, and four-character gameplay callouts. These play with the base pack alone. The reusable radio includes all ten tracks through `zbk:radio`, with audio files under `assets/zbk/sounds/radio/`; it requires no map add-on. Individual tracks also have `zbk:radio.<track>` events. Map resource packs may supply their own location music and Easter egg audio.

The base pack silences Minecraft's own background music. `assets/minecraft/sounds.json` replaces every vanilla `music.*` event with the silent `assets/minecraft/sounds/empty.ogg`, so biome, creative, underwater, and dimension tracks never play over a match. The title screen event `music.menu` plays the ZBK menu theme instead. Music discs are unchanged. When a Minecraft release adds a music event, add it to this file.

## Death Machine model

The Death Machine uses the updated six-barrel geometry through `models/item/guns/special/death_machine_geometry.json`. Both the base model and Vivecraft overlay inherit this geometry while retaining their own held-item transforms. The item atlas registers its texture directory. This weapon belongs to the base pack and requires no map resource pack.

## Perk machine models

The ten cabinet models use item IDs `zbk:map_elements/perks/<perk>` and geometry under `models/item/map_elements/perks/`. These are separate from the `zbk:perks/<perk>` bottle items. The matching datapack supplies placement, barrier collision, purchases, and deletion, while old block machines remain supported. Deadshot Daiquiri (`deadshot`), Widow's Wine (`widows_wine`), and Electric Cherry (`electric_cherry`) also have bottle items and HUD icons. Their HUD and item icons share continuous gold shield borders. The matching datapack grants all three through Player Tools and Wunderfizz. Deadshot also supports cabinet purchases and non-explosive gun headshots; Electric Cherry supports purchases and reload/downed stun waves. Widow's Wine gameplay is not implemented.

The runtime JSON and textures are exported from Blockbench projects. Authoring projects and export scripts are not distributed.

The authoring projects trace each cabinet in image coordinates, with the left of the artwork at low X. Minecraft draws a north face with the left of its texture at high X, so the exporter mirrors every cabinet across X=8. Raised panels, signs, and lettering then sit over the matching cabinet artwork. Fixed display transforms are measured on the mirrored source before simplification, so placement stays centered on the footprint.

Deadshot Daiquiri has a tapered blood-red cabinet, dark tarnished metal lid and lower trim, muted olive-green side panels, a recessed dispenser, and a raised target badge beside its margarita glass. The glass uses sixteen bowl levels with five depth bands per level to round both its profile and footprint. Its rim has a dark burgundy drink surface and a blood-stained metal edge. Dried blood, grime, and scratches cover the cabinet, bowl, and target badge. Cabinet sides and rear use plain material regions without repeating the front lettering or dispenser.

Widow's Wine and Electric Cherry trace their own front-on artwork. Their solid cabinets and raised controls have opaque backing beneath transparent artwork pixels, including across simplified contour slabs. Side, top, and bottom faces use opaque materials wherever their original UV rectangles crossed transparent background. The web wings, crown spikes, base web, Electric Cherry sign frame, and Deadshot target badge retain transparent front and back cutouts. The three new cabinets have vented rear service panels with steel frames. Electric Cherry uses four short brushed-metal feet and metal cabinet sides instead of stretched front-artwork samples. Electric Cherry has metal foot sides and a thin metal sign rim with finer contour steps; the printed sign artwork stays on the front and rear faces. These decorative panels do not define the footprint used to center a cabinet on its marker.

The exporter simplifies all ten cabinets:

- Adjacent contour slices merge into slabs that enclose their source slices. A slab's outline varies by at most 0.25 model units, or 0.4 units on parts without artwork. Curves are deliberately stepped to reduce rendering cost.
- Slab UVs follow the source projection. Slices merge only while the artwork stays within about 2.5 texels of its traced position; otherwise they remain separate.
- A traced outline can end in a bottom slice that covers only part of the width. The exporter widens that slice to the one resting on it, so cabinets and bases have level, complete bottoms. Rounded corners are unchanged.
- Quick Revive's sloped lid gets smooth covers at the lid's own angle, with the lid badge lying flat on them. The stepped lid stays underneath as the solid body. This uses the free element rotation angles of Minecraft 26.2.
- The Wunderfizz orb becomes cuboids that share its center and reach its surface with every corner, so it steps evenly toward all sides. Its front and back keep the projected artwork, and the side of each step repeats the artwork along its own edge. Faces of different orb cuboids can share a plane, where they show the same texels.
- Every cuboid grows by 0.01 units with matching UVs, so neighboring cuboids overlap instead of leaving pixel-wide cracks along shared edges.
- Faces fully covered by opaque, unrotated closed cuboids are removed, and elements with no remaining faces are dropped. Partially exposed faces, rotated details, separated hardware, and per-element shading remain.
- Mule Kick's side fins extend inward into the cabinet shell, including its tapered lower section, so both plates remain attached.

| Cabinet | Cuboids | Faces |
| --- | --- | --- |
| Juggernog | 48 | 241 |
| Stamin-Up | 141 | 648 |
| Speed Cola | 92 | 444 |
| Double Tap | 98 | 464 |
| Quick Revive | 116 | 589 |
| Mule Kick | 133 | 641 |
| Der Wunderfizz | 271 | 1341 |
| Deadshot Daiquiri | 131 | 587 |
| Widow's Wine | 128 | 341 |
| Electric Cherry | 186 | 663 |

Perk textures live in `textures/item/map_elements/perks/` and are registered in the item atlas. Each cabinet has one artwork texture, `<perk>_1.png`, cropped to the texels its model uses. Juggernog also keeps its small palette, `juggernog_0.png`. All ten cabinets share one material atlas, `perk_materials.png`. Deadshot additionally uses `deadshot_3.png` for its opaque blood-stained cabinet materials, with continuous UVs across the tapered body. Every texture has power-of-two sides of at most 1024 pixels, which keeps mipmapping available for the whole item atlas. Texels outside the traced artwork take the color of the nearest traced texel, so slab edges and mipmaps do not pick up the blank background. The Deadshot Daiquiri, Widow's Wine, and Electric Cherry textures keep an alpha channel for their cutout panels.

Wunderfizz's frame and base use dark aged metal with muted brushed-steel trim from the shared material atlas. Its orb artwork, blue badge, and brass platform retain their original materials. Its curved surfaces keep the source model's disabled directional face shading.

Reload resources with F3+T after updating the pack.

## Install

1. For your own world, install the matching base datapack and download the base resource pack ZIP from the [repository releases](https://github.com/Stews-Creations/zbk_resourcepacks/releases/latest). Enable the resource pack in Minecraft.
2. For Vivecraft, download the optional base pack Vivecraft overlay from the same release and enable it above the base pack.

Released ZBK map worlds include their required base pack and map resource assets, so players need only the world download. Map pack folders in this repository are references for world authors.

Refresh resources with F3+T after changing files.

## Pack metadata and licensing

Source metadata displays `0.0.0-dev`. Packaging stamps the chosen release version into the description, `zbk.version`, and a generated `VERSION` file. Minecraft Java 26.3 requires resource format 97.1. Model elements use `shade_direction_override` for fixed shading. ZBK custom assets use the project license and media permission. The release ZIP keeps these documents and third-party notices in `LICENSES/`.

## Supported guns

Gun models cover the BO3 arsenal, Ray Gun, and Death Machine. Retired generic gun item definitions, models, and textures are not included. Shared audio required by supported weapons remains in the base pack.

## Model organization

Model paths below are relative to `assets/zbk/models/`.

| Folder | Contents |
| --- | --- |
| `item/guns/` | `pistols`, `submachine_guns`, `assault_rifles`, `shotguns`, `light_machine_guns`, `sniper_rifles`, and `launchers`; Ray Gun in `wonder_weapons`, Death Machine and its shared geometry in `special` |
| `wall/guns/` | Wall-buy gun models grouped by the same weapon types |
| `item/special_equipment/` | Grenade, Widow's Wine grenade and red spider pickup, Monkey Bomb variants, Trip Mine variants, and Rocket Shield parts, charges, and HUD models |
| `item/powerups/` | Powerup drops and their HUD models |
| `item/perks/` | Perk item models |
| `item/melee/` | Knife, Bowie Knife, and puncher |
| `item/map_elements/` | Workbench, wall-gun marker, and Pack-a-Punch parts |
| `props/` | Floating vehicles and explosive barrel |
| `block/` | Invisible collision-block model |

Item definitions under `assets/zbk/items/` follow the same categories, without the model-only `item/` prefix. For example, `zbk:guns/pistols/mr6` selects `zbk:item/guns/pistols/mr6`, and `zbk:wall/guns/pistols/mr6` selects its wall model. Rocket Shield charge variants use `special_equipment/rocket_shield/shield_1` through `shield_3`. The shared `empty` definition stays at the root. Generated enemy assets retain their exporter-owned paths under `assets/animated_java/`.

Install the matching datapack with these item IDs. Previously saved items using old IDs must be recreated; reload resources with F3+T and rebuild placed displays through their owning system.

Custom model overrides must use these categorized paths. The base pack Vivecraft overlay mirrors the held-gun paths so its transforms apply to the same models.

## Perk bottles and HUD icons

All nine `zbk:perks/<perk>` items use the same six-piece bottle shape and display transforms. Held items and Wunderfizz previews show the labeled glass bottle. The inventory view shows the shield icon from `textures/item/perks/<perk>.png`. Each 512 x 512 `<perk>_bottle.png` atlas supplies the label, glass body, neck, and cap.

Juggernog uses red glass, Double Tap amber, Mule Kick olive green, Quick Revive blue, Speed Cola bright green, and Stamina Up orange. Each label carries the perk's name and shield. Deadshot Daiquiri, Electric Cherry, and Widow's Wine retain their olive, red, and black finishes.

HUD textures under `textures/font/hud/` retain the existing 24 x 138 canvas, icon baseline, and fixed-width font anchors. `font/hud.json` registers Deadshot, Electric Cherry, and Widow's Wine as U+E036 through U+E038. Icons appear in acquisition order; the matching datapack still caps ownership at four.

Widow's Wine uses `zbk:special_equipment/widows_grenade` for its thrown projectile and `zbk:special_equipment/widows_spider` for the red grenade-refill pickup. Their models and textures live under `item/special_equipment/`. The grenade has a dark burgundy and charcoal body with silver webs and metal hardware; the pickup is a transparent red spider sprite with a blue particle halo supplied by the datapack. Temporary zombie web displays use the vanilla cobweb block model without placing blocks.

The grenade HUD switches to `textures/font/hud/grenade_widows.png` (U+E003) while Widow's Wine is owned. It renders at 8 pixels high (60% larger than the normal glyph), with a two-pixel left offset that preserves the count and surrounding HUD positions. The datapack dims it at zero charges in both HUD layouts.

## Texture organization

Textures under `assets/zbk/textures/item/` match the model categories: `guns/<type>/`, `special_equipment/`, `powerups/`, `perks/`, `melee/`, and `map_elements/`. Held and wall-buy guns share the same gun textures. Perk bottles live alongside their perk textures; equipment layers, Rocket Shield charges, and Pack-a-Punch materials stay together in their respective subfolders.

Death Machine textures, including the exported `death_machine_0.png`, live in `item/guns/special/`. Its exporter and item-atlas entry use that directory. Fonts and HUD imagery remain under `textures/font/`, shared enemy materials under `textures/entity/`, and vanilla overrides at their required Minecraft paths. Sound paths are unchanged. Custom texture overrides must mirror the categorized texture paths.
