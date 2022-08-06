
# 📍 조각(게시물), 모음(폴더) CRUD  

### 1. 조각, 모음 검색 및 필터(최신순, 사용자 지정순) 적용
<details>
<summary>💻 API Request 보기</summary>
<div markdowN="1">

![화면 캡처 2022-08-01 121212](https://user-images.githubusercontent.com/81284265/182064939-f47b0f51-f1e7-4208-9aa2-b72efc56b0c0.png)


</div>
</details>

![화면 캡처 2022-08-01 152215](https://user-images.githubusercontent.com/81284265/182085683-9a49fd82-9610-470a-97d7-ed5fef9339b2.png)

***

<br>

### 2. 조회시 Pageable를 통해 페이징 적용


<details>
<summary>💻 코드 보기</summary>
<div markdown="1">       

```java
    @PostMapping("/boards/{userId}/{folderId}/{keyword}")
    public MessageResponseDto moum(@RequestBody List<FolderRequestDto> folderRequestDtos,
                                   @PathVariable String keyword,
                                   HttpServletRequest request,
                                   @PageableDefault(size = 20, sort = "createdDate", direction = Sort.Direction.DESC) Pageable pageable,
                                   @PathVariable Long folderId,
                                   @PathVariable Long userId) {
        return boardService.moum(folderRequestDtos, keyword, request, pageable, folderId, userId);
    }
```

</div>
</details>

![더보기](https://user-images.githubusercontent.com/81284265/182088279-0ccd7ccb-040f-4b15-afa8-43cc6d097101.png)


<br>

***

### 3. 조각, 모음 정렬 순서를 사용자가 직접 순서를 정렬할 수 있도록 적용


<details>
<summary>💻 코드 보기</summary>
<div markdown="1">   
    
```javascript
    @Modifying
    @Query(
            "update Board b " +
               "set b.boardOrder = b.boardOrder +1 " +
             "where b.boardOrder < ?1 " +
               "and ?2 <= b.boardOrder " +
               "and b.folder.id = ?3"
    )
    void updateOrderSum(Long beforeOrder, Long afterOrder, Long folderId);
      
    @Modifying
    @Query(
            "update Board b " +
               "set b.boardOrder = b.boardOrder -1 " +
             "where b.boardOrder > ?1 " +
               "and ?2 >= b.boardOrder " +
               "and b.folder.id = ?3"
    )
    void updateOrderMinus(Long beforeOrder, Long afterOrder, Long folderId);
```

</div>
</details>

![ezgif com-gif-maker](https://user-images.githubusercontent.com/81284265/182087947-20a638d4-abbd-4437-a21f-fef3711b1d5c.gif)

***

<br>

__4. 조각에 해당되는 카테고리만 카테고리 목록에 나올 수 있도록 적용__  


<details>
<summary>💻 코드 보기</summary>
<div markdown="1">       

```java
    @Query("SELECT DISTINCT(b.category) FROM Board b WHERE b.users.id = ?1 and b.folder.id = ?2 and b.status in ?3")
    List<CategoryType> findCategoryByUsersIdAndFolderId(Long id,
                                                        Long folderId,
                                                        List<DisclosureStatusType> disclosureStatusTypes);
```

</div>
</details>

![ezgif com-gif-maker (1)](https://user-images.githubusercontent.com/81284265/182090020-4eee61e9-895c-40ed-99b8-bdbaff213962.gif)


<br>
<br>
<br>

# ⚙️ 성능 개선 사항

__1. DB에서 COUNT(*) 를 안쓰기 위해 테이블 컬럼에 count를 세는 컬럼 생성__  

<details>
<summary>💻 자세히 보기 </summary>
<div markdown="1">       

![User](https://user-images.githubusercontent.com/81284265/182078511-1d45845b-1c0a-49e6-890e-eb91aa53da0b.png)
```java 
        // 실제 board 생성 및 foler가 생성시 user의 cnt 에 +1 를 해준는 로직
        Users findUser = userinfoHttpRequest.userFindByToken(request);
        findFolder.updateBoardCnt(findFolder.getBoardCnt() + 1);
        findUser.updateBoardCnt(findUser.getBoardCnt() + 1);
```

***


![화면 캡처 2022-08-01 143033](https://user-images.githubusercontent.com/81284265/182078515-67914d25-9b07-457f-9286-ef06cefc8cbd.png)
```java
  // folder 안에서 게시물이 생성되었을 때 boardCnt에 +1를 해주는 로직
  Folder folder = findFolder(
                boardRequestDto.getFolderId(),
                request
  );
  folder.setBoardCnt(folder.getBoardCnt() + 1);

```


</div>
</details>

<br>

__2. 벌크성 수정 쿼리로 반복된 쿼리 제거__  

<details>
<summary>💻 코드 보기</summary>
<div markdown="1">       

```java
    // 폴더 및 게시글의 order를 변경할 때 일어나는 쿼리입니다.
    @Modifying
    @Query("update Board b set b.boardOrder = b.boardOrder +1 where b.boardOrder < ?1 and ?2 <= b.boardOrder and  b.folder.id = ?3")
    void updateOrderSum(Long beforeOrder, Long afterOrder, Long folderId);

    @Modifying
    @Query("update Board b set b.boardOrder = b.boardOrder -1 where b.boardOrder > ?1 and ?2 >= b.boardOrder and  b.folder.id = ?3")
    void updateOrderMinus(Long beforeOrder, Long afterOrder, Long folderId);

    @Modifying
    @Query("update Folder f set f.folderOrder = f.folderOrder +1 where f.folderOrder < ?1 and ?2 <= f.folderOrder ")
    void updateOrderSum(Long beforeOrder, Long afterOrder);

    @Modifying
    @Query("update Folder f set f.folderOrder = f.folderOrder -1 where f.folderOrder > ?1 and ?2 >= f.folderOrder ")
    void updateOrderMinus(Long beforeOrder, Long afterOrder);


```

</div>
</details>

<br>

__3. 첫번째 n+1 개선 fetch전략__
- 조회한 변수를 return 해주지 않거나 조회한 객체만 사용한다면 fetch = FetchType.LAZY 를 사용하여 n+1를 개선함
<details>
<summary>💻 코드 보기</summary>
<div markdown="1">     

```java
    @ManyToOne(fetch = FetchType.LAZY)
    private Users users;
```
  
</div>
</details>

<br>
  
__4. 두번째 n+1 개선 @EntityGraph 으로 Fetch Join 사용__  
  
- 조회한 객체를 리턴해주거나 n+1가 일어난다면 @EntityGraph 으로 Fetch Join을 사용한다.
<details>
<summary>💻 코드 보기</summary>
<div markdown="1">     

<br>

- 자주 사용하는 EntityGraph이므로 NamedEntityGraph로 정의를 해준다.  

```java
@Entity
@NamedEntityGraph(name = "Board.fetchUser", attributeNodes = @NamedAttributeNode("users"))
public class Board extends TimeStamp {
    ....
}
```

<br>

- n+1가 아닌 join쿼리를 진행하도록 EntityGraph를 사용하여 fetch join 사용  

```java
    @EntityGraph("Board.fetchUser")
    List<Board> findById();
```


- n+1 문제 개선으로 속도 개선 자료입니다.  


![개선 후](https://user-images.githubusercontent.com/81284265/183238349-e1bd5861-7fc0-485b-ba53-9acbd7042087.png)
  
</div>
</details>


  
</div>
</details>







<br>
<br>
<br>

# ⚙️ 유저 피드백 개선

### 1. 피드백 

🎁 피드백 : 저장하고싶은 링크 중 `http://www.google.com` 입력 시 `http://http://www.google.com` 로 입력이 됨

🧨 문제점 : 유저가 `https://` 를 입력안했을 때 `https://` 를 붙혀주도록 했지만 유저가 `http://` 를 입력하면 `https://` 를 입력안한 걸로 처리하므로 `http://http://www.google.com` 로 처리가 되는 현상이 발생

⭐️ 해결 : 기존에는 `https://` 에 대한 체크만 해줬지만 `http://` 에 대한 체크도 진행하였습니다.
