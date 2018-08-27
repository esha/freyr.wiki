### Get All Published Foods in Group
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodsByGroupRequest = new FoodsByGroupRequest
{
    GroupName = "Vegan Foods"
};
var foodsListResponse = foodQueryServiceClient.SearchByGroup(foodsByGroupRequest);
```

### Get All Foods in Group
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodsByGroupRequest = new FoodsByGroupRequest
{
    GroupName = "Vegan Foods",
    FilterByPublicationStates = new [] {PublicationState.Draft, PublicationState.Published }
};
var foodsListResponse = foodQueryServiceClient.SearchByGroup(foodsByGroupRequest);
```

### Get All Recipes in Group
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodsByGroupRequest = new FoodsByGroupRequest
{
    GroupName = "Vegan Foods",
    FilterByPublicationStates = new [] {PublicationState.Draft, PublicationState.Published },
    FilterByFoodTypes = new [] {FoodType.Recipe}
};
var foodsListResponse = foodQueryServiceClient.SearchByGroup(foodsByGroupRequest);
```

### Get First 10 Recipes in Group
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodsByGroupRequest = new FoodsByGroupRequest
{
    GroupName = "Vegan Foods",
    FilterByPublicationStates = new [] {PublicationState.Draft, PublicationState.Published },
    FilterByFoodTypes = new [] {FoodType.Recipe},
    StartIndex = 1,
    PageSize = 10
};
var foodsListResponse = foodQueryServiceClient.SearchByGroup(foodsByGroupRequest);
```
### Get First 10 user created Recipes in Group
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodsByGroupRequest = new FoodsByGroupRequest
{
    GroupName = "Vegan Foods",
    FilterByPublicationStates = new [] {PublicationState.Draft, PublicationState.Published },
    FilterByFoodTypes = new [] {FoodType.Recipe},
    DataSourceFilter = new [] {DataSources.UserFoods},
    StartIndex = 1,
    PageSize = 10
};
var foodsListResponse = foodQueryServiceClient.SearchByGroup(foodsByGroupRequest);
```