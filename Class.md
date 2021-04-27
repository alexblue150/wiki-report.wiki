***
# ReportBuilderService
***
Description: class that modifies reports in the databases, create reports, delete reports and manages reports.

> * [Contents](https://github.com/alexblue150/wiki-report/wiki/Class#contents)
>     - [saveReportData](https://github.com/alexblue150/wiki-report/wiki/Class#savereportdata)
>     - [getReportData](https://github.com/alexblue150/wiki-report/wiki/Class#getreportdata)
>     - [delete](https://github.com/alexblue150/wiki-report/wiki/Class#delete)
>     - [removeReportOnCache](https://github.com/alexblue150/wiki-report/wiki/Class#removereportoncache)
> * [Code](https://github.com/alexblue150/wiki-report/wiki/Class#code)

## Contents



### saveReportData

* calling variable: [report](https://github.com/alexblue150/wiki-report/wiki/ReportDtoTypes#report)
* Description: gets the data and modifies it, saves the new data and the date of the modification


* code:  
```
async saveReportData(reportDto:report){
    let report:Report = await buildReportData(reportDto);

    let usecase:ReportDataUseCases = ReportDataUseCasesFactory();
    report = await usecase.saveData(report);

    const domain = await usecase.getDomainByReportId(report.id);
    let domainGateway = new DomainGateway();
    await domainGateway.updateDateLastModified(domain.domain.properties.ptSystemNodeId);

    let transfer:report = buildReportTransferDto(report);

    return transfer;
}
```



### getReportData

* calling variable: string
* return: transfer
* Description: gets tge information of a report


* code:  
```
async getReportData(reportId:string){
    let usecase:ReportDataUseCases = ReportDataUseCasesFactory();
    let report:Report  = await usecase.getData(reportId);
    let transfer:report = buildReportTransferDto(report);
    return transfer;
 }
```



### delete

* calling variable: string
* return: transfer
* Description: deletes a report in the database


* code:  
```
async delete(reportId:string) { 

    let usecase:ReportDataUseCases = ReportDataUseCasesFactory();

    let domainGateway = new DomainGateway();
    const domain = await usecase.getDomainByReportId(reportId);

    await usecase.delete(reportId);
    await domainGateway.updateDateLastModified(domain.domain.properties.ptSystemNodeId);

 }
```



### removeReportOnCache

* calling variable: string
* Description: deletes a report that is on the cache (only deletes cache)


* code:  
```
async removeReportOnCache(reportId:string) {
    const gateway:QueryServiceGateway = new QueryServiceGateway();
    gateway.removeReportFromCache(reportId);
}
```



## code

```
export default class ReportBuilderService {

    async saveReportData(reportDto:report){
        let report:Report = await buildReportData(reportDto);

        let usecase:ReportDataUseCases = ReportDataUseCasesFactory();
        report = await usecase.saveData(report);

        const domain = await usecase.getDomainByReportId(report.id);
        let domainGateway = new DomainGateway();
        await domainGateway.updateDateLastModified(domain.domain.properties.ptSystemNodeId);

        let transfer:report = buildReportTransferDto(report);

        return transfer;
    }

    async getReportData(reportId:string){
        let usecase:ReportDataUseCases = ReportDataUseCasesFactory();
        let report:Report  = await usecase.getData(reportId);
        let transfer:report = buildReportTransferDto(report);
        return transfer;
    }

    async delete(reportId:string) { 

        let usecase:ReportDataUseCases = ReportDataUseCasesFactory();

        let domainGateway = new DomainGateway();
        const domain = await usecase.getDomainByReportId(reportId);

        await usecase.delete(reportId);
        await domainGateway.updateDateLastModified(domain.domain.properties.ptSystemNodeId);

    }

    async removeReportOnCache(reportId:string) {
        const gateway:QueryServiceGateway = new QueryServiceGateway();
        gateway.removeReportFromCache(reportId);
    }
}
```

