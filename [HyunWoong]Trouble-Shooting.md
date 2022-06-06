## 1) 클라이언트에서 Header에 Token을 실어 보내줄 때, 토큰은 잘 받아와 지는데 UserImpl 값이 null로 나오는 현상
→ 초반 WebSecurityConfig 설정시, 모든 요청에 대한 허용으로 설정해 놓은게 문제점<p>
→ Security 구조상 1차적으로 JwtAuthFilter 를 거치면서, 토큰의 유효성과 정보를 받아 UserImp에 저장하는데 모든 요청이 허용되어 있어서 Filter를 거치지 않아 null 값으로 나옴<p>
→ 권한 설정을 로그인과 회원가입 부분만 허용하는 것으로 변경<p>

## 2) 소셜 로그인 구현시 처음 로그인 할 때 에러 로그가 찍히고, 그 다음부터 로그인 할 땐 에러 없이 잘 작동 됨<p>
→ 코드 작성시 if문으로 처음 로그인 하는 유저의 경우 강제 회원가입과 로그인을 하라는 조건문이 있는데 if문 마지막에 return 값을 안 써줘서 발생한 오류<p>
→ return 값으로 해당 유저의 정보를 던져줌으로써 오류 해결<p>
```
  if (findKakao == null) {
            //회원가입
            //username = kakaoNickname
            String nickName = kakaoUserInfoDto.getUserName();

            //password : random UUID
            String password = UUID.randomUUID().toString();
            String encodedPassword = passwordEncoder.encode(password);
            // email : kakao email
            String email = kakaoUserInfoDto.getEmail();

            User kakaoUser = User.builder()
                    .userName(nickName)
                    .userEmail(email)
                    .kakaoId(kakaoId)
                    .userPw(encodedPassword)
                    .userLevel(0)
                    .build();

            repository.save(kakaoUser);
            return kakaoUser;
        }
```

## 3) 소셜 로그인 구현 후 프론트와 합칠 때, 404 에러 발생<p>
→ redirect_uri 주소가 프론트와 맞지 않아 발생<p>
→ redirect_uri 주소를 8080에서 3000으로 변경<p>

## 4) 체크인 페이지 구현 중 타이머가 초기화 되는 시간이 익일 오전 5시까지인데, 캘린더를 쓰면서 해당 조건문을 어떻게 맞춰야 할지 어려움<p>
→ 1차 시도) String → Data 로 변환해서 if문에 부등호로 비교해 보려함 → 부등호가 먹히질 않아서 실패<p>
→ 2차 시도) 시간을 초로 쪼개서 비교해보려 함 →  결국 날짜도 같이 비교되어야하기 때문에 조건문이 완벽하지 않아 실패<p>
→ 3차 시도) Date Class에서 제공하는 compareTo()메소드를 이용하여 비교 → 인자보다 미래, 혹은 과거인지를 비교함으로써 조건문 완성 성공!<p>
Date Class를 많이 다뤄본 적이 없어 이런 메소드를 제공하는 줄 몰랐다. 조금 멀리 돌아오긴 했지만, 덕분에 새로운 지식들을 많이 배울 수 있어 한층 더 발전 한 것 같아 만족한다.
```
 //compareTo() > 0 : 인자보다 미래
        //compareTo() < 0 : 인자보다 과거
        //compareTo() == 0 : 인자와 같은 시간
        if (today.compareTo(setDay) < 0){
            today.add(Calendar.DATE, -1); //오전 5시보다 과거라면, 현재 날짜에서 -1
        }
```
## 5) Admin 페이지 기능 구현시 팀을 삭제 할 때, 팀 삭제가 안되던 문제<p>
→ 연관관계 매핑시, 외래키 주인 설정 누락<p>
→ 다대일 중 '다'에 해당하는 테이블을 외래키 주인으로 설정하고, '일'인 테이블에 mappedBy를 사용하여 연관관계의 주인을 명시<p>
→ 연관관계의 주인이 아닐 경우라도, 정보를 삭제 할 수 있게 cascade = CascadeType.REMOVE를 같이 사용함으로써 문제 해결
```
    @OneToMany(mappedBy = "weekTeam", cascade = CascadeType.REMOVE)
    private List<Member> memberList;
```

