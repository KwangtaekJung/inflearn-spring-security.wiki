### 스프링 시큐리티 커스터마이징: JPA 연동

- JPA와 H2 의존성 추가
  - 보다 자세한 내용은 “스프링 데이터 JPA” 강좌를 참고하세요.
```xml
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
	<groupId>com.h2database</groupId>
	<artifactId>h2</artifactId>
	<scope>runtime</scope>
</dependency>
```

- Account 클래스
```java
@Entity
public class Account {

    @Id @GeneratedValue
    private Integer id;

    @Column(unique = true)
    private String username;

    private String password;

    private String role;
```



- AccountRepository 인터페이스
```java
public interface AccountRepository extends JpaRepository<Account, Integer> {
    Account findByUsername(String username);
}
```

- AccountSerivce 클래스 implements UserDetailsService
  - 반드시 JPA 구현체를 사용한 DB에 사용자 정보가 들어 있어야 하는 것은 아니다.
```java
@Service
public class AccountService implements UserDetailsService {

    @Autowired
    AccountRepository accountRepository;

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        Account account = accountRepository.findByUsername(username);
        if (account == null) {
            throw new UsernameNotFoundException(username);
        }

        return User.builder()
                .username(account.getUsername())
                .password(account.getPassword())
                .roles(account.getRole())
                .build();
    }
}
```

- 스프링 시큐리티는 특정 패스워드 패턴을 요구한다.
  - {noop}123
  - 부합하지 않을 경우 Exception 발생함. 
    - `java.lang.IllegalArgumentException: There is no PasswordEncoder mapped for the id "null"`

- 해결한 문제
  - 패스워드가 코드에 보이지 않는다.
  - DB에 들어있는 계정 정보를 사용할 수 있다.

- 새로운 문제
  - “{noop}”을 없앨 수는 없을까?
  - 테스트는 매번 이렇게 해야 하는건가?
