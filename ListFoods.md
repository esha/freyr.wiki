### All Published Foods
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodsListResponse = foodQueryServiceClient.ListFoods(new FoodsListRequest());
```

### All Foods
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodsListRequest = new FoodsListRequest
{
    FilterByPublicationStates = new[] { PublicationState.Draft, PublicationState.Published }
};
var foodsListResponse = foodQueryServiceClient.ListFoods(foodsListRequest);
```

### All Ingredients 
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodsListRequest = new FoodsListRequest
{
    FilterByPublicationStates = new[] { PublicationState.Draft, PublicationState.Published },
    FilterByFoodTypes = new[] {FoodType.Ingredient}
};
var foodsListResponse = foodQueryServiceClient.ListFoods(foodsListRequest);
```

### First 10 Ingredients 
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodsListRequest = new FoodsListRequest
{
    FilterByPublicationStates = new[] { PublicationState.Draft, PublicationState.Published },
    FilterByFoodTypes = new[] {FoodType.Ingredient},
    StartIndex = 1,
    PageSize = 10
};
var foodsListResponse = foodQueryServiceClient.ListFoods(foodsListRequest);
```

### All User Created Ingredients
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodsListRequest = new FoodsListRequest
{
    FilterByPublicationStates = new[] { PublicationState.Draft, PublicationState.Published },
    FilterByFoodTypes = new[] {FoodType.Ingredient},
    DataSourceFilter = new[] {DataSources.UserFoods}
};
var foodsListResponse = foodQueryServiceClient.ListFoods(foodsListRequest);
```