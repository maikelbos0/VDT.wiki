Paging elements are created on the bottom of your grid based on the meta data supplied when creating the data grid, or when last populating it. When the user changes the page by using these elements, a `datagridview.paged` event is triggered on the element that was turned into a data grid view. This event provides a copy of the meta data as a second parameter of the handler. This copy is updated to reflect the new page and page size and is normally passed back to the populate function to show the user the sort operation has succeeded.

Please note that the `page` property of the meta data object is 0-based, but in the user interface this is always corrected to be 1-based.

```
<div id="example-table"></div>

<script type="text/javascript">
    $('#example-table').datagridview({
        columns: [
            { data: 'firstName' },
            { data: 'lastName' }
        ]
    });

    $('#example-table').on('datagridview.paged', function (event, metaData) {
        // Get your new data here, based on the provided meta data and any other parameters
        // Normally populating might happen in the success-callback of an AJAX-function
        let data = [];

        $(this).datagridview(function () {
            this.populate(metaData, data);
        });
    });
</script>
```

When both sorting and paging are available, it is recommended to use the same event handler for both events. They have the same signature and normally both would refresh your data and meta data.

By default, a number of paging plugins is available for your data grid:
* `displayBasic` is a basic text that shows the current page and total pages; it provides no paging functionality
* `displayFull` is a text that shows the current page and total pages with current items and total items; it provides no paging functionality
* `prevNext` is a pager that has buttons for first, previous, next and last page, as well as numbered buttons for the 5 previous and next pages if applicable; any of these buttons can be hidden by css if desired
* `pageInput` is a text input field with button to input a page number
* `pageSizeInput` is a text input field with button to input a new page size; this only changes the page size in the meta data

Of these plugins, the following are enabled by default in this order:
* `prevNext`
* `pageInput`
* `pageSizeInput`
* `displayFull`

Should you want to set these up differently or remove them altogether, please see [defaults and options](jQuery-datagridview-defaults-and-options). Should you want to create your own, you can create your own function as below and pass it to the `getFooterPlugins` option. Below function is an implementation of the `pageInput` plugin but translated in Dutch.

The paging event is initiated by calling the `initiatePaging` function with the parameters `page` and `pageSize`. In the below example this happens when clicking the button. Please note that the `page` parameter is 0-based. In the user interface this is normally corrected to be 1-based.

```
function myPager (footerElement, metaData, datagridview) {
    let page = $('<input>', { type: 'text' })
        .addClass('datagridview-paging-page')
        .val(metaData.page + 1);
    let label = $('<span>')
        .addClass('datagridview-paging-page-label')
        .text('Pagina: ')
    let go = $('<button>')
        .addClass('datagridview-paging-go')
        .text('Gaan')
        .click(function () {
            datagridview.initiatePaging(page.val() - 1, metaData.rowsPerPage);
        });

    $(footerElement).append(label, page, go);
}
```