I'm using the [RabbitMQ Client](https://www.rabbitmq.com/dotnet.html) version 6.2.2. I'm also using [Polly](https://github.com/App-vNext/Polly) for retries and [Serilog](https://serilog.net/) for all the logging. And [Newtonsoft.Json](https://www.newtonsoft.com/json) for serialization and deserilization.


To register the ApolloBus, you need to addRabbitMq(...)  [https://github.com/bteixeira691/ApolloBus/blob/master/Samples/RabbitMQ/MicroserviceA/Startup.cs StartupFile]


  public void ConfigureServices(IServiceCollection services)
  {
     services.AddRabbitMq(Configuration);
      ...
  }


To add the configuration, you need to write in your appsetting the following code.


  "RabbitMQ": {
    "Config": {
      "HostName": "localhost",
      "UserName": "guest",
      "Password": "guest",
      "VirtualHost": "/",
      "Port": 5672
    },
    "ComplementaryConfig": {
      "Retry" :5,
      "QueueName": "QueueTest01",
      "BrokenName": "BrokenTest01"
    }
  }

The object Config is the same object from the RabbitMq client give us -> [https://github.com/rabbitmq/rabbitmq-dotnet-client/blob/main/projects/RabbitMQ.Client/client/api/ConnectionFactory.cs ConnectionFactory].

The object [https://github.com/bteixeira691/ApolloBus/blob/master/EventBus/RabbitMQ/ComplementaryConfig.cs ComplementaryConfig], this object is just for configuration the retries and the name of the queue and broken.



