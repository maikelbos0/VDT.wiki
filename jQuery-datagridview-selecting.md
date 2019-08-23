To enable selecting rows in the data grid, you can use the `data-select` attribute on the element that will be transformed into a data grid. Additionally, to enable multiselect, use the `data-multiselect` attribute. Please note that for multiselect, both options must be provided.

```
<div id="example-table" data-select="true" data-multiselect="true"></div>

<script type="text/javascript">
    $('#example-table').datagridview({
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

When the selection changes, a `datagridview.selectionChanged` event is triggered. This event provides an array with the selected data in the second parameter.

```
<script type="text/javascript">
    $('#example-table').on('datagridview.selectionChanged', function (event, data) {
        // Perform actions based on the data here
    });
</script>
```
When both moving and resizing columns are available, it is recommended to use the same event handler for both events. They have the same signature and normally both would require you to perform the same action with the new column definitions.