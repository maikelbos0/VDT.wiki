The jQuery-dropdownlist provides a number of events that you can subscribe to with the jQuery syntax.

```
<script type="text/javascript">
    $('#example-dropdown').dropdownlist().on('dropdownlist.selectedItemsChanged', function (event) {
        $(this).dropdownlist(function (d) {
            console.log(d.fieldName + ": " + d.getSelectedValues());
        });
    })
</script>
```

## Events

* `dropdownlist.selectedItemsChanged` fires whenever a user took action to change the selection in the dropdownlist; it provides an array of selected items in its second parameter
* `dropdownlist.shown` fires whenever a dropdownlist is opened either programmatically or via user interaction
* `dropdownlist.hidden` fires whenever a dropdownlist is closed either programmatically or via user interaction
