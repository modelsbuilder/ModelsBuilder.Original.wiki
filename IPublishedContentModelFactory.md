The `IPublishedContentModelFactory` has been made public with Umbraco 7.1.4. It defines one single method:
```csharp
public interface IPublishedContentModelFactory
{
  IPublishedContent CreateModel(IPublishedContent content);
}
```

Anytime the content cache has to create an object representing a content (media, or member), it will by default use an internal class implementing `IPublishedContent` (eg `XmlPublishedContent` for content coming the XML cache). When a models factory is enabled, the content object will be passed to the factory, so it can convert/map it to an object of a different type. It is that object that is then returned by the cache.

The most basic factory would do nothing, eg
```csharp
public IPublishedContent CreateModel(IPublishedContent content)
{
  return content;
}
```

The returned object must implement the `IPublishedContent` interface, and that can be complex. In order to facilitate this --- TODO document.

The returned object must only depend on the original content object. Content models are _not_ view models and must be stateless, with regards to the current activity (current request, current culture...). In other words, the factory should not use information about the current request, current culture, whatever, to alter the returned object. Another way to say it: it should be possible for the factory to generate the model when Umbraco boots, and the model could be kept in memory for as long as the underlying content is not edited.

### Enabling a factory

As of 7.1.4, Umbraco ships with no factory enabled. There _is_ a default factory in Umbraco, but it is not mandatory to use it. Implementing a factory is fairly simple -- though there are constraints on models (see below).

As with everything in Umbraco, a factory is enabled via a resolver. This is how the default factory is enabled:
```csharp
public class ConfigurePublishedContentModelFactory : ApplicationEventHandler
{
  protected override void ApplicationStarting(UmbracoApplicationBase umbracoApplication, ApplicationContext applicationContext)
  {
    var types = PluginManager.Current.ResolveTypes<PublishedContentModel>();
    var factory = new PublishedContentModelFactory(types);
    PublishedContentModelFactoryResolver.Current.SetFactory(factory);
  }
}
```

When you install the models builder, the default factory is automatically enabled. If you do not want to use the models builder and yet you want to use the default factory (with your own model classes), you will need to explicitely enable it.

### Using the default factory

The default factory must be initialized with a list of types to be used as strongly typed models. These types need to obey the following rules:
* Each type must inherit from PublishedContentModel.
* The factory will try to map the type class name to a content type alias.
* Unless the type is marked with the `[PublishedContentModel("alias")]` attribute.

### Implementing IPublishedContent

Implementing the `IPublishedContent` interface from scratch can be complex. Umbraco ships with various classes that can help:

* `PublishedContentWrapped`: A very simple abstract class that just wraps an existing `IPublishedContent` without adding any extra functionnality. Use the `Unwrap()` method to access the inner content. This is the base class for all classes that need to extend existing content.
* `PublishedContentExtended`: Inherits from `PublishedContentWrapped` and provides functionnality to "extend" a content, ie 1) add some properties to it and 2) support content sets.
* `PublishedContentModel`: Inherits from `PublishedContentExtended` without adding any functionnality. Is used to distinguish models from other extended content.

**Note**: Need to understand and document why `PublishedContentModel` inherits from `PublishedContentExtended` and not directly from `PublishedContentWrapped`?

Should you want to implement your own models classes, the easiest solution is to inherit from one of those three classes.