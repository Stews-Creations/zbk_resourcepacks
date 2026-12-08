# Zombies Build Kit Vivecraft Overlay

This optional resource pack supplies Vivecraft-specific held-item transforms for shared Zombies Build Kit weapon models. It depends on the base resource pack and matching datapack.

The overlay overrides the base pack item models in the `zbk:` asset namespace.

## Installation

Download this optional overlay from the [resource pack release](https://github.com/Stews-Creations/zbk_resourcepacks/releases/latest) and enable it above `Zombies Build Kit Base`. Map authors can include map-specific Vivecraft assets in their world bundles. Refresh resources with F3+T after changing files.

This overlay contains shared weapon overrides only. The map-specific bow transforms are owned by the DE Vivecraft overlay. Source metadata displays `0.0.0-dev`; packaging stamps the release version into the description, `zbk.version`, and a generated `VERSION` file. Minecraft Java 26.3 uses resource format 97.1. Vivecraft compatibility and controller alignment require testing with a matching client build.

## Supported guns

Gun models cover the BO3 arsenal, Ray Gun, and Death Machine. Retired generic gun item definitions, models, and textures are not included. Shared audio required by supported weapons remains in the base pack.

Held-gun overrides mirror the base pack's `assets/zbk/models/item/guns/<type>/` folders. Ray Gun lives in `wonder_weapons/`; Death Machine lives in `special/` and inherits base pack's shared geometry. Item definitions mirror the base pack's categorized IDs under `assets/zbk/items/guns/`. See the [base pack model layout](../zombies_build_kit/README.md#model-organization) when adding or overriding a model.
