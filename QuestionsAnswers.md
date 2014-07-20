Questions & answers

### The factory dies because of a generic model

Models cannot be generic because how would the factory know about the generic type parameters? However, models could inherit from a generic class. But, if you initialize the factory the normal way, the generic type will be passed to the factory, which will die.

You need to properly exclude the generic type from the list of types you pass to the factory. FIXME: explain.

**Example:**

`public class PublishedContentFactoryInit : ApplicationEventHandler`
`{`
    `protected override void ApplicationStarting(UmbracoApplicationBase umbracoApplication, ApplicationContext applicationContext)`
    `{`
        `var types = PluginManager.Current.ResolveTypes<PublishedContentModel>()`
            `.Except(new []`
            `{`
                `typeof(YourGenericType<>),`
                `typeof(SecondGenericTypeWithMultipleGenericTypes<,>)`
            `});`

        `PublishedContentModelFactoryResolver.Current.SetFactory(new PublishedContentModelFactory(types));            `
    `}`
`} `
