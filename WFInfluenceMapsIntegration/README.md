# WFInfluenceMapsIntegration

WFInfluenceMapsIntegration lets Wise Feline Utility AI score actions and choose destinations
using Wise Feline Influence Maps.

## Downloads

The WFInfluenceMapsIntegration 3.6.0 binaries require Wise Feline Utility AI 3.6.0
(Ultimate or Lite) and Wise Feline Influence Maps 3.6.0.
Choose the ZIP for your Utility AI edition and exact Unreal Engine version. The Win64 builds
include Editor, Development and Shipping build products and work in Blueprint-only projects.
Compile the source against the matching dependencies for other target platforms.

| Unreal Engine | Ultimate (Win64) | Lite (Win64) |
| --- | --- | --- |
| UE 5.9 | [wfimapint59360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfimapint59360.zip) | [wfimapintlite59360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfimapintlite59360.zip) |
| UE 5.8 | [wfimapint58360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfimapint58360.zip) | [wfimapintlite58360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfimapintlite58360.zip) |
| UE 5.7 | [wfimapint57360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfimapint57360.zip) | [wfimapintlite57360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfimapintlite57360.zip) |
| UE 5.6 | [wfimapint56360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfimapint56360.zip) | [wfimapintlite56360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfimapintlite56360.zip) |

Create a `Plugins/WFInfluenceMapsIntegration` folder under your project and extract the ZIP
contents directly into it. The descriptor should be at
`Plugins/WFInfluenceMapsIntegration/WFInfluenceMapsIntegration.uplugin`. Enable WF Influence
Maps Integration in the Unreal Plugins window and restart the editor.

## What's included

- **Move to Influence Map Value** (action) - selects a destination from an influence map,
  then follows a complete NavMesh path.
- **Influence Map** (consideration) - searches a Wise Feline Influence Map for a value (centered on the controlled actor or a blackboard location) and writes the result to a blackboard key.

The `SearchMode` setting controls which cell is selected. `FirstMatch` keeps the previous behavior and is
the default. `HighestValue` and `LowestValue` find the area's best value, choosing the cell nearest
the search center when several cells share it. The selected value must still meet `SearchCondition`
and `SearchValue`; if it does not, the consideration returns 0. These modes also work with interest
and self templates.

Since Influence Maps 3.2.0, the consideration has written the cell center to the blackboard. Remove any
half-cell offset you previously added to that result yourself.

## Move to an influence-map result

Add `WFMoveToInfluenceMapValueAction` to a behavior when an agent should move to a location
chosen from an influence map. For example, set `MapName` to `Danger`, `SearchMode` to
`LowestValue`, `SearchCondition` to `LessOrEqual`, and `SearchValue` to `0.2`. With
`SearchRadius` set to `10`, the action searches a square extending ten cells from the agent
in each direction. It chooses the lowest cell in that area and only proceeds if its value
is at most 0.2. Equal extrema use the map's closest-to-center tie breaking.

By default the action selects once when activated and keeps that destination until the move ends.
Changing map values during movement does not restart the request. You can use a Vector
blackboard key as the search center, and enable interest/self templates to modify the
values used by the search.

Enable `bReplanWhileMoving` to reconsider a Highest or Lowest destination on a timer.
Replanning rescans the current and candidate cells using the same field. It keeps a valid
current request unless the candidate clears the score and displacement gates and a complete
path is available. An ineligible current cell is abandoned if no replacement works.
Leave replanning off for First Match.

Set `bRecordStableQueries` to inspect the recorded decision in the editor's Influence Map
Inspector. The record explains which cell the query chose. Check the action's movement
result separately to see whether the agent reached that cell.

The chosen cell must project onto navigation without moving into a different cell, and the
controller must find a complete path. If the cell cannot be reached, the action finishes.
Give the behavior a fallback action for this case.
`bHasDestination` means projection succeeded, while `bMoveSucceeded` reports successful arrival.
Both reset at the next activation. `AcceptanceRadius` and `bIncludeAgentRadius` control how
close path following must get, so arrival can stop short of the exact cell center.

Influence values choose the destination. Movement uses ordinary NavMesh path costs, so a path
to a low-danger cell can still cross dangerous cells. A sample that promises safe routes needs
an additional routing strategy and must check the path itself.

## 3.6.0

- Version aligned with Utility AI and Influence Maps 3.6.0. The action and consideration API is unchanged.

## 3.5.0

- Opt into replanning on the influence-map move action to change goals when the score and
  displacement gates pass and a complete replacement path is available. One-shot moves are
  still the default. Use Record Stable Queries to inspect a replan in the Influence Map Inspector.
- `WFInfluenceMapConsideration` and `WFMoveToInfluenceMapValueAction` moved from
  `WFIntegrations` to `WFInfluenceMapsIntegration`. Install and enable this plugin before
  opening assets that use either class. The plugin includes Core Redirects for existing
  Blueprint and asset references. Keep the updated `WFIntegrations` enabled if those assets
  also use Smart Objects or GAS integrations.
- In a C++ project, add `WFInfluenceMapsIntegration` to the module dependencies in the
  relevant `.Build.cs`. If the caller is a plugin, declare the dependency in its
  `.uplugin` too. The public header names for both classes stay the same.
