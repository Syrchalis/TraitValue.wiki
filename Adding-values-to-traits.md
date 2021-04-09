### Patch
To add a value to a trait simply create an XML patch like this:
```xml
<?xml version="1.0" encoding="utf-8" ?>
<Patch>

  <Operation Class="PatchOperationFindMod">
    <mods>
      <li>[SYR] Trait Value</li> <!-- Checks for this mod, if not active there is no reason to add values -->
    </mods>
    <match Class="PatchOperationSequence">
      <operations>
        <li Class="PatchOperationAddModExtension">
          <xpath>*/TraitDef[defName = "Nudist"]</xpath>
          <value>
            <li Class="SyrTraitValue.TraitValueExtension">
              <traitValues>
                <li>-20</li>
              </traitValues>
            </li>
          </value>
        </li>

        <li Class="PatchOperationAddModExtension">
          <xpath>*/TraitDef[defName = "Beauty"]</xpath>
          <value>
            <li Class="SyrTraitValue.TraitValueExtension">
              <traitValues>
                <li>-2, -30</li>
                <li>-1, -20</li>
                <li>1, 20</li>
                <li>2, 30</li>
              </traitValues>
            </li>
          </value>
        </li>
      </operations>
    </match>
  </Operation>

</Patch>
```
You need to create a list entry for each degree a trait has. If your trait has only one degree data, you can write `<li>0, 10</li>`
as the degree will be zero, or you can completely leave out the zero and just write the value you want to give the trait like this: `<li>10</li>`.

If your trait has several degrees you need to specify the degree with the value, otherwise it will not work. For guidance, look at the example above, "Nudist" is a trait with just one degree, Beauty has four degrees, none of which have the index 0.

### Values
I used values between -30 and 30 to describe the vanilla traits. These values fit my mod "Individuality" as well. If you have traits that are better or worse than vanilla traits, feel free to use values outside this range. 

If you want a general guideline:
* -30 = terrible trait, huge impact/inconvenience on pawn efficiency
* -20 = bad trait, notable impact/inconvenience
* -10 = inconvenient trait or situational trait that tends to be bad
* 0 = neutral/situation traits
* +10 = convenient trait, minor impact/convenience - or situational trait that tends to be good
* +20 = good trait, notable impact/convenience
* +30 = amazing trait, huge impact/convenience


### New degrees
If you simply expand on existing traits by adding degrees to them (for example, Individuality adds a degree +2 to "ShootingAccuracy", which only has -1 (TriggerHappy) and +1 (CarefulShooter)) you can do this as follows:
```xml
  <Operation Class="PatchOperationFindMod">
    <mods>
      <li>[SYR] Trait Value</li>
    </mods>
    <match Class="PatchOperationSequence">
      <operations>
        <li Class="PatchOperationAdd">
          <xpath>*/TraitDef[defName = "ShootingAccuracy"]/modExtensions/li[@Class="SyrTraitValue.TraitValueExtension"]/traitValues</xpath>
          <value>
            <li>2, 30</li>
          </value>
        </li>
      </operations>
    </match>
  </Operation>
```
The xpath explained: It looks for the TraitDef `ShootingAccuracy`, node `modExtension`, with attribute `SyrTraitValue.TraitValueExtension`. This brings us into the correct modExtension. From there we navigate into the list of values with `/traitValues` and simply add a list item `<li>2, 30</li>`.

Note: If you add a degree to a trait for which you are not 100% sure it'll have the modExtension, you possibly need to create a `PatchOperationConditional` which adds either the value for the degree, or if the modExtension isn't there the entire modExtension.