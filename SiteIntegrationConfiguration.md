When running in a website, the models builder supports the following application settings, in the `appSettings` section of the `web.config` file:
* `Zbu.ModelsBuilder.EnablePublishedContentModelsFactory` - can be `true` (default) or `false`, indicates whether the default models factory should be enabled.
* `Zbu.ModelsBuilder.EnableApi` - can be `true` (default) or `false`, indicates whether the API for Visual Studio should be enabled. If you do not use the Visual Studio extension, you may want to disable the API for extra security.
* `Zbu.ModelsBuilder.EnableLiveModels` - can be `true` or `false` (default), indicates that "live" models should be activated (see above).
* `Zbu.ModelsBuilder.EnableAppCodeModels` - can be `true` or `false` (default), indicates that "App_Code" models should be activated (see above).
* `Zbu.ModelsBuilder.EnableAppDataModels` - can be `true` or `false` (default), indicates that "App_Data" models should be activated (see above).
* `Zbu.ModelsBuilder.ModelsNamespace` - (string), specifies the generated models namespace.

**WARN: due to a mistake, version 2.0.0-beta2 does not use EnableAppCodeModels but CreateAppCodeModelsFile. This will change with the next release to respect what's documented above.**

Note that `Zbu.ModelsBuilder.EnableLiveModels`, `Zbu.ModelsBuilder.EnableAppCodeModels` and `Zbu.ModelsBuilder.EnableAppDataModels` are exclusive. Only one should be true at a time, else an exception will be thrown.