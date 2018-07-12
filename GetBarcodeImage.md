### Using FoodId
```cs
var labelImageServiceClient = new LabelImageServiceClient();
var imageRequest = new ImageRequest
{
    FoodId = Guid.Parse("d6e1c25c-45ea-00e3-575f-443582096cec")
};
var imageResponse = labelImageServiceClient.GetBarcodeImage(imageRequest);
```

### Using UserCode
```cs
var labelImageServiceClient = new LabelImageServiceClient();
var imageRequest = new ImageRequest
{
    UserCode = "1414-2"
};
var imageResponse = labelImageServiceClient.GetBarcodeImage(imageRequest);
```