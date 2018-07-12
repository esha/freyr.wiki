```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodMetadataResponse =  foodQueryServiceClient.GetFoodByFoodId(Guid.Parse("d6e1c25c-45ea-00e3-575f-443582096cec"));
```