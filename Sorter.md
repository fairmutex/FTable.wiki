Sorter is a three state system, defaults as neutral, ascending and descending. and rotates on each click.

```
<ft-fsorter
  *ngIf='column.type' 
  [icons]='sortIcons' 
  (order)='sortOrder(column.name,$event)'>
</ft-fsorter>
```

