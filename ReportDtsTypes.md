***

# Types

***

### ReportCongif
* Description: configuration of an report

| contents | Datatype | Description |
| :---: | :---: | :--- |
| page? |  number | | 
| size? |  number | |
| sortColumn? | any | |
| sortDir? | any | |
| customFilterInjections? | any | |
| customCypherInjections? | string[] | |

* code:  
```
 export type ReportConfig = {    page?:number,
     size?:number,
     sortColumn?:any,
     sortDir?:any,
     customFilterInjections?:any,
     customCypherInjections?:string[],
 }
```


### report
* Description: the information of a repot

| contents | Datatype | description |
| :---: | :---: | :--- |
| id | string |  | 
| nodes | node[] |  |
| relationships | relationship[] |  |  
| customColumns | column[] |  | 
| filter | filter |  | 
| sorts | sort[] |  | 

* code:  
```
export type report = {
    id:string
    nodes:node[],
    relationships:relationship[],
    customColumns:column[],
    filter:filter,
    sorts: sort[],
}
```



### node
* Description: 

| contents | Datatype | description |
| :---: | :---: | :--- |
| id | string |  |
| name | string |  |
| alias | string |  |
| optionalMatch | boolean |  |
| categoryParentId | string |  |
| color? | string |  |
| x | number |  |
| y | number |  |
| columns | column[] |  |


* code:  
```
export type node = {
    id:string,
    name:string,
    alias:string,
    optionalMatch:boolean,
    categoryParentId:string,
    color?:string,

    x:number,
    y:number,
    
    columns:column[]
}
```



### relationship
* Description:

| contents | Datatype | description |
| :---: | :---: | :--- |
| id | string |  |
| name | string |  |
| alias | string |  |
| optionalMatch | boolean |  |
| relationshipInstanceId | string |  |
| sourceId | string |  |
| targetId | string |  |
| relType | string |  |
| pathType | string |  |
| controlPoints | string |  |
| originControl | string |  |
| targetControl | string |  |
| strokeWidth | string |  |
| columns | column[] |  |

* code:  
```
export type relationship = {
    id:string,
    name:string,
    alias:string,
    optionalMatch:boolean,
    relationshipInstanceId:string,
    sourceId:string,
    targetId:string,

    relType:string,
    pathType:string,
    controlPoints:string[],
    originControl:string,
    targetControl:string,
    strokeWidth:string,

    columns:column[]
}
```



### column
* Description: descripcion del contenido

| contents | Datatype | description |
| :---: | :---: | :--- |
| Id | string |  |
| alias | string |  |
| header | string |  |
| dataType | string |  |
| order | nunber |  |
| visible | boolean |  |
| propertyParentId? | string |  |

* code:  
```
export type column = {
    id:string,
    alias:string,
    header:string,
    dataType:string,
    order:number,
    visible:boolean,
    propertyParentId?:string,
}
```



### customColumnsHandler
* Description: descripcion del contenido

| contents | Datatype | description |
| :---: | :---: | :--- |
| id | string |  |
| columns | column[] |  |

* code:  
```
export type customColumnsHandler = {
    id:string,
    
    columns:column[]
}
```



### filter
* Description: descripcion del contenido

| contents | Datatype | description |
| :---: | :---: | :--- |
| typeOfFilter | string |  | 
| order | number |  | 
| column? | string |  | 
| operator? | string |  | 
| value? | any |  | 
| filters? | filter[] |  | 
| parentId? | string |  | 

* code:  
```
export type filter = {
    typeOfFilter:string,
    order:number,
    column?:string,
    operator?:string,
    value?:any,
    filters?:filter[],
    parentId?:string,
}
```



### sort
* Description: descripcion del contenido

| contents | Datatype | description |
| :---: | :---: | :--- |
| id | string |  | 
| direction | string |  | 
| columnId | string |  | 
| order | number |  | 


* code:  
```
export type sort = {
  id: string,
  direction:string,
  columnId: string,
  order: number,
}
```



### columnToDisplay
* Description: descripcion del contenido

| contents | Datatype | description |
| :---: | :---: | :--- |
| columnName | string |  |
| columnTyoe | string |  | 
| columnAlias | string |  | 
| columnHeader | string |  | 
| columnHeader | string |  | 
| order | number |  | 
| parentId | String |  | 
| parentAlias | string |  | 
| parentType | string |  | 
| sort | any |  | 
| parentCategory? | string |  | 

* code:  
```
export type columnToDisplay = {
    columnName:string,
    columnType:string,
    columnAlias:string,
    columnHeader:string,
    order:number,
    parentId:string,
    parentAlias:string,
    parentType:string,
    sort:any,
    parentCategory?:string
}
```
