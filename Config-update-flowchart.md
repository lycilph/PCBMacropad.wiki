```mermaid
flowchart LR
    NavigationView(Open the Navigation View)-->ReadConfig
    ReadConfig(Read the configuration from the macropad)-->WaitForConfig
    WaitForConfig(Wait for config data)-->WaitForConfig
    WaitForConfig-->ParseConfig
    ParseConfig(Parse config data from macropad)-->UpdateConfig
    UpdateConfig(Update config data in Configurator)
```