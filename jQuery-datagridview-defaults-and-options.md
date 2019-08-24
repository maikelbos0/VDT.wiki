The jQuery-datagridview is created with ease of use in mind. Almost all options can be configured using data-attributes. However, sometimes there is a need to override the options explicitly or influence the default behaviour. This is possible both by changing the default options, and by explicitly passing the options when first creating the datagridview.

All defaults and options are defined as functions to make them as flexible as possible.

```
<div id="example-table" class="select multiselect">
</div>

<script type="text/javascript">
    // Override the default to look at the class instead of the data-attribute
    $.fn.datagridview.defaults.allowSelect = function() {
        return $(element).hasClass('select');
    }

    $.fn.datagridview.defaults.isMultiselect = function() {
        return $(element).hasClass('multiselect');
    }
    
    // For this specific datagridview, simply create a single-select grid even though it has the `multiselect` class
    $('#example-table').datagridview({
        isMultiselect: function(element) {
            return false;
        }
    });
</script>
```

##Options

Below are all options that you can provide your own implementation of.

* `getMetaData` should return the initial meta data to use for the grid; it should return a `DataGridViewMetaData` object
* `getFooterPlugins` should return the plugin functions to use for building the footer; see [footer plugins](jQuery-datagridview-footer-plugins) for more information
* `allowColumnResize` should return true for resizable columns in your grid
* `allowColumnMove` should return true for grids that allow their columns to be switched around
* `allowSelect` should return true for grids that allow a user to select rows
* `isMultiselect` should return true for multiple selection; this only works if `allowSelect` returns true for a grid
* `getContentContainerAttributes`
* `getHeaderAttributes`
* `getSortToggleAttributes`
* `getHeaderCellAttributes`
* `getHeaderDragAttributes`
* `getHeaderMoveIndicatorAttributes`
* `getHeaderMoveTitleAttributes`
* `getBodyAttributes`
* `getRowAttributes`
* `getCellAttributes`
* `getFooterAttributes`
* `getFooterElementAttributes`
* `getStyleAttributes`