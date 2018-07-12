### All Authorities 
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var authoritiesListResponse = foodQueryServiceClient.ListAuthorities(new AuthoritiesListRequest());
```

### First 10 Authorities 
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var authoritiesListRequest = new AuthoritiesListRequest
{
    StartIndex = 1,
    PageSize = 10
};
var authoritiesListResponse =  foodQueryServiceClient.ListAuthorities(authoritiesListRequest);
```