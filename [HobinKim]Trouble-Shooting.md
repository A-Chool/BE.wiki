### 1) 프론트에서 웹 소켓 연결 불가능 현상
cors 문제 WebSockConfig > registerStompEndpoints > setAllowedOriginPatterns 로 변경후 해결
```
    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws-stomp").setAllowedOriginPatterns("*")
                .withSockJS();
    }
```

### 2) Redis 의 읽기 힘든값 저장되는 현상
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

### 3) Redis에 저장된 마지막 ChatMessage 불러오기
채팅방 목록을 불러올 때, 프론트에 전달 해주는 과정에서 마지막 채팅 내역까지 같이 내려주기 위해 ChatRoomDto에 lastMessage 추가해려 했으나
```
java.lang.ClassCastException: java.util.LinkedHashMap cannot be cast to com.RoutineGongJakSo.BE.chat.model.ChatMessage
```
형변환 Error Log Message가 계속 떠서 Type을 변환
```
    public class ChatRoomDto {

        public String roomId;
        public String name;
        public Object lastMessage; // public ChatMessage lastMessage 에서 에러떠서 바꿈
    }
```

### 4) SSE 
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/d964283b-5a0e-4b7b-b5b7-b81b2007a850/%E1%84%8E%E1%85%A6%E1%84%8F%E1%85%B3%E1%84%8B%E1%85%B5%E1%86%AB_%E1%84%91%E1%85%A6%E1%84%8B%E1%85%B5%E1%84%8C%E1%85%B5.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220606%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220606T072324Z&X-Amz-Expires=86400&X-Amz-Signature=d6d7aa0ae98c0b32bab9ee09c181ea19562e11185cefdbaa1ca904c9600372ca&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22%25E1%2584%258E%25E1%2585%25A6%25E1%2584%258F%25E1%2585%25B3%25E1%2584%258B%25E1%2585%25B5%25E1%2586%25AB%2520%25E1%2584%2591%25E1%2585%25A6%25E1%2584%258B%25E1%2585%25B5%25E1%2584%258C%25E1%2585%25B5.png%22&x-id=GetObject)
체크인 페이지에서 온라인 / 오프라인 확인을 위해 3분마다 클라이언트에서 서버로 pull Request 를 보냄 -> 비효율 적이라 판단.

체크인 페이지에 들어올 때 subscribe, 체크인 / 체크 아웃이 눌릴 때 마다 구독자들에게 event 발행 -> 누른 유저의 정보를 보냄

```
    @GetMapping(value = "/api/subscribe/{id}" , produces = "text/event-stream")
    public SseEmitter subscribe(@PathVariable String id) {
        SseEmitter emitter = new SseEmitter(timeout);
        CLIENTS.put(id, emitter);

        emitter.onTimeout(() -> CLIENTS.remove(id));
        emitter.onCompletion(() -> CLIENTS.remove(id));
        return emitter;
    }

    @Async
    public void publishCheckIn(CheckIn checkin, boolean lateCheck) {
        log.info("publishCheckIn");
        log.info("userName : {}", checkin.getUser().getUserName());
        Set<String> deadIds = new HashSet<>();

        CLIENTS.forEach((id, emitter) -> {
            try {
                emitter.send(new SseDto.CheckInResponse(checkin, lateCheck), MediaType.APPLICATION_JSON);
            } catch (Exception e) {
                deadIds.add(id);
                log.warn("disconnected id : {}", id);
            }
        });

        deadIds.forEach(CLIENTS::remove);
    }

    @Async
    public void publishCheckOut(User user) {
        log.info("publishCheckOut");
        log.info("userName : {}", user.getUserName());
        Set<String> deadIds = new HashSet<>();

        CLIENTS.forEach((id, emitter) -> {
            try {
                emitter.send(new SseDto.CheckInResponse(user), MediaType.APPLICATION_JSON);
            } catch (Exception e) {
                deadIds.add(id);
                log.warn("disconnected id : {}", id);
            }
        });

        deadIds.forEach(CLIENTS::remove);
    }
```

### 5) 신규 유저 가입 알림 기능 추가
서비스 특성상 신규 유저가 가입을 하게 되면 팀을 배정받아야 정상적으로 서비스를 이용 할 수 있다.

하지만 신규 유저가 가입 하기만을 계속 기다릴 수는 없기 때문에, 신규 가입을 하게 되면 Slack에 메시지가 오게끔 설정
![image](https://user-images.githubusercontent.com/40729223/172115788-c3d7460a-5d2e-4f5a-adbe-479031daaeb7.png)

```
@Slf4j
@Component
public class SlackAlert {

    @Value("${logging.slack.webhook-uri}")
    private String slackUrl;

    public void joinAlert(User user) {
        log.info("joinAlert");
        HttpHeaders headers = new HttpHeaders();

        headers.add("Content-type", "application/json; charset=utf-8");

        JSONObject jsonObject = new JSONObject();
        jsonObject.put("text", user.getUserName() + " 신규회원 가입 " + new DateTime());
        String body = jsonObject.toString();

        HttpEntity<String> requestEntity = new HttpEntity<>(body, headers);
        RestTemplate restTemplate = new RestTemplate();

        ResponseEntity<String> responseEntity = restTemplate.exchange(slackUrl, HttpMethod.POST, requestEntity, String.class);

        HttpStatus httpStatus = responseEntity.getStatusCode();
        int status = httpStatus.value();
        String response = responseEntity.getBody();
    }
}
```