Due to the nature of how elements are registered in SKR, and the lack of Skript's syntax annotations, SKR has a built in Json Doc generator.  
Tools such as the SkriptHubDocsTool will not generate docs for elements registered with SKR.  
SKR's doc generation will generate docs to match SkriptHubs format.

This is simple how you generate docs.  
They'll be spit out into your plugins data folder.
```java
JsonDocGenerator gen = new JsonDocGenerator(PluginInstance, RegistrationInstance);
gen.generateDocs();
```

Easiest way to generate is by creating a new command.  
As showcased in the setup section, here is a simple way to create a doc generation command.
```java
registerCommand("my-addon", (source, args) -> {
    if (args.length == 1 && args[0].equalsIgnoreCase("docs")) {
        JsonDocGenerator jsonDocGenerator = new JsonDocGenerator(MyPlugin.this, MyPlugin.this.registration);
        jsonDocGenerator.generateDocs();
    }
});
```