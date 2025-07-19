# Spring Security

## 스프링 설치하기

이것만 build.gradle에 dependency로 추가해주면 동작함.

```bash
implementation 'org.springframework.boot:spring-boot-starter-security'
```

## UserDetailsServiceAutoConfiguration

## @Controller vs @RestController
- 주요 차이점은 HTTP Response Body가 생성되는 방식!

- 1) @Controller :
  - 주로 View를 반환하기 위해 사용됐었다 (ViewResolver)
  - 하지만 @ResponseBody 어노테이션으로 JSON 형태로 데이터를 반환할 수는 있음.
    - 컨트롤러를 통해 객체를 반환할때는 일반적으로 ResponseEntity로 감싸서 반환.
    - viewResolver 대신 HttpMessageConverter가 동작.
- 2) @RestController
  - @Controller에 @ResponseBody가 추가된 것.
  - 상황에 맞는 ResponseEntity로 감싸서 반환해주어야 함 (HttpStatus 제공을 위해)

   ```
    @RestController
    @RequiredArgsConstructor
    public class UserController {

        private final UserService userService;

        @GetMapping(value = "/users")
        public User findUser(@RequestParam String userName){
            return userService.findUser(userName);
        }

        @GetMapping(value = "/users")
        public ResponseEntity<User> findUserWithResponseEntity(@RequestParam String userName){
            return ResponseEntity.ok(userService.findUser(userName));
        }
    }
    ```
  
## @RequiredArgsConstructor 어노테이션을 사용한 생성자 주입
: 생성자주입의 단점은 위의 Constructor(생성자) 코드처럼 생성자를 만들기 번거롭다는 것이다.
  하지만 이를 보완하기위해 롬복을 사용하여 간단한 방법으로 생성자 주입 방식의 코딩을 할 수 있다.

- @RequiredArgsConstructor
: final이 붙거나 @NotNull 이 붙은 필드의 생성자를 자동 생성해주는 롬복 어노테이션

- 필드 주입방식을 사용한 기존 Service

````java
@Service
public class BannerServiceImpl implements BannerService {

        @Autowired
        private BannerRepository bannerRepository;
    
        @Autowired
        private CommonFileUtils commonFileUtils;
````

- @RequiredArgsConstructor 를 활용한 생성자 주입

```java
    @Service
    @RequiredArgsConstructor
    public class BannerServiceImpl implements BannerService {
    
        private final BannerRepository bannerRepository;
    
        private final CommonFileUtils commonFileUtils;
        ...
```

- @RequiredArgsConstructor를 사용하지 않으면 원래는 이렇게 생성자 주입을 해야한다

````java
    @Service
    public class BannerServiceImpl implements BannerService {
  
          private BannerRepository bannerRepository;
      
          private CommonFileUtils commonFileUtils;
      
          @Autowired
          public BannerServiceImpl(BannerRepository bannerRepository, CommonFileUtils commonFileUtils) {
              this.bannerRepository = bannerRepository;
              this.commonFileUtils = commonFileUtils;
          }
````

## 참조 링크
- [인프런 스프링 시큐리티 강의](https://www.inflearn.com/course/%EB%B0%B1%EA%B8%B0%EC%84%A0-%EC%8A%A4%ED%94%84%EB%A7%81-%EC%8B%9C%ED%81%90%EB%A6%AC%ED%8B%B0/dashboard) 
- [스프링 시큐리티 깃허브](https://github.com/keesun/spring-security-basic)
