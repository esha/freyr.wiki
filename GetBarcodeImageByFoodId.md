```cs
var labelImageServiceClient = new LabelImageServiceClient();
var imageResponse = labelImageServiceClient.GetBarcodeImageByFoodId(Guid.Parse("d6e1c25c-45ea-00e3-575f-443582096cec"));
```