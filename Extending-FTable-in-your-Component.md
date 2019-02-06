The component in which the table is to be used must extend FTableComponent

`import { FTableComponent } from 'ftable';`

If the Data to be used is supplied from Front End inject FTableLocalService

`import { FTableLocalService } from 'ftable';`
```
constructor(_ftableService: FTableLocalService) {
        // Loading Data
        const d = data['default'] as any[]; 
        // Set Data in Service
        _ftableService.setLocalTableData(d);
        // Inject the Service to FTableComponent
        super(_ftableService);
...
```

If the Data to be used is supplied from Back End inject FTableAPIService

`import { FTableAPIService} from 'ftable';`

```
constructor(_ftableService: FTableAPIService) {
        // Set headers required
        let httpHeaders = new HttpHeaders({
            'content-Type': 'application/json; charset=utf-8',
            'Accept': 'application/json',
        });
        // set API URL and header data
        _ftableService.setAPIConfig('https://localhost:44333/api/v1/Sample/', httpHeaders);
        // Inject the Service to the parent component (FTableComponent)
        super(_ftableService);
...
```

FTableComponent exposes a property named `table` for type FTable this has to be initialized and populated to render the table as required.

`      this.table = new FTable();`

Set Paging Data 
Page sizes available for user
        this.table.pageSizes = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 20, 30, 40, 50, 60, 100, 150, 200];  

Starting Index
        this.table.pageSizeIndex = 6;

        this.table.dataModifier.pageSize = this.table.pageSizes[this.table.pageSizeIndex];




