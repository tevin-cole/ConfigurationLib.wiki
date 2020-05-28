# Using ConfigurationLib (Developers)
This documentation is required for developers who utilize ConfigurationLib

## Lets Get Started!
Firstly, to create a class that will be used to pull variables from and create a configuration file, a class must extend 
`BaseConfig<T extends JavaPlugin>` where `T` would be your Main class. 

From there you should type annotate the class with the `@ConfigInfo(name = "")` annotation which will define the name and extension of the configuration file. You can view a complete example of this at [Example Plugin](https://github.com/tevinstech/ConfigurationLib/wiki/Real-Examples)

Afterwards you can then go about defining your variables in the class and using `@OnloadVariable` to field annotate them with their respective `path`in the configuration file, this would be where the variable is pulled from, ensure all primitive data types are kept constant across the board else there may be failures at the moment. Examples of this would be
```java 
  @OnLoadVariable(path = "config-version", type = Type.VARIABLE)
  private int configVersion = 1;

  @OnLoadVariable(path = "string-list", type = Type.COLLECTION)
  private List<String> stringList = Lists.newArrayList();
```

Where the variable `configVersion` or `string-list` would pull its `int` and `List<String>` data from the path `config-version` and `string-list` respectively from the config file.

You can then add getters to quickly retrieve the variable from other classes when referencing your BaseConfig class.

_ The names of the variables in the class do not matter._

## Finally
In your Main JavaPlugin class you must define a `ConfigManager` which will be used to manage all your configs, load them as well as update variable changes made using ConfigManager's `offerVariable(Class<? extends BaseConfig<T>> clazz, String path, Object value)` which returns a boolean which you can use to validate if the update really occurred or not. A complete example of this at [Example Plugin](https://github.com/tevinstech/ConfigurationLib/wiki/Real-Examples)

or if you prefer a snippet, here you are 
```java
public class ExamplePlugin extends JavaPlugin {

  private ExampleConfig config; // Our Configuration Object
  private ConfigManager<ExamplePlugin> configManager; // Configuration Manager

  @Override
  public void onLoad() {

    this.configManager = new ConfigManager<>(this); // Create a new instance of the ConfigManager
    this.configManager.registerConfigClass(ExampleConfig.class); // Register your Configuration class, loading of variables will be done here

    this.config = (ExampleConfig) this.configManager.getConfigClass(ExampleConfig.class); // Get BaseConfig Object from Class
  }

  @Override
  public void onEnable() {

    this.config.loadConfig(); // Ensure you load your config onEnable
  }
}
```