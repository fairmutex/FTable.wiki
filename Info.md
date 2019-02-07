Numbers to better understand and keep track of the data displayed, filtered and total rows.
```
<ft-finfo 
   [itemsPerPage]="table.pageSizes[table.pageSizeIndex]" 
   [totalItems]="table.result?.totalRows" 
   [currentPage]="table.dataModifier.currentPage" 
   [totalItemsAfterFilters]='table.result?.totalRowsAfterModifications'>
</ft-finfo>
```