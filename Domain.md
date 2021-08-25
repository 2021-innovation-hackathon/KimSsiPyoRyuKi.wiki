## 📃 도메인
****

### Account
```java
    @Id @GeneratedValue
    private Long id;

    @Column(nullable = false)
    private String nickname;

    @Column(nullable = false, unique = true)
    private String email;

    private String gender;

    private String ageRange;

    @OneToMany(mappedBy = "account", cascade = CascadeType.REMOVE)
    private Set<LikeHeart> likeHearts = new HashSet<>();
```


### Hocket
```java
    @Id @GeneratedValue
    private Long id;

    @ManyToOne
    private Account account;

    @Column(nullable = false)
    private String title;

    private String thumbnailImage;

    private String description;

    private String hocketSpot;

    @Column(nullable = false)
    private boolean isPublic;

    @Column(nullable = false)
    private boolean isRequireDate;

    @Column(nullable = false)
    private boolean isAchieved;

    private LocalDateTime createdDateTime;

    private LocalDateTime startDateTime;

    private LocalDateTime endDateTime;

    private Integer perWeeks;

    @OneToMany
    private Set<Tag> tags = new HashSet<>();

    @OneToMany(mappedBy = "bucket", cascade = CascadeType.REMOVE)
    Set<LikeHeart> likeHearts = new HashSet<>();
```

### likeHeart
```java
    @Id @GeneratedValue
    private Long id;

    @ManyToOne
    private Account account;

    @ManyToOne
    private Hocket hocket;
```


### Image
```java
    @Id @GeneratedValue
    private Long id;

    @Column(nullable = false, length = 500, unique = true)
    private String url;

    @Colum(nullable = false)
    private LocalDateTime addDateTime;

    @ManyToOne
    private Hocket hocket;
```

### Video
```java
    @Id @GeneratedValue
    private Long id;

    @Column(nullable = false, length = 500, unique = true)
    private String url;

    @ManyToOne
    private Hocket hocket;
```

### Category
```java
    @Id @GeneratedValue
    private Long id;

    @Column(nullable = false, unique = true)
    private String title;
```
> 초기 데이터 home, challenge, hobby, learning, exercise, food, culture, travel, etc

