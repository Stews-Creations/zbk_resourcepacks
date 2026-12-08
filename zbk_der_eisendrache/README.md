# ZBK Der Eisendrache resource pack

This optional map resource pack supplies Der Eisendrache models, textures, sound events, audio, fonts, and the map inventory screen override under the `zbk_der_eisendrache` namespace. It requires the matching ZBK base pack and Der Eisendrache datapacks and resource pack.

Targets Minecraft Java 26.3, resource format 97.1. Source packs display `0.0.0-dev`; release packaging stamps the selected version.

## Installation

Enable `ZBK Der Eisendrache` above `Zombies Build Kit Base`. For Vivecraft, enable `ZBK Der Eisendrache Vivecraft Overlay` above this pack and the base pack Vivecraft overlay. Keep unrelated map packs disabled for the world. Refresh client resources with F3+T after replacing packs.

The inventory screen texture intentionally replaces Minecraft's native inventory background while this map pack is enabled. The original resource pack already used this screen artwork as a global override. Reusable Panzer presentation textures and sounds are supplied by the base pack under their shared `zombies:` identifiers; this map pack owns the DE-specific encounter behavior.

## Contents and license

Models, item definitions, and textures are grouped by purpose within `assets/zbk_der_eisendrache/`:

| Category | Paths |
| --- | --- |
| Pack-a-Punch | Models and textures in `item/map_elements/pack_a_punch/`; item definitions in `map_elements/pack_a_punch/` |
| Fuse and powerups | Models and textures in `item/powerups/`; fuse item definitions in `powerups/` |
| Tram and rocket | Models and item definitions in `props/tram/` and `props/rocket/` |
| Equipment | Grenade textures in `item/special_equipment/grenade/` |
| Quest board | Models in `quest/hud/<quest>/` and textures in `item/quest/hud/<quest>/`; item definitions stay in `quest/hud/` |
| HUD | Ammo modifier textures in `font/hud/ammo_mods/`; damage overlay in `font/hud/`; item GUI textures in `item/gui/` |

Bow models, arrows, ritual boxes, and quest mechanisms retain their existing `quest/bows/` subfolders. The Vivecraft overlay uses those same bow item IDs. The intro video font is `font/intro_cutscene/video.json`, referenced as `zbk_der_eisendrache:intro_cutscene/video`; its frames live in `textures/font/intro_cutscene/video/`. The vanilla inventory override retains its required Minecraft path.

The item atlas in `assets/minecraft/atlases/items.json` registers `textures/quest/bows/`, including held-bow materials, volcanic shards, souls, skulls and the electric weather vane. Keep this atlas definition with the pack: textures outside Minecraft's default item directory need explicit registration even when their model paths and PNG files exist.

Each bow model directory keeps `idle.json` beside a `draw/` folder containing its numbered draw poses, including the `right_hand/` and Vivecraft variants. Quest HUD model and texture groups are `electric/`, `fire/`, `void/`, `wolf/`, `ragnarok/`, and `shared/`.

Audio files are grouped by action: `sounds/dragon/` contains `feeding/`, `fire/`, `idle/`, and `lifecycle/`; `sounds/tram/` contains `motor/`, `controls/`, and `announcements/`. Electric bow audio lives under `sounds/quest/bows/electric/`, grouped into `runes/`, `weather_vane/`, `fires/`, `ritual/`, `upgrades/`, and `storm/`. The sound catalog maps the existing event IDs to these files, so gameplay sound calls remain the same. Item definition IDs also remain unchanged by these model, texture, and audio groupings.

Install the matching datapack when updating these resource paths. Existing items with the previous fuse, Pack-a-Punch, tram, or rocket item IDs need to be recreated; rebuild placed displays through their owning systems and refresh resources with F3+T.

## License

The pack restores the original Der Eisendrache namespace assets and the map-specific assets previously stored under the shared `zombies` namespace. ZBK custom assets use the project license and media permission included here. Third-party notices are preserved in `LICENSES/`.

## Fire bow prison assets

