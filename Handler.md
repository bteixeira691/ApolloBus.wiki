To handle each message, you need to create a handler. You have to implement the interface [https://github.com/bteixeira691/ApolloBus/blob/master/EventBus/InterfacesAbstraction/IEventHandler.cs IEventHandler].


Example 
  public class EventFromMicroserviceAHandler : IEventHandler<EventFromMicroserviceA>
    {
        public async Task Handler(EventFromMicroserviceA _event)
        {
            string eventReceive = JsonConvert.SerializeObject(_event);
            using (System.IO.StreamWriter file = new System.IO.StreamWriter(@"..\MicroserviceB\EventMessage.txt", true))
            {
                await file.WriteLineAsync(eventReceive);
            }
        }
    }
[https://github.com/bteixeira691/ApolloBus/blob/master/Samples/RabbitMQ/MicroserviceB/Handler/EventFromMicroserviceAHandler.cs EventFromMicroserviceAHandler]
