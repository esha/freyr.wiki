### All Nutrients 
```cs
var unitListResponse = foodQueryServiceClient.ListUnits(new UnitListRequest());
```

### First 10 Nutrients 
```cs
var unitListRequest = new UnitListRequest
{
    StartIndex = 1,
    PageSize = 10
};
var unitListResponse =  foodQueryServiceClient.ListUnits(unitListRequest);
```