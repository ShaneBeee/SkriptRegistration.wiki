Due to the nature of how elements are registered in SKR, and the lack of Skript's syntax annotations, SKR has a built in Json Doc generator.  
Tools such as the SkriptHubDocsTool will not generate docs for elements registered with SKR.  
SKR's doc generation will generate docs to match SkriptHubs format.

This is simple how you generate docs.  
They'll be spit out into your plugins data folder.
```java
JsonDocGenerator gen = new JsonDocGenerator(PluginInstance, RegistrationInstance);
gen.generateDocs();
```