## 6) Calendar 사용시, LocalDate.now 기준으로 달력 설정시 시간 오류<p>
→ 년, 월, 일, 시간별로 하나씩 뽑을 땐 정상 값이 뽑히지만, 하나로 합쳐진 값을 뽑을 땐 현재 시간과 다르게 표기 됨
→ 각 각 하나씩 뽑아서 string 으로 바꾸고, 바꾼 string들을 하나로 합치고, 다시 date 타입으로 포맷 후 캘린더 셋팅
```
    ZonedDateTime nowSeoul = ZonedDateTime.now(ZoneId.of("Asia/Seoul"));

    //String yyyy-MM-dd HH:mm:ss 형식으로 return; 현재 시간
    public String sumDateTime(){
        String nowYear = String.valueOf(nowSeoul.getYear());
        String nowMonth = String.valueOf(nowSeoul.getMonthValue());
        String nowDay = String.valueOf(nowSeoul.getDayOfMonth());
        String nowTime = nowSeoul.format(DateTimeFormatter.ofPattern("HH:mm:ss"));
        return nowYear+ "-" + nowMonth+ "-" + nowDay+ " " + nowTime;
    }

        Calendar today = checkInValidator.todayCalender(date); //현재 시간 기준 날짜
        String sumDateTime = checkInValidator.sumDateTime(); //String yyyy-MM-dd HH:mm:ss 현재시간
        Date nowFormatter = formatter.parse(sumDateTime); //Date 형식으로 포맷
        today.setTime(nowFormatter);
```
 ## 7) SSL 인증서 발급시 오류와 발급받은 인증서로 배포시 443포트 에러<p>
### 인증서 발급 오류<p>
→ Nginx를 사용해서 인증서를 발급 받으려고 했으나, 실패<p>
→ Let's Encrypt를 활용해서 인증서를 받기 시도<p>
→ 계속 오류가 떠서 한참 헤맸지만, 구글링과 동기들께 물어물어 8080포트 포위딩을 하면 안된된다는 결론에 도달함<p>
→ 포트포워딩을 안 한 상태로 발급 진행시 인증서 발급 성공<p>

### 발급된 인증서가 있는 디렉토리로 접근불가<p>
→ 파일질라로 발급된 인증서가 있는 곳으로 접근하려 했지만, 권한 문제로 접근이 불가함<p>
```
sudo chmod -R 777 파일경로
````
를 사용함으로서 문제 해결<p>

### application.yml 에서 port 를 443으로 설정 후 빌드, 배포시 배포 에러<p>
```
sudo su
```
위의 명령어를 친 후 배포함으로써 성공!<p>

자세한 내용 정리는 블로그<p>
[https://woong0926.tistory.com/36](https://woong0926.tistory.com/36)

 ## 8) 배포시 체크인/체크아웃 페이지 시간 고정 문제<p>
여기서 정말 많이 당황스러웠다. 배포후 체크인 체크아웃을 찍었을 때 시간이 배포 시간으로 고정되는 현상.. <p>
밤새 로그를 하나 하나 다 찍어 본 끝에 결국 답을 얻어 낼 수 있었다. 우선 리팩토리 한 부분이 문제였고, ZonedDateTime을 모든 메소드에서 반복적으로 사용해 클래스의 멤버변수로 선언해서 사용했었는데, 그렇게하니 시간이 매 번 새롭게 찍히는게 아니라 처음 서버가 배포 됐을 때의 시간이 고정되어 찍히고 있던 거였다.<p>

→ 상단의 멤버변수로 선언한 ZonedDateTime을 지우고, 각 메소드마다 새롭게 선언해줌으로써 해당 이슈를 해결할 수 있었다. <p>

 ## 9) EC2 프리티어 Server에서 Jenkins 구현시 자꾸 Server가 죽는 문제<p>
프리티어 서버로 감당하기엔 Jenkins이 너무 헤비 했던게 원인<p>
→ 프리티어 서버에서 swap 메모리를 할당해줌으로써 해결<p>
→ 프리티어 EC2 기본 RAM이 1GB 여서, 2GB(128 MB * 16) swap 파일을 만들어 할당해 줌<p>

```
sudo dd if=/dev/zero of=/swapfile bs=128M count=16
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
sudo swapon -s
sudo vi /etc/fstab
/swapfile swap swap defaults 0 0
```

## 10) Jenkins 로 CI/CD 구현시 GitHub Webhook 를 연동해 구현하였는데 이 때, gitignore 가 적용된 파일들을 어떻게 가져 올 것인가에 대한 문제 <p>
→ 직접 Jenkins Server 의 Container 로 파일을 밀어넣음으로써 해결<p>
→ 완벽한 트러블 슈팅은 아니지만, gitignore 해 놓은 파일들은 주로 노출되면 안되는 키 값들이 들어있으므로 소규모 프로젝트에서는 자주 바뀌지 않음<p>
```
//호스트에서 컨테이너로 파일 전송하기
/home/ubuntu/java 파일을 jenkins 컨테이너의 /home/workspace/main 디렉토리에 옮기고 싶으면

