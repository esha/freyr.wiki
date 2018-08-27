### Get All Published Foods that match Pizza
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodsListResponse = foodQueryServiceClient.SearchByName(new FoodsByNameRequest { FoodName = "Pizza" });
```

### Get All Foods that match Pizza 
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodsByNameRequest = new FoodsByNameRequest
{
    FoodName = "Pizza",
    FilterByPublicationStates = new[] { PublicationState.Draft, PublicationState.Published }
};
var foodsListResponse = foodQueryServiceClient.SearchByName(foodsByNameRequest);
```

### Get All Recipes that match Pizza 
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodsByNameRequest = new FoodsByNameRequest
{
    FoodName = "Pizza",
    FilterByPublicationStates = new[] { PublicationState.Draft, PublicationState.Published },
    FilterByFoodTypes = new[] { FoodType.Recipe }
};
var foodsListResponse = foodQueryServiceClient.SearchByName(foodsByNameRequest);
```

### Get First 10 Recipes that match Pizza 
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodsByNameRequest = new FoodsByNameRequest
{
    FoodName = "Pizza",
    FilterByPublicationStates = new[] { PublicationState.Draft, PublicationState.Published },
    FilterByFoodTypes = new[] { FoodType.Recipe },
    StartIndex = 1,
    PageSize =  10
};
var foodsListResponse = foodQueryServiceClient.SearchByName(foodsByNameRequest);
```

### Get First 10 user created Recipes that match Pizza 
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodsByNameRequest = new FoodsByNameRequest
{
    FoodName = "Pizza",
    FilterByPublicationStates = new[] { PublicationState.Draft, PublicationState.Published },
    FilterByFoodTypes = new[] { FoodType.Recipe },
    DataSourceFilter = new [] {DataSources.UserFoods},
    StartIndex = 1,
    PageSize =  10
};
var foodsListResponse = foodQueryServiceClient.SearchByName(foodsByNameRequest);
```