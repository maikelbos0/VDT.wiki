The jQuery-datatreeview is created with ease of use in mind. Almost all options can be configured using data-attributes. However, sometimes there is a need to override the options explicitly or influence the default behaviour. This is possible both by changing the default options, and by explicitly passing the options when first creating the datatreeview.

All defaults and options are defined as functions to make them as flexible as possible.

```
<div id="example-treeview">
</div>

<script type="text/javascript">
    // Override the default to look at the class instead of the data-attribute
    $.fn.datatreeview.defaults.hasFreehandSelection = function(element) {
        return $(element).hasClass('freehand-select');
    }
    
    // For this specific treeview, simply create a treeview with freehand-selection
    $('#example-tree').datatreeview({
        data: [
            { value: 1, text: 'Foo', selected: true },
            {
                value: 2,
                text: 'Bar',
                children: [
                    { value: '2a', text: 'Bar child', selected: true },
                    { value: '2b', text: 'Another'}
                ]
            },
            { value: 3, text: 'Baz' }
        ],
        hasFreehandSelection: function(element) {
            return true;
        }
    });
</script>
```

## Options

Below are all options that you can provide your own implementation of.
