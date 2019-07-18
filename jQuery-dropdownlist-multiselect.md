By default, jQuery-dropdownlist creates a single-select dropdownlist with hidden input fields. If the `data-multiselect` attribute is present and is not set to false, a multiselect dropdownlist will be created. This will generate visible checkboxes that signify whether or not an element is selected. The checkboxes can be hidden without hindering functionality.

```
<div id="example-dropdown" data-multiselect="true">
    <div>Choice number 1</div>
    <div>Option 1a</div>
    <div>Second choice</div>
    <div>Final option</div>
</div>

<script type="text/javascript">
    $('#example-dropdown').dropdownlist();
</script>
```