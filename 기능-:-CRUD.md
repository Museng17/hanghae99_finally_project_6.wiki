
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

# ⚙️ 유저 피드백 개선

### 1. 피드백 

🎁 피드백 : 저장하고싶은 링크 중 `http://www.google.com` 입력 시 `http://http://www.google.com` 로 입력이 됨

🧨 문제점 : 유저가 `https://` 를 입력안했을 때 `https://` 를 붙혀주도록 했지만 유저가 `http://` 를 입력하면 `https://` 를 입력안한 걸로 처리하므로 `http://http://www.google.com` 로 처리가 되는 현상이 발생

⭐️ 해결 : 기존에는 `https://` 에 대한 체크만 해줬지만 `http://` 에 대한 체크도 진행하였습니다.
