To enable selecting rows in the data grid, you can use the `data-select` attribute on the element that will be transformed into a data grid. Additionally, to enable multiselect, use the `data-multiselect` attribute. Please note that for multiselect, both options must be provided.

```
<div id="example-table" data-select="true" data-multiselect="true"></div>

<script type="text/javascript">
    $('#example-table').dropdownlist({
        columns: [
            { data: 'firstName' },
            { data: 'lastName' }
        ]
    });
</script>
```

If multiselect is enabled, the following operations are enabled automatically:

* CTRL+clicking to select or deselect a single item
* Clicking a first item and then SHIFT+clicking a second to select a range
* Mouse drag to select a range
* SHIFT and mouse drag can be combined with CTRL to select multiple ranges