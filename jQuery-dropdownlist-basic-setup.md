Include the following script files and optionally the style sheet in your page(s). If you have installed the NuGet package you should find the script files in the Scripts folder and the style sheet in the Content folder.

```
<link rel="stylesheet" href="Content/jquery-dropdownlist.min.css" />
<script type="text/javascript" src="Scripts/jquery-3.3.1.min.js"></script>
<script type="text/javascript" src="Scripts/jquery-dropdownlist.min.js"></script>
```

The plugin can be used to transform any element with children into a dropdown simply by calling the `dropdownlist` function on the jQuery object. It supports creating multiple dropdowns at the same time for a jQuery object containing more than one element.

```
<div id="example-dropdown">
    <div>Choice number 1</div>
    <div>Option 1a</div>
    <div>Second choice</div>
    <div>Final option</div>
</div>

<script type="text/javascript">
    $('#example-dropdown').dropdownlist();
</script>
```

