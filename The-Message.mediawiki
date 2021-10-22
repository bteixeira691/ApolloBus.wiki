To publish a message your message needs to inherit from the Event class.

[https://github.com/bteixeira691/ApolloBus/blob/master/EventBus/Events/Event.cs The Event Class]

    public class Event
    {
        public Event()
        {
            Id = Guid.NewGuid();
            CreationDate = DateTime.UtcNow;
        }
        [JsonConstructor]
        public Event(Guid id, DateTime createDate)
        {
            Id = id;
            CreationDate = createDate;
        }
        [JsonProperty]
        public Guid Id { get; private set; }
        [JsonProperty]
        public DateTime CreationDate { get; private set; }
    }


An Example

[https://github.com/bteixeira691/ApolloBus/blob/master/Samples/RabbitMQ/MicroserviceB/Event/EventFromMicroserviceA.cs Example from RabbitMQ Samples]