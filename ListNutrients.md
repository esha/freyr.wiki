### All Nutrients
```cs 
var nutrientListResponse = foodQueryServiceClient.ListNutrients(new NutrientListRequest());
```

### First 10 Nutrients 
```cs
var nutrientListRequest = new NutrientListRequest
{
    StartIndex = 1,
    PageSize = 10
};
var nutrientListResponse =  foodQueryServiceClient.ListNutrients(nutrientListRequest);
```