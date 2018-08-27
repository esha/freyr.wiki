### All Published Foods User Codes
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodUserCodesListResponse = foodQueryServiceClient.ListFoodUserCodes(new FoodUserCodesListRequest());
```

### All Foods User Codes
```cs 
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodUserCodesListRequest = new FoodUserCodesListRequest
{
    FilterByPublicationStates = new[] { PublicationState.Draft, PublicationState.Published }
};
var foodUserCodesListResponse = foodQueryServiceClient.ListFoodUserCodes(foodUserCodesListRequest);
```

### All Ingredients User Codes 
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodUserCodesListRequest = new FoodUserCodesListRequest
{
    FilterByPublicationStates = new[] { PublicationState.Draft, PublicationState.Published },
    FilterByFoodTypes = new[] {FoodType.Ingredient}
};
var foodUserCodesListResponse = foodQueryServiceClient.ListFoodUserCodes(foodUserCodesListRequest);
```

### First 10 Ingredients User Codes
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodUserCodesListRequest = new FoodUserCodesListRequest
{
    FilterByPublicationStates = new[] { PublicationState.Draft, PublicationState.Published },
    FilterByFoodTypes = new[] {FoodType.Ingredient},
    StartIndex = 1,
    PageSize = 10
};
var foodUserCodesListResponse = foodQueryServiceClient.ListFoodUserCodes(foodUserCodesListRequest);
```

### All User Created Ingredients User Codes
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodUserCodesListRequest = new FoodUserCodesListRequest
{
    FilterByPublicationStates = new[] { PublicationState.Draft, PublicationState.Published },
    FilterByFoodTypes = new[] {FoodType.Ingredient},
    DataSourceFilter = new[] {DataSources.UserFoods}
};
var foodUserCodesListResponse = foodQueryServiceClient.ListFoodUserCodes(foodUserCodesListRequest);
```