### All Nutrients
```cs 
var foodQueryServiceClient = new FoodQueryServiceClient();
var nutrientListResponse = foodQueryServiceClient.ListNutrients(new NutrientListRequest());
```

### First 10 Nutrients 
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var nutrientListRequest = new NutrientListRequest
{
    StartIndex = 1,
    PageSize = 10
};
var nutrientListResponse =  foodQueryServiceClient.ListNutrients(nutrientListRequest);
```