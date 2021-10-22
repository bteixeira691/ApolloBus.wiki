To register the ApolloBus, you need to AddKafka(...)  [https://github.com/bteixeira691/ApolloBus/blob/master/Samples/Kafka/MicroserviceA/Startup.cs StartupFile]


  public void ConfigureServices(IServiceCollection services)
  {
     services.AddKafka(Configuration);
      ...
  }


To add the configuration, you need to write in your appsettings the following code.


  "Kafka": {
    "ProducerConfig": {
      "BootstrapServers": "localhost:9092",
      "MessageTimeoutMs": "10000"
    },
    "ConsumerConfig": {
      "BootstrapServers": "localhost:9092"
    }
  }


To add configuration we need to add the object [https://docs.confluent.io/platform/current/clients/confluent-kafka-dotnet/_site/api/Confluent.Kafka.ProducerConfig.html ProducerConfig] and [https://docs.confluent.io/platform/current/clients/confluent-kafka-dotnet/_site/api/Confluent.Kafka.ConsumerConfig.html ConsumerConfig] 

Right now Kafka doesn't have any configuration for Polly. But in the future, I will add that. 


