# Wise Feline integrations

This repository contains two free plugins for Wise Feline Utility AI. Use WFIntegrations
for Smart Objects and the Gameplay Ability System (GAS). Add WFInfluenceMapsIntegration
when your actions need to read a map or move to a location it selects. You can install
either plugin on its own or use both in the same project.

Both plugins require [Wise Feline Utility AI Ultimate](https://www.fab.com/listings/94f4a41c-6235-4fd7-ab47-321b49562994)
or [Wise Feline Utility AI Lite](https://www.fab.com/listings/4d4e95e3-4693-4e30-96e8-d0a25c6098e6).
The influence-map plugin also requires [Wise Feline Influence Maps](https://www.fab.com/listings/de2fe0f1-e173-4646-b8c4-ebe724c41326).

## Downloads

The 3.6.0 integration binaries are built against version 3.6.0 of the Fab dependencies.
Choose the ZIP for your Utility AI edition and exact Unreal Engine version. The Win64
builds include Editor, Development and Shipping build products and work in Blueprint-only
projects. Compile the source against the matching dependencies for other target platforms.
For projects using the 3.5.0 Fab plugins, use the [3.5.0 downloads](https://github.com/nooparmygames/WFIntegrations/blob/73adc44c7f937738c4c5c72e9b4c5e9a05916246/README.md#downloads).

### WFIntegrations (Smart Objects and GAS)

| Unreal Engine | Ultimate (Win64) | Lite (Win64) |
| --- | --- | --- |
| UE 5.9 | [wfint59360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfint59360.zip) | [wfintlite59360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfintlite59360.zip) |
| UE 5.8 | [wfint58360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfint58360.zip) | [wfintlite58360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfintlite58360.zip) |
| UE 5.7 | [wfint57360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfint57360.zip) | [wfintlite57360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfintlite57360.zip) |
| UE 5.6 | [wfint56360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfint56360.zip) | [wfintlite56360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfintlite56360.zip) |

### WFInfluenceMapsIntegration (Influence Maps)

| Unreal Engine | Ultimate (Win64) | Lite (Win64) |
| --- | --- | --- |
| UE 5.9 | [wfimapint59360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfimapint59360.zip) | [wfimapintlite59360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfimapintlite59360.zip) |
| UE 5.8 | [wfimapint58360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfimapint58360.zip) | [wfimapintlite58360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfimapintlite58360.zip) |
| UE 5.7 | [wfimapint57360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfimapint57360.zip) | [wfimapintlite57360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfimapintlite57360.zip) |
| UE 5.6 | [wfimapint56360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfimapint56360.zip) | [wfimapintlite56360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfimapintlite56360.zip) |

## Install

1. Install and enable your edition of Wise Feline Utility AI. Enable Wise Feline Influence
   Maps as well if you plan to use WFInfluenceMapsIntegration.
2. For each ZIP you downloaded, create the matching folder under your project's
   `Plugins` directory (`WFIntegrations` or `WFInfluenceMapsIntegration`). Extract the
   ZIP contents directly into that folder. The descriptor should be at
   `Plugins/WFIntegrations/WFIntegrations.uplugin` or
   `Plugins/WFInfluenceMapsIntegration/WFInfluenceMapsIntegration.uplugin`, respectively.
3. Enable WF Integrations, WF Influence Maps Integration, or both in the Unreal Plugins window
   and restart the editor. WF Integrations also enables the Smart Objects, Gameplay Abilities
   and Gameplay Behavior Smart Objects engine plugins.

To build from source, copy the corresponding plugin folders from this repository into
your project's `Plugins` folder and build the project with its matching Fab dependencies.

## Upgrade from the combined plugin

Replace the whole `Plugins/WFIntegrations` folder with
the new copy if you use its Smart Object or GAS classes. If you only use the influence-map
classes, disable WF Integrations in your project and remove the old `WFIntegrations` folder.
Install and enable `WFInfluenceMapsIntegration` before opening any assets that use
`WFInfluenceMapConsideration` or `WFMoveToInfluenceMapValueAction`. Its Core Redirects
resolve the old asset references. In C++ projects, add `WFInfluenceMapsIntegration` to the
module dependencies for code that uses either class.

- [WFIntegrations class list and release notes](WFIntegrations/README.md)
- [WFInfluenceMapsIntegration setup example and release notes](WFInfluenceMapsIntegration/README.md)
- [Wise Feline integrations guide](https://www.nooparmygames.com/WF-UtilityAI-Unreal/articles/integrations.html)
- [Built-in Utility AI actions and considerations](https://www.nooparmygames.com/WF-UtilityAI-Unreal/articles/builtins.html)
