## Description
Our software provides two different types of methods to create configurations that you can use in your plugins which are YamlConfig and JsonConfig.

## YamlConfig
- https://github.com/PocketNET/PocketNET/blob/main/PocketNET/Core/Config/YamlConfig.cs

```csharp
YamlConfig config = new YamlConfig("/home/PocketNET/server/plugin_data/myplugin/config.yml"); //Create a new YamlConfig object and set the path

config.Set("hello", "world"); //config.Set(K, V);
config.Save(); //Save the configuration in the established file

Console.WriteLine(config.GetString("hello")); //Returns the value in string type
```

## JsonConfig
- https://github.com/PocketNET/PocketNET/blob/main/PocketNET/Core/Config/JsonConfig.cs

```csharp
JsonConfig config = new JsonConfig("/home/PocketNET/server/plugin_data/myplugin/config.json"); //Create a new JsonConfig object and set the path

config.Set("hello", "world"); //config.Set(K, V);
config.Save(); //Save the configuration in the established file

Console.WriteLine(config.GetString("hello")); //Returns the value in string type
```
