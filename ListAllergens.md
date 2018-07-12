### All Allergens
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var allergenListResponse = foodQueryServiceClient.ListAllergens(new AllergenListRequest());
```

### First 10 Allergens
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var allergenListRequest = new AllergenListRequest
{
    StartIndex = 1,
    PageSize = 10
};
var allergenListResponse = foodQueryServiceClient.ListAllergens(allergenListRequest);
```