The charged Fire bow uses the `zbk_der_eisendrache:quest/bows/fire/shard` item model and `textures/quest/bows/fire/volcanic.png`. One original ZBK shard is reused at eight scales/rotations around a captured enemy. The datapack controls emergence, hold and outward eruption through display transforms. Full-bright displays illuminate the whole shard; the orange fissures are colored texture detail rather than independently emissive material. These runtime assets contain no extracted BO3 geometry or textures.

## Wolf and Void bow effects

The charged Wolf bow uses `zbk_der_eisendrache:quest/bows/wolf/soul` for rising cyan humanoid spirits. The Void bow uses `zbk_der_eisendrache:quest/bows/void/seeker` for autonomous skull displays. Their original cuboid models and PNG textures live under the matching `quest/bows/wolf/` and `quest/bows/void/` paths in `models/` and `textures/`. The datapack owns motion, lifetime and full-bright display settings; particles supply trails and the charged Void column. These are runtime assets, with no Blockbench authoring projects or extracted BO3 media.

## Fire quest clock

`zbk_der_eisendrache:quest/bows/fire/clock` is the 2.5-block clock display revealed by the Fire-arrow wall step. Its original shallow model geometry forms a stained-glass ring, Roman numerals, a bronze rim and an exposed offset six-spoke mechanism. It uses the original `quest/bows/fire/clock_materials` palette texture. `quest/bows/fire/shoot_symbol` supplies the painted red target on the sealed wall; both models use the existing quest/bows item-atlas registration. The matching datapack owns placement, wall breaking and arrow motion. Refresh resources with F3+T after installing it.

## Fire rocket-test models

`quest/bows/fire/rocket_rock` is a two-block stone slab with a recessed circle in its upper half. `rocket_rock_hot` supplies only the molten inset, displayed separately at full brightness during the shooting window. The slab retains world lighting and has no outline. Rounded, chipped shoulders soften the silhouette; the inset geometry compensates for display scaling to remain circular. Its body and rim share a single dark polished-blackstone texture at block-scale detail with continuous planar UVs, avoiding repeated miniature tiles on each geometry cell. The recessed circle uses dark-orange terracotta; an offset matching inset lights up during the shot window without overlapping the idle surface. `quest/bows/fire/castle_fireball` combines an orange stained-glass outer shell with an animated lava core. Only exterior voxel faces are emitted, avoiding stacked internal glass surfaces. These original native geometries use vanilla block materials; the lava is cosmetic and never places fluid blocks.

The recessed orange circle and its stone rim are scaled down by 25 percent around the same center. The rounded outer silhouette, lean and upper-circle shot targeting are unchanged.

## Airborne circle fills

`quest/bows/fire/circle_fill/` contains native models for the empty portions of air, slab and stair cells. They use the original generated `quest/bows/fire/circle_ember.png` orange-amber material with continuous UVs and no internal faces, reducing the tiled appearance. Upper fill surfaces are recessed 0.1 blocks below the stone rim. The datapack selects the matching model without replacing any terrain.

The ember material uses nine generated motion frames in a native texture atlas. Its `.png.mcmeta` interpolates a four-second forward/reverse loop for soft flowing fire without a hard last-to-first jump. It animates entirely on the client, with no extra entities or datapack tick work. F3+T refreshes the animation.

Fill models select mirrored UV variants from world X/Z parity. Adjacent blocks sample the same texture edge throughout the animation, preventing brightness borders between independently drawn gap pieces. Shape, inset depth and hitboxes are unchanged.

Completed soul rings turn dark burnt orange as soon as their tenth soul is credited. The same animated fill and seamless UVs remain; a custom-model-data color tint distinguishes completed rings from the bright orange rings still collecting. The tint reconstructs from saved soul counts after chunk loading and clears on reset.

## Fire fireplace symbols

`quest/bows/fire/fireplace/symbol_1` through `symbol_3` are original thin native rune silhouettes: arrow over two triangles, flared cross, and three arrow rows. A custom-model-data tint presents stone fireplace signs and one orange selected clock sign. They use vanilla stone with continuous UVs across the rune strokes; no new bitmap texture is required.

On clock interaction, the separate six-spoke wheel spins twice over two seconds and slows to a stop before revealing the selected symbol. The stained-glass frame remains still. The clock cue uses a bright orange material at full display brightness, without an outline; fireplace symbols remain natural stone. Reset cancels the spin and hides the cue.