//예제
sudo docker cp /home/ubuntu/java jenkins:/home/workspace/main

//컨테이너에서 호스트로 파일 전송하기
// jenkins 컨테이너의 /home/workspace/main/java 파일을 /home/ubuntu 디렉토리로 옮기고 싶은 경우 
sudo docker cp containerName:/path/filename /path/

//예제
sudo docker cp jenkins:/home/workspace/main/java /home/ubuntu
```
자세한 내용은 블로그에 정리해뒀다.<p>
https://woong0926.tistory.com/52 

## 11) 연관관계를 갖고 있는 테이블을 조회시 N+1 문제가 발생 <p>
→ QueryDsl fetchJoin() 을 사용해 해결<p>

```
public class AnalysisRepositoryImpl implements AnalysisRepositoryCustom {
    private final JPAQueryFactory queryFactory;

    public AnalysisRepositoryImpl(EntityManager em) {
        this.queryFactory = new JPAQueryFactory(em);
    }

    public List<Analysis> findByAnalysisWithUser(User user) {
        return queryFactory
                .selectFrom(QAnalysis.analysis)
                .join(QAnalysis.analysis.user, QUser.user)
                .fetchJoin()
                .where(QAnalysis.analysis.user.eq(user))
                .fetch();
    }
}
```

## 12) 달이 바뀌는 구간에서 통계 페이지에 값이 제대로 가공되어 전달되지 않는 오류 <p>
<p> 원인) </p>
<p> 날짜를 String 형태로 저장하고, if 문으로 날짜 값을 비교 했을 때  DB에서 불러온 월에 해당하는 값이 "05" 이고, 비교하려는 값이 "5" 였기 때문에 0의 유무에 차이로 if 문이 제대로 조건을 걸러주지 못함 </p>


<p> Solution) </p>
<p> 처음엔 월에 해당하는 값에 0이 있으면 해당 값을 replace 로 없애려고 했지만, 10월의 경우 0이 삭제되면 안되고 인덱스 위치로 앞에 0이있을 때 삭제하는 조건을 추가하면 코드가 너무 지저분해질 것 같아 다른 방법을 고민했다.</p>

<p> 그래서 앞에 0이 붙는게 문제라면, 간단하게 String 형태를 int 형으로 변환해서 비교하기로 했다. int 형으로 변환하면 앞자리에 붙은 0은 자동으로 사라지기 때문이다.
다행히 해당 방법을 적용한 로직은 아무런 오류 없이 잘 작동하는 걸 확인 할 수 있었다. </p>

```
//본인 일별 공부시간
        for (int i = 1; i <= lastDay; i++) {
            int getDay = i;

            String day ="";
            String getString = getDay + ":" + "0";
          
            for (Analysis find : targetUser) {
                String[] getDate = find.getDate().split("-");

                if (getDay == Integer.valueOf(getDate[2]) && getM == Integer.valueOf(getDate[1])) {
                    log.info("====확인{}=======", getDate[1]);
                    String[] getDaySum = find.getDaySum().split(":");
                    Long getNum = Long.valueOf(getDaySum[0]);
                    getString = getDay + ":" + String.valueOf(getNum);
                }
            }
            getMyTotal.add(getString);
        }
```
