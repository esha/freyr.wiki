### Using FoodId
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodMetadataRequest = new FoodMetadataRequest
{
    FoodId = Guid.Parse("d6e1c25c-45ea-00e3-575f-443582096cec")
}; 
var foodConversionsResponse =  foodQueryServiceClient.GetConversions(foodMetadataRequest);
```

### Using UserCode 
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodMetadataRequest = new FoodMetadataRequest
{
    UserCode = "1414-2"
}; 
var foodConversionsResponse =  foodQueryServiceClient.GetConversions(foodMetadataRequest);
```