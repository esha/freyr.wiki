






### Using FoodId
```cs 
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodAnalysisRequest = new FoodAnalysisRequest 
{
    FoodId = Guid.Parse("d6e1c25c-45ea-00e3-575f-443582096cec"),
    Quantity = new QuantityDto
    {
        Type = QuantityType.Double,
        Value = "100"
    },
    UnitId = Guid.Parse("a7df0af5-0008-0000-7484-751e8eaf05c6")
};
var foodAnalysisResponse = foodQueryServiceClient.GetAnalysis(foodAnalysisRequest);
```

###  Using UserCode
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var foodAnalysisRequest = new FoodAnalysisRequest 
{
    UserCode = "1414-2",
    Quantity = new QuantityDto
    {
        Type = QuantityType.Double,
        Value = "100"
    },
    UnitId = Guid.Parse("a7df0af5-0008-0000-7484-751e8eaf05c6")
};
var foodAnalysisResponse = foodQueryServiceClient.GetAnalysis(foodAnalysisRequest);