Include the following script files and optionally the style sheet in your page(s). If you have installed the NuGet package you should find the script files in the Scripts folder and the style sheet in the Content folder.

```
<link rel="stylesheet" href="Content/jquery-datagridview.min.css" />
<script type="text/javascript" src="Scripts/jquery-3.3.1.min.js"></script>
<script type="text/javascript" src="Scripts/jquery-datagridview.min.js"></script>
```

The plugin creates an in-place grid view on any element of your choosing by calling the `datagridview` function on the  jQuery object. It supports creating multiple gridviews at the same time for a jQuery object containing more than one element.

```
<div id="example-table"></div>

<script type="text/javascript">
    $('#example-table').dropdownlist({
        columns: [
            { data: 'firstName' },
            { data: 'lastName' }
        ]
    });
</script>
```

Please note that creating the grid view is a separate step from populating it. After creating it you need to call the `populate` function in a callback. This callback can also be passed as the second parameter when creating a dropdownlist; see [Manipulating the datagridview after creating](jQuery-datagridview-manipulating-the-datagridview-after-creating) for more information.

```
<script type="text/javascript">
    $('#example-table-1').dropdownlist(function () {
        this.populate([
            { data: 'firstName' },
            { data: 'lastName' }
        ]);
    });
</script>
```
