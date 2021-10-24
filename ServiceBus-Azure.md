I'm using the [https://docs.microsoft.com/en-us/dotnet/api/azure.messaging.servicebus?view=azure-dotnet Azure Messaging Servicebus] version 7.5.0-beta.1. I'm also using  [https://serilog.net/ Serilog] for all the logging and [https://www.newtonsoft.com/json Newtonsoft.Json] for serialization and deserialization.

== Register ==

To register the ApolloBus, you need to addRabbitMq(...)  [https://github.com/bteixeira691/ApolloBus/blob/master/Samples/RabbitMQ/MicroserviceA/Startup.cs StartupFile]


  public void ConfigureServices(IServiceCollection services)
  {
     services.AddServiceBus(Configuration);
      ...
  }


To add the configuration, you need to write in your appsetting the following code.


   "ServiceBus": {
    "ComplementaryConfig": {
      "QueueOrTopic": "queuetest01",
      "IsQueue": "true",
      "SubscriptionName": "",
      "ConnectionString": ""
    },
    "ServiceBusProcessorOptions": {
      "MaxConcurrentCalls": 5
    }
  }

The object ServiceBusProcessorOptions is the same object from the Azure Messaging Servicebus give us -> [https://docs.microsoft.com/en-us/dotnet/api/azure.messaging.servicebus.servicebusprocessoroptions?view=azure-dotnet ServiceBusProcessorOptions].

The object [https://github.com/bteixeira691/ApolloBus/blob/master/EventBus/ServiceBus/ComplementaryConfig.cs ComplementaryConfig], this object is just for configuration the name of the QueueOrTopic, the ConnectionString, SubscriptionName and the IsQueue to identify if you will use queue or topic .



