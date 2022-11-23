


Create a Kafka-admin module -

1. Add following dependencies
` <dependency>
            <groupId>com.techbytes</groupId>
            <artifactId>ed-app-config</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.kafka</groupId>
            <artifactId>spring-kafka</artifactId>
        </dependency>` 
2. Add Spring AOP RetryTemplate to check existence of topics. Refer to [RetryTemplate](https://docs.spring.io/spring-retry/docs/api/current/org/springframework/retry/support/RetryTemplate.html)


