# Real-Examples

## Example Config Class:
***
```java 
package me.frostythedev.configlib.exampleplugin;

import com.google.common.collect.Lists;
import com.google.common.collect.Sets;
import java.util.List;
import java.util.Set;
import me.frostythedev.configlib.bukkit.BukkitConfig;
import me.frostythedev.configlib.bukkit.NullConfigSection;
import me.frostythedev.configlib.core.annotations.ConfigInfo;
import me.frostythedev.configlib.core.annotations.OnLoadVariable;
import me.frostythedev.configlib.core.annotations.OnLoadVariable.Type;
import org.bukkit.configuration.ConfigurationSection;

@ConfigInfo(name = "config.yml")
public class ExampleConfig extends BukkitConfig<ExamplePlugin> {

  @OnLoadVariable(path = "config-version", type = Type.VARIABLE)
  private int configVersion = 1;

  @OnLoadVariable(path = "string-list", type = Type.COLLECTION)
  private List<String> stringList = Lists.newArrayList();

  @OnLoadVariable(path = "section", type = Type.COLLECTION)
  private Set<String> sectionKeys = Sets.newHashSet();

  @OnLoadVariable(path = "section", type = Type.SECTION)
  private ConfigurationSection section = new NullConfigSection();

  public int getConfigVersion() {
    return this.configVersion;
  }

  public List<String> getStringList() {
    return stringList;
  }

  public ConfigurationSection getSection() {
    return section;
  }

  public Set<String> getSectionKeys() {
    return sectionKeys;
  }

}
```

## Example JavaPlugin Class:
***
```java 
package me.frostythedev.configlib.exampleplugin;

import me.frostythedev.configlib.core.ConfigManager;
import me.frostythedev.configlib.exampleplugin.types.ConfigSectionExample;
import me.frostythedev.configlib.exampleplugin.types.SectionKeyExample;
import me.frostythedev.configlib.exampleplugin.types.StringListExample;
import me.frostythedev.configlib.exampleplugin.types.UpdateVariablesExample;
import org.bukkit.plugin.java.JavaPlugin;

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

  public ExampleConfig getExampleConfig() {
    return config;
  }

  public ConfigManager<ExamplePlugin> getConfigManager() {
    return configManager;
  }
}
```

## Example command using ConfigManager to change the value of a variable
***
```java
public class ExampleCommand implements CommandExecutor {

  private ExamplePlugin plugin;

  public ExampleCommand(ExamplePlugin plugin) {
    this.plugin = plugin;
  }

  @Override
  public boolean onCommand(CommandSender sender, Command cmd, String cmdLabel,
      String[] args) {

    if(cmd.getName().equalsIgnoreCase("configversion")){
      if(args.length  == 1){
        int version = 1;
        version = Integer.parseInt(args[0]);

        if(plugin.getExampleConfig().getConfigVersion() < version){
          plugin.getConfigManager().offerVariable(ExampleConfig.class, "config-version", version);
        }
      }
    }
    return false;
  }
}
```