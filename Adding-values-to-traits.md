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
                <li>-2, -50</li>
                <li>-1, -20</li>
                <li>1, 20</li>
                <li>2, 50</li>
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