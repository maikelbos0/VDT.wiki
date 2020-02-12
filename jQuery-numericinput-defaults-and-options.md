The jQuery-numericinput is created with ease of use in mind. Almost all options can be configured using data-attributes. However, sometimes there is a need to override the options explicitly or influence the default behaviour. This is inherently true for the behaviour the input displays when an error occurs, which can only be defined as a function. This is possible both by changing the default options, and by explicitly passing the options when first creating the numericinput.

All defaults and options are defined as functions to make them as flexible as possible.

```
<div id="example-input">
</div>

<script type="text/javascript">
    // Override the default to look at a different data-attribute
    $.fn.numericinput.defaults.getDecimalSeparator = function() {
        return $(element).data('decimal-symbol');
    }
    
    // For this specific numeric input, explicitly set the localization
    $('#example-input').numericinput({
        getDecimalDigits: function(element) {
            return 4;
        }
    });
</script>
```