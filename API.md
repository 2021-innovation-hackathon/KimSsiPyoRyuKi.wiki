## url : https://hocket-server.herokuapp.com
***

## API
### 📌  로그인 : POST "/login" 
***
#### [params : String]
> - String token;
#### [return : ResponseEntity] 
> - 유효하지 않은 토큰 : ResponseEntity.badRequest()
> - 없는 계정 : ResponseEntity.notFound()
> - 이메일 비동의 : ResponseEntity.badRequest()
> - 성공 : ResponseEntity.ok() 

### 📌  로그아웃:  POST "/logout" [params : String]
***
> - String token
> > [return : ResponseEntity] 
> > - 성공 : ResponseEntity.ok() 

### 📌 가입 : POST "/sign-up" 
****
#### [params : String]
> - String token;
> - 이메일 동의, 이름 동의, 연령대 동의

#### [return : ResponseDto] 
> - 성공 : ok()

> - 존재하는 이메일 : BadRequest  
> - 연령대 동의가 안됨 : BadRequest
> - 닉네임 동의가 안됨 : BadRequest
> - 이메일 동의가 안됨 : BadRequest

# 📌 가입 여부 확인
***
#### [params : String]
> - String token;

#### [return : ResponseDto]
> - 가입 : ok
> - 미가입 : NodFound
 

### 📌  계정 정보 받기 : GET "/account/info/{token}"  
****
#### [params : String]
> - String token;

#### [return : JSON]
- 성공 :
```java
    private Long id;
    private String nickname;
    private String email;
    private String name;
    private String gender;
    private Integer age;
    private String profileImage;
``` 
- token에 해당하는 계정 없음 : NotFound

### 📌 Hocket 추가하기 : POST "/hacket/create"
***
#### [params : JSON]
```java
    @NotBlank
    private String token;

    @NotBlank
    private String title;

    @NotBlank
    private boolean isPublic;

    @NotBlank
    private boolean isAchieved;

    @NotBlank
    private boolean isRequireDate;

    private LocalDateTime startDateTime;

    private LocalDateTime endDateTime;

    private Integer perWeeks;

    private MultipartFile thumbnailImage;

    private String description;

    private String hocketSpot;

    private Set<String> categoryTitles;

```
#### [return : ResponseEntity] 
> - 성공 : ok()
> - 유효하지 않은 토큰,가입 되지 않은 회원: badRequest 


### 📌 사용자의 간단한 하켓 정보 리스트 : GET "/hocket/simpleList" 
****
#### [params : String]
> - String token

#### [return : JSON]
```java
    @NotBlan
    Long id;

    @NotBlank
    private String title;

    @NotBlank
    private int numberOfHearts;

    private LocalDateTime startDateTime;

    private LocalDateTime endDateTime;

    private int perWeeks;
```
- 날짜 지정 x 이면 DateTime == null , perWeeks ==0


### 📌 하켓 갤러리 이미지 리스트 : GET "/hocket/images"
****
#### [params : JSON]
> - @NotBlank String token;
> - @NotBlank String hocketId;

#### [return : List<ImageDto>] *OrderByaddDateTimeDesc
> - ImageDto :
> > - String url
> > - LocalDateTime addDateTime

- 토큰 유효하지 않거나, 요청 사용자와 하켓 생성자가 일치하지 않아도 null 반환.

### 📌 하켓에 이미지 추가 : POST "/hocket/addImage"
***
#### [params : JSON]
> - @NotBlank String token;
> - @NotBlank String hocketId;
> - @NotBlank MultipartFile image;

#### [return : ResponseEntity]
> - 유효하지 않은 토큰, 생성자와 일치하지 않음 : badRequest()
> - 성공 : ok()

### 📌 하켓 상세 정보 : GET "/hocket/details"
***
#### [params : String]
> - String hocketId;

#### [return : JSON]
```java
    private String title;

    private String description;

    private String hocketSpot;

    private boolean isPublic;

    private boolean isRequireDate;

    private boolean isAchieved;

    private LocalDateTime createdDateTime;

    private LocalDateTime startDateTime;

    private LocalDateTime endDateTime;

    private int perWeeks;

    private int numberOfHearts;

    private List<String> categoryTitles = new ArrayList<>();
```

### 📌 위시 리스트에 하켓 추가 : POST "/likeHeart/add"
***
#### [params : JSON]
> - @NotBlank String token;
> - @NotBlank Long hocketId;

#### [return : ResponseEntity]
> - 토큰이 올바르지 않거나 계정 없음 : BadRequest()
> - 성공 : ok() 


### 📌 카테고리 하켓 리스트 : GET "/hocket/category"
***
#### [params : String]
> - String category;

#### [return : List<Dto>]
- Dto
```java
    private String title;

    private String thumbnailImage;

    private int numberOfHearts;
``` 