# 1) 프론트에서 웹 소켓 연결 불가능 현상
cors 문제 WebSockConfig > registerStompEndpoints > setAllowedOriginPatterns 로 변경후 해결
```
    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws-stomp").setAllowedOriginPatterns("*")
                .withSockJS();
    }
```

# 2) Redis 의 읽기 힘든값 저장되는 현상
```\xac\xed\x00\x05t\x00\x03roomId``` 와 같이 저장되는 현상이 있었다. redisTemplate의 설정을 변경하여 해결하였다. 이때 의존성 주입이 필요함

참고한 사이트 https://yakolla.tistory.com/46

```
    implementation 'org.codehaus.jackson:jackson-core-asl:1.9.4'
    implementation 'org.codehaus.jackson:jackson-mapper-asl:1.9.4'
```
```

    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory connectionFactory) {
        RedisTemplate<String, Object> redisTemplate = new RedisTemplate<>();
        redisTemplate.setConnectionFactory(connectionFactory);

        redisTemplate.setKeySerializer(new StringRedisSerializer());
        redisTemplate.setValueSerializer(new Jackson2JsonRedisSerializer<>(String.class));

        redisTemplate.setHashKeySerializer(new StringRedisSerializer());
        redisTemplate.setHashValueSerializer(new Jackson2JsonRedisSerializer<>(Object.class));

        return redisTemplate;
    }
```
