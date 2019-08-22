The data grid comes with a few footer plugins by default. Should you want to create your own, you can create your own function as below and pass it to the `getFooterPlugins` option. Below function is an implementation of the `pageInput` plugin but translated in Dutch.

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