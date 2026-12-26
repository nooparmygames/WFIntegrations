# WFIntegrations

WFIntegrations adds Smart Object and Gameplay Ability System (GAS) actions and considerations
to Wise Feline Utility AI. For actions and considerations that read influence maps, install
`WFInfluenceMapsIntegration` from the [same GitHub repository](https://github.com/nooparmygames/WFIntegrations#downloads).

## Downloads

The WFIntegrations 3.6.0 binaries require Wise Feline Utility AI 3.6.0 (Ultimate or Lite).
Choose the ZIP for your Utility AI edition and exact Unreal Engine version. The Win64 builds
include Editor, Development and Shipping build products and work in Blueprint-only projects.
Compile the source against the matching dependencies for other target platforms.

| Unreal Engine | Ultimate (Win64) | Lite (Win64) |
| --- | --- | --- |
| UE 5.9 | [wfint59360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfint59360.zip) | [wfintlite59360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfintlite59360.zip) |
| UE 5.8 | [wfint58360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfint58360.zip) | [wfintlite58360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfintlite58360.zip) |
| UE 5.7 | [wfint57360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfint57360.zip) | [wfintlite57360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfintlite57360.zip) |
| UE 5.6 | [wfint56360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfint56360.zip) | [wfintlite56360.zip](https://downloads.nooparmygames.com/releases/3.6.0/integrations/wfintlite56360.zip) |

Create a `Plugins/WFIntegrations` folder under your project and extract the ZIP contents
directly into it. The descriptor should be at `Plugins/WFIntegrations/WFIntegrations.uplugin`.
Enable WF Integrations in the Unreal Plugins window and restart the editor. Unreal also
enables the Smart Objects, Gameplay Abilities and Gameplay Behavior Smart Objects engine plugins.

## What's included

### Gameplay Ability System (GAS)

- **Activate Ability** (action) - activates a Gameplay Ability by class on the controlled actor's AbilitySystemComponent, optionally staying active until the ability ends.
- **Can Activate Ability** (consideration) - scores 1 when a Gameplay Ability by class can currently be activated (granted, off cooldown, cost/tag checks pass), 0 otherwise. Pair with Activate Ability so the brain only picks it when ready.
- **Gameplay Attribute** (consideration) - scores a GAS attribute's current value, normalized to 0-1 either against a fixed max or against another attribute (e.g. Health / MaxHealth).
- **Gameplay Tag** (consideration) - scores 1 when the AbilitySystemComponent owns the configured gameplay tag(s), matching any or all of them, optionally inverted (e.g. gate on "not stunned").

### Smart Objects

- **Smart Object** (consideration) - read-only check for whether a usable Smart Object is available nearby; can score by distance and can write the found slot's location to a blackboard key for a MoveTo action.
- **Claim Smart Object** (action) - finds and reserves a Smart Object slot, storing the claim handle in a blackboard key.
- **Has Claimed Smart Object** (consideration) - scores 1 when the blackboard holds a valid Smart Object claim, so other Smart Object actions/considerations can gate on it.
- **Use Smart Object** (action) - the full reserve -> move -> occupy -> wait -> release lifecycle for a Smart Object, driven by the utility brain.
- **Use GameplayBehavior Smart Object** (action) - claims a slot and runs the engine's `UAITask_UseGameplayBehaviorSmartObject` so the pawn moves to the slot and actually performs the object's GameplayBehavior (animation, montage, etc.).
- **Release Smart Object** (action) - frees a held Smart Object claim.

The [Living Village guide](https://nooparmygames.com/WF-UtilityAI-Unreal/articles/living-village.html)
shows how villagers use WFIntegrations to claim and use Smart Objects.

## 3.6.0

- Version aligned with Utility AI 3.6.0. The Smart Object and GAS API is unchanged.

## 3.5.0

- The Smart Object and GAS module no longer needs Influence Maps. Install
  `WFInfluenceMapsIntegration` as well if your project uses either influence-map class
  from the earlier combined build.
- Replace the whole `WFIntegrations` folder when upgrading so the old source,
  configuration and binaries are cleared together.

## 1.1.0 (before the split)

- Smart Object searches now use the action's `ClaimPriority`. Set the same priority on
  `WFSmartObjectConsideration` so availability scoring matches the action. Higher priority
  can replace a lower-priority reservation, but cannot take an occupied slot.
- A displaced Smart Object claim clears its original blackboard publication. A plain-use
  action stops its move when its reservation is released, leaving the new owner's claim intact.
- Added `WFMoveToInfluenceMapValueAction` for stable movement to a matching, highest-value or
  lowest-value influence-map destination, with optional interest and self templates.
- Blackboard readers find the blackboard on the AIController as well as the pawn. They refresh
  after possession changes and can find a component created after BeginPlay.
- Influence-map considerations return zero when the actor or a required blackboard is missing.
- Smart Object use tracks its own movement request and claim publication. Interrupting it cleans
  up that work without stopping a replacement move or clearing a replacement blackboard claim.
- Successful movement starts Smart Object use even when path following stops within the pawn's
  acceptance radius. A released handle left in the blackboard no longer prevents a new claim.
- GAS actions and considerations refresh the controlled actor's ability system. An ability ending
  on the previous pawn no longer finishes the current pawn's action.
- Cancelling a GameplayBehavior Smart Object action stops the behavior on the pawn that started
  it and releases the slot, including when that pawn has already been unpossessed.

Abilities started by `WFActivateAbilityAction` keep their own lifetime when the action is
interrupted. The action removes its completion listener; it does not cancel the ability.
