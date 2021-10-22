To publish your message can DI the IEventBus interface.

 private readonly IEventBus _eventBus;
 public WeatherForecastController(IEventBus eventBus)
 {
      _eventBus = eventBus;
 }

Call the Publish method when you need it. 

  _eventBus.Publish(new EventFromMicroserviceA()
            {
                Message = Summaries[rng.Next(Summaries.Length)],
                Name="test01"
            });

[https://github.com/bteixeira691/ApolloBus/blob/master/Samples/RabbitMQ/MicroserviceA/Controllers/WeatherForecastController.cs Example]