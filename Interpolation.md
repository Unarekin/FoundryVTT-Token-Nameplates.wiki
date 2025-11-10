String interpolation is a method of substituting values in a string using placeholders.  When evaluating the content of a nameplate, text within curly braces (`{` and `}`) will be replaced with the value of a property on the token by that name.

The actual properties available will depend on the game system and the type of the Actor in question.  Most likely, the properties you're looking for will start with `system` as those are the ones actually defined by the game system.

For instance, the data for a token using the [Simple Worldbuilding](https://foundryvtt.com/packages/worldbuilding) system looks something like:

```json
{
    "name": "New Actor",
    "tooltip": "",
    "system.biography": "",
    "system.health.value": 10,
    "system.health.min": 0,
    "system.health.max": 10,
    "system.power.value": 5,
    "system.power.min": 0,
    "system.power.max": 5,
    "system.attributes": {},
    "system.groups": {}
}
```

To create a nameplate that shows the actor's current and maximum health, we can set its value to `{system.health.value} / {system.health.max}`

<img width="622" height="373" alt="image" src="https://github.com/user-attachments/assets/417f5737-ee42-4c5d-a1a4-54b32ddc9939" />

## Updating Interpolated Values
Should happen automatically.  When the token or its associated actor is changed, nameplates will refresh their value.

## Finding Interpolation Key
The actual key to be used when interpolating (ie `system.health.value`) varies from game system to game system.  When typing in the value field for a nameplate, it will give autocomplete suggestions based on what data the module can find on the token or actor schema.

<img width="596" height="258" alt="image" src="https://github.com/user-attachments/assets/a980b1d1-e96e-4823-9ac3-6b9f4083ec19" />

There are a few other methods you can use to find the actual key to use, but they require some level of familiarity with the browser console.  The easiest is probably to inspect the actor sheet and look at the name of the input element used to edit the value in question.

<img width="544" height="184" alt="image" src="https://github.com/user-attachments/assets/e02f706f-0a19-4758-b937-f838d6fca54e" />


## The Tooltip Property
There's a property included in the interpolation data, `tooltip`.  This is the text of the bit above a token that shows its elevation.  Its value is *not* the actual elevation, but the actual display string.  ie `+5 ft`

<img width="210" height="147" alt="image" src="https://github.com/user-attachments/assets/b3ece989-0c94-403c-978d-ba49bfd2d283" />
