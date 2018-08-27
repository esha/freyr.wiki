### Get All Published Foods
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodsListResponse = foodQueryServiceClient.SearchByModifiedDateRange( new FoodsByModifiedDateRangeRequest());
```

### Get All Published Foods Modified Between two Dates
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodsByModifiedDateRangeRequest = new FoodsByModifiedDateRangeRequest
{
    Start = new XmlDateTimeOffset { DateTime = new DateTime(2017, 1, 1), UtcOffsetInMinutes = 0},
    End = new XmlDateTimeOffset { DateTime = new DateTime(2017, 12, 31), UtcOffsetInMinutes = 0 },
};
var foodsListResponse = foodQueryServiceClient.SearchByModifiedDateRange(foodsByModifiedDateRangeRequest);
```

### Get All Foods Modified Between two Dates
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodsByModifiedDateRangeRequest = new FoodsByModifiedDateRangeRequest
{
    Start = new XmlDateTimeOffset { DateTime = new DateTime(2017, 1, 1), UtcOffsetInMinutes = 0},
    End = new XmlDateTimeOffset { DateTime = new DateTime(2017, 12, 31), UtcOffsetInMinutes = 0 },
    FilterByPublicationStates = new[] { PublicationState.Draft, PublicationState.Published },
};
var foodsListResponse = foodQueryServiceClient.SearchByModifiedDateRange(foodsByModifiedDateRangeRequest);
```

### All Ingredients Modified Between two Dates
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodsByModifiedDateRangeRequest = new FoodsByModifiedDateRangeRequest
{
    Start = new XmlDateTimeOffset { DateTime = new DateTime(2017, 1, 1), UtcOffsetInMinutes = 0},
    End = new XmlDateTimeOffset { DateTime = new DateTime(2017, 12, 31), UtcOffsetInMinutes = 0 },
    FilterByPublicationStates = new[] { PublicationState.Draft, PublicationState.Published },
    FilterByFoodTypes = new[] { FoodType.Ingredient }
};
var foodsListResponse = foodQueryServiceClient.SearchByModifiedDateRange(foodsByModifiedDateRangeRequest);
```

### First 10 Ingredients Modified Between two Dates
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodsByModifiedDateRangeRequest = new FoodsByModifiedDateRangeRequest
{
    Start = new XmlDateTimeOffset { DateTime = new DateTime(2017, 1, 1), UtcOffsetInMinutes = 0},
    End = new XmlDateTimeOffset { DateTime = new DateTime(2017, 12, 31), UtcOffsetInMinutes = 0 },
    FilterByPublicationStates = new[] { PublicationState.Draft, PublicationState.Published },
    FilterByFoodTypes = new[] { FoodType.Ingredient },
    StartIndex = 1,
    PageSize = 10
};
var foodsListResponse = foodQueryServiceClient.SearchByModifiedDateRange(foodsByModifiedDateRangeRequest);
```

### First 10 user created Ingredients Modified Between two Dates
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodsByModifiedDateRangeRequest = new FoodsByModifiedDateRangeRequest
{
    Start = new XmlDateTimeOffset { DateTime = new DateTime(2017, 1, 1), UtcOffsetInMinutes = 0},
    End = new XmlDateTimeOffset { DateTime = new DateTime(2017, 12, 31), UtcOffsetInMinutes = 0 },
    FilterByPublicationStates = new[] { PublicationState.Draft, PublicationState.Published },
    FilterByFoodTypes = new[] { FoodType.Ingredient },
    DataSourceFilter = new[] {DataSources.UserFoods},
    StartIndex = 1,
    PageSize = 10
};
var foodsListResponse = foodQueryServiceClient.SearchByModifiedDateRange(foodsByModifiedDateRangeRequest);
```