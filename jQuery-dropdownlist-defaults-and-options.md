The jQuery-dropdownlist is created with ease of use in mind. Almost all options can be configured using data-attributes. However, sometimes there is a need to override the options explicitly or influence the default behaviour. This is possible both by changing the default options, and by explicitly passing the options when first creating the dropdownlist.

All defaults and options are defined as functions to make them as flexible as possible.

```
<div id="example-dropdown" class="multiselect">
    <div>Choice number 1</div>
    <div>Option 1a</div>
    <div>Second choice</div>
    <div>Final option</div>
</div>

<script type="text/javascript">
    // Override the default to look at the class instead of the data-attribute
    $.fn.dropdownlist.defaults.isMultiselect = function() {
        return $(element).hasClass('multiselect');
    }
    
    // For this specific dropdownlist, simply create a single-select dropdownlist
    $('#example-dropdown').dropdownlist({
        isMultiselect: function(element) {
            return false;
        }
    });
</script>
```