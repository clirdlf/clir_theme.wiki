For a general template for a two-column accordion, use this:

```
<div class="row">
<div class="col-md-6">
<h3>Heading for the Dropdown</h3>
[ms_divider style="normal" align="left"  width="30%"  margin_top="30" margin_bottom="30" border_size="1" border_color="#f2f2f2" icon="" class="" id=""][/ms_divider]
    [ms_accordion style="simple" type="1" class="" id=""]
        [ms_accordion style="simple" type="1" class="" id=""]
            [ms_accordion_item title="The label on the dropdown" icon="fa-picture-o" status="close"]
                The content for the anser
            [/ms_accordion_item]
        [/ms_accordion]
    [/ms_accordion]
</div>
<div class="col-md-6">
<h3>Heading for the Dropdown</h3>
[ms_divider style="normal" align="left"  width="30%"  margin_top="30" margin_bottom="30" border_size="1" border_color="#f2f2f2" icon="" class="" id=""][/ms_divider]
    [ms_accordion style="simple" type="1" class="" id=""]
        [ms_accordion style="simple" type="1" class="" id=""]
            [ms_accordion_item title="The label on the dropdown" icon="fa-picture-o" status="close"]
                The content for the anser
            [/ms_accordion_item]
        [/ms_accordion]
    [/ms_accordion]
</div>
</div>
```