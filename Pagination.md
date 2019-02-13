Pagination system to navigate the data

```
<ft-fpaginate 
   [itemsPerPage]="table.pageSizes[table.pageSizeIndex]" 
   [totalItems]="table.result?.totalRows"  
   [currentPage]="table.dataModifier.currentPage" 
   [totalItemsAfterFilters]='table.result?.totalRowsAfterModifications' 
   (PagingChange)="onPagingChange($event)">
</ft-fpaginate>
```