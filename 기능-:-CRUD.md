# 조각(게시물), 모음(폴더) CRUD
#### 1. 조각, 모음 검색 및 필터(최신순, 사용자 지정순) 적용  

<details>
<summary>💻 API Request 보기</summary>
<div markdowN="1">

![화면 캡처 2022-08-01 121212](https://user-images.githubusercontent.com/81284265/182064939-f47b0f51-f1e7-4208-9aa2-b72efc56b0c0.png)


</div>
</details>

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


<br>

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

<br>

### 4. 조각에 해당되는 카테고리만 카테고리 목록에 나올 수 있도록 적용  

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


# 성능 개선 사항


