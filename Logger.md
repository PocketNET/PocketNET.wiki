## Description
The class Logger.cs will allow you to send messages in a simple way in 3 formats (error, warning, info), each one must be used correctly.

- https://github.com/PocketNET/PocketNET/blob/main/PocketNET/Core/Utils/Logger.cs

## Error
Normally it is used to print the Exceptions in try/catch but you can also use it to print custom messages but remember that this function saves a crashdump that will be stored in server/crasdumps.
```csharp
try
{
    //some code
}
catch (Exception e)
{
   Logger.Error(e);
}
```