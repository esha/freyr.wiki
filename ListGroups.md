### All Groups 
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var groupsListResponse = foodQueryServiceClient.ListGroups(new GroupsListRequest());
```

### First 10 Groups 
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var groupsListRequest = new GroupsListRequest
{
    StartIndex = 1,
    PageSize = 10
};
var groupsListResponse =  foodQueryServiceClient.ListGroups(groupsListRequest);
```

### Get info on a specific Group
```cs
var foodQueryServiceClient = new FoodQueryServiceClient();
var groupsListRequest = new GroupsListRequest
{
   FilterByGroupIds = new Guid?[] { Guid.Parse("021c021f-000a-0000-8d69-0b60293379ea") }
};
var groupsListResponse =  foodQueryServiceClient.ListGroups(groupsListRequest);
```