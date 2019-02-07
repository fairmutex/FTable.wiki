A component that fires an event when page size is changed

```
<ft-fpager  
   [pageOptions]="table.pageSizes" 
   [selectedPageIndex]='table.pageSizeIndex' 
   (onPageOptionChange)="onPageOptionChange($event)">
</ft-fpager>
```