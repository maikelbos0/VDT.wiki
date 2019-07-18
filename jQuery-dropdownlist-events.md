The jQuery-dropdownlist currently provides only a single event that you can subscribe to via jQuery: `dropdownlist.selectedItemsChanged`. This event fires whenever a user took action to change the selection in the dropdownlist.

```
<script type="text/javascript">
    $('#example-dropdown').dropdownlist();
    $('#example-dropdown').on('dropdownlist.selectedItemsChanged', function (event) {
        $(this).dropdownlist(function (d) {
            console.log(d.fieldName + ": " + d.getSelectedValues());
        });
    })
</script>
```