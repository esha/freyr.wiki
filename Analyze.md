```cs
var recipe = new RecipeDto();

recipe.Items = new[] 
{
    new FoodItemDto
    {
        FoodId = Guid.Parse("d6e1c25c-45ea-00e3-575f-443582096cec"), // Existing Food in Database
        Amount = new AmountDto
        {
            Quantity = new QuantityDto() { Type = QuantityType.Double, Value = "100" },
            UnitId = Guid.Parse("a7df0af5-0008-0000-7484-751e8eaf05c6") // gram
        }
    },
    new FoodItemDto
    {
        FoodId = Guid.Parse("d6e1c25c-45b2-00e3-575f-443582096cec"), // Existing Food in Database
        Amount = new AmountDto
        {
            Quantity = new QuantityDto() { Type = QuantityType.Double, Value = "75" },
            UnitId = Guid.Parse("a7df0af5-0008-0000-7484-751e8eaf05c6") // gram
        }
    },
};

var labelProfile = new LabelProfileDto
{
    Authority = new AuthorityDto
    {
        Id = Authorities.UnitedStates,
        Regulation = Regulations.UnitedStates2016,
    }
};

var request = new AnalyzeRequest { Food = plainBoringPizza, LabelProfile = labelProfile };
var response = builderClient.Analyze(request);
```