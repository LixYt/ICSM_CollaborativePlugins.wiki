Welcome to the ICSM_CollaborativePlugins wiki!

This git project is a collection of ICS Manager (ICSM) open source plugins.

ICSM Open source plugins should always match the following guidelines:
* Use PluginManager has SDK complement of ICSM SDK
* Implement IPluginDetails interface with IPlugin, as below

`using XICSM.PluginManager;`

`public class MyPluginExample : IPlugin, IPluginDetails`

* Each feature MUST always be registered using PluginManager in the RegisterPluginFeatures() method

`PluginsManager.RegisterPluginFeature("PluginName", "FeatureName", bool DefaultEnableStatus, "Description");`

Then, you MUST call RegisterPluginFeatures() on the "ON_OPEN_WORKSPACE" message event as exempled bellow

        public bool OtherMessage(string message, object inParam, ref object outParam)
        {
            if (message == "ON_OPEN_WORKSPACE")
            {
                RegisterPluginFeatures();
            }
            else
            {
                Debug.WriteLine($"Uncatched message : {message} | {inParam} | {outParam}");
            }
            
            outParam = null;
            return false;
        }

* Any label string MUST implement L.Txt("myString") in order to have full translation supportability