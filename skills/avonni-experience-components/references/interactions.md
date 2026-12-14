# Interactions

Some component properties are typed `interaction[]` in the MCP docs. They hold an **interaction configuration**: what happens when the user interacts with the component.

## Discover Interactions

1. Call `list_interactions` with `toolset: "experience"` to see the available interaction types.
2. Call `get_interaction_docs` with `toolset: "experience"` and the interaction name to get its properties. Never invent interaction types or properties.

## Shape

An interaction is an object: a `type` discriminator plus the properties documented for that type.

**Example:**

```json
{
    "type": "NavigationMixinNavigate",
    "navigationMixinNavigateType": "standard__recordPage",
    "navigationMixinNavigateRecordPageRecordId": "{{Record.Id}}",
    "navigationMixinNavigateRecordPageActionName": "view"
}
```

## Property Position in the Value and Formatting

-   Top-level attribute: the interaction object is serialized like any other complex attribute — a **compact JSON string** as the attribute value.
-   Nested inside another serialized blob: it is a **plain nested object**, not a re-encoded string.

## Open Flow Dialog and Open Flow Panel

A flow opened by Open Flow Dialog or Open Flow Panel must also be placed on a page of the same site, and the site published after that. Any page works, even one that users can't see or reach. Otherwise, the flow doesn't load on the published site, and the Avonni Flow Screen Components inside it fail (on LWR sites, with an `LWR3008` error).

-   This applies to every flow these interactions open, including those in next interactions such as `dialogFinishNextInteractions`.
-   Don't add the flow to a page yourself: the flow component isn't an Avonni component, so it is outside this skill's scope.
-   In the plan and in the summary, tell the user to add each of these flows to a page of the site, if it isn't on one already, then publish the site.
