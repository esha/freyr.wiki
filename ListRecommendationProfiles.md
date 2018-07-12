### All Recommendation Profiles
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var recommendationProfilesListResponse = foodQueryServiceClient.ListRecommendationProfiles(new RecommendationProfilesListRequest());
```

### First 10 Recommendation Profiles
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var recommendationProfilesListRequest = new RecommendationProfilesListRequest
{
    StartIndex = 1,
    PageSize = 10
};
var recommendationProfilesListResponse = foodQueryServiceClient.ListRecommendationProfiles(recommendationProfilesListRequest);
```

### All RecommendationProfiles for a Given Authority
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var recommendationProfilesListRequest = new RecommendationProfilesListRequest
{
    ForAuthority = unitedStatesAuthority 
};
var recommendationProfilesListResponse = foodQueryServiceClient.ListRecommendationProfiles(recommendationProfilesListRequest);
```