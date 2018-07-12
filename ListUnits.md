### All Nutrients 
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var unitListResponse = foodQueryServiceClient.ListUnits(new UnitListRequest());
```

### First 10 Nutrients 
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var unitListRequest = new UnitListRequest
{
    StartIndex = 1,
    PageSize = 10
};
var unitListResponse =  foodQueryServiceClient.ListUnits(unitListRequest);
```