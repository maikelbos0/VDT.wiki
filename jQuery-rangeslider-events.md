The jQuery-dropdownlist provides events that you can subscribe to with the jQuery syntax.

```
<script type="text/javascript">
    $('#example-slider').rangeslider().on('rangeslider.valueChanged', function (event, value) {
        console.log("New value: " + value);
    })
</script>
```

## Events

* `rangeslider.valueChanged` fires whenever the value in a rangeslider changes; it provides the new value in its second parameter