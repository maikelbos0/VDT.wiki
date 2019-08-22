In a data grid view, there is only one required option: the columns to the grid. This option has to be an array of column definitions, with each column definition having at least the `data` property. The entire list of options available per column is:

* `data` is the name of the property of the data object that will be used to populate the cell
* `sortData` is the name of the property of the data object that will be used in the `DataGridViewMetaData` property `sortColumn` to indicate the column that your data source should sort on; if omitted will default to `data`

```
<div id="example-table"></div>

<script type="text/javascript">
    $('#example-table').dropdownlist({
        columns: [
            { data: 'invoiceNumber' },
            {
                data: 'amountString',
                sortData: 'amount',
                width: 25,
                visible: 'firstName',
                sortable: true
            }
        ]
    });
</script>
```