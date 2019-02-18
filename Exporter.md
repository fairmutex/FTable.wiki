The exporter comes with several exporting methods
* Copy
* CSV
* JSON
* Excel XLSX
* Print
* PDF ( very basic )


Usage

```
  <ft-fexporter 
      [formats]="'Copy|CSV|JSON|Print|XLSX|PDF'" 
      [data]="table.result?.page">
  </ft-fexporter>
```

[formats] lets you select which export type you wish to have

[data] is normally the page being displayed 