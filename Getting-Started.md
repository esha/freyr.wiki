### Getting Started with the Genesis API C# Client Library

1. Import the [Nuget Package](https://www.nuget.org/packages/Esha.Genesis.Services.Client) to your project
2. Add the following to your projects app.config
```xml
<system.serviceModel>
    <bindings>
        <wsHttpBinding>
            <binding name="WSHttpBinding_IFoodEditService"
                     maxReceivedMessageSize="20000000"
                     maxBufferPoolSize="20000000"
                     >
                <security mode="None" />
            </binding>
            <binding name="WSHttpBinding_IFoodQueryService"
                     maxReceivedMessageSize="20000000"
                     maxBufferPoolSize="20000000">
                <security mode="None" />
            </binding>
            <binding name="WSHttpBinding_ILabelImageService"
                     maxReceivedMessageSize="20000000"
                     maxBufferPoolSize="20000000">
                <security mode="None" />
            </binding>
        </wsHttpBinding>
    </bindings>
    <client>
        <endpoint address="http://localhost:80/soap/FoodEditService.svc"
                  binding="wsHttpBinding" bindingConfiguration="WSHttpBinding_IFoodEditService"
                  contract="Esha.Genesis.Services.Client.IFoodEditService"
                  name="WSHttpBinding_IFoodEditService" />
        <endpoint address="http://localhost:80/soap/FoodQueryService.svc"
                  binding="wsHttpBinding" bindingConfiguration="WSHttpBinding_IFoodQueryService"
                  contract="Esha.Genesis.Services.Client.IFoodQueryService"
                  name="WSHttpBinding_IFoodQueryService" />
        <endpoint address="http://localhost:80/soap/LabelImageService.svc"
                  binding="wsHttpBinding" bindingConfiguration="WSHttpBinding_ILabelImageService"
                  contract="Esha.Genesis.Services.Client.ILabelImageService"
                  name="WSHttpBinding_ILabelImageService" />
    </client>
</system.serviceModel>
```
3) Visit our pages on the services: [FoodEditService](https://github.com/esha/freyr/wiki/FoodEditService), [FoodQueryService](https://github.com/esha/freyr/wiki/FoodQueryService),
[LabelImageService](https://github.com/esha/freyr/wiki/LabelImageService) to see how to use the clients.