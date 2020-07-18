It is possible to supply your own text for the various text elements that the datagridview uses, by overriding defaults or options in `resources`. All resource texts are the result of functions that take parameters for all useful interpolation arguments. For more information about how to work with these settings, see [defaults and options](jQuery-datagridview-defaults-and-options).
```
<div id="example-table" class="select multiselect">
</div>

<script type="text/javascript">
    // Override the default paging 'Go' text
    $.fn.datagridview.defaults.resources.getGoText = function(datagridview) {
        return 'Navigate';
    }
</script>
```

## Resources

