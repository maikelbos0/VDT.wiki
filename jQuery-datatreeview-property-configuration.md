The treeview nodes that the datatreeview creates are based on an array of data nodes that can each optionally contain an array of child data nodes. By default, the plugin uses the following properties on the data node objects:

* `value` for the value for input checkboxes
* `selected` to determine the selected status of the checkboxes
* `text` for the label text
* `children` for possible child nodes