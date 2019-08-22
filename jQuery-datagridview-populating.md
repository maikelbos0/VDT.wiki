Once the grid is in place, you can populate it using the `populate` function inside the callback to the data grid. This function takes two arguments: `metaData` and `data`.

* `metaData` is of type DataGridViewMetaData; this type contains a normalized version of the parameters the grid needs to create sorting and paging
* `data` is an array of objects that have properties that match your column definitions; a row will be created for each object in the array

```
<div id="example-table"></div>

<script type="text/javascript">
    $('#example-table').dropdownlist({
        columns: [
            { data: 'firstName' },
            { data: 'lastName' }
        ]
    });
</script>
```