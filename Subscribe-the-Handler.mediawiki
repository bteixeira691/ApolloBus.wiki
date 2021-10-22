The Apollo Bus need to know needs to know which handler for each message.


  public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
  {
     ...
     var eventBus = app.ApplicationServices.GetRequiredService<IEventBus>();
     eventBus.Subscribe<EventFromMicroserviceA, EventFromMicroserviceAHandler>();
     ...
  }

[https://github.com/bteixeira691/EventBus/blob/master/Samples/RabbitMQ/MicroserviceB/Startup.cs Startup]