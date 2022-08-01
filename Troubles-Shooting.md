# ⭐️ 이미지파일 확장자 체크에서 확장자를 캐치 못하는 버그 발생


<br>
<br>




📍 `문제 발생 그리고 원인 ` -  이번 소스는 OG태그를 크롤링해와 imgSrc를 추출해 S3에 저장하는 로직에서 ...는 지원하지 않습니다.라는 아래 예외처리가 되는 경우였다. 아래 소스는 원래 이미지파일을 업로드할 때 체크하던 로직인데 OG태그 src가 확장자가 없는 경우를 생각하지 못한 것이다.  

```java
    public String makeFileName(String imgSrc) {
        String attcFileNm = UUID.randomUUID().toString().replaceAll("-", "");
        String attcFileOriExt = fileExtCheck(imgSrc.substring(imgSrc.lastIndexOf(".")));
        return attcFileNm + attcFileOriExt;
    }

    public String fileExtCheck(String originalFileExtension) {
        originalFileExtension = originalFileExtension.toLowerCase();
        if (originalFileExtension.equals(".jpg") || originalFileExtension.equals(".gif")
                || originalFileExtension.equals(".png") || originalFileExtension.equals(".jpeg")
                || originalFileExtension.equals(".bmp")) {
            return originalFileExtension;
        }
        throw new RuntimeException(originalFileExtension + "는 지원하지 않습니다.");
    }
```  



<br>
<br>




📍 `해결 방안` -   
기존에 파일 및 og태그 이미지src의 이름을 재설정 과정에서 확장자를 체크하는데   
og태그에서 크롤링해오는 경우 아래처럼 확장자 체크를 하지않고 파일이름만 재구성만 하는 방식을 해결하였다.  
```java
    public String makeFileName() {
        String attcFileNm = UUID.randomUUID().toString().replaceAll("-", "");
        return attcFileNm + ".png";
    }
```

<br>
<br>



📍 `트러블 슈팅에서 배운점`  

사실 og태그를 s3에 저장하는 로직을 구성할 때 이런 에러가 발생할 것 같다는 생각이 들긴했어서 바로 에러가 어디서 발생했는지 알게되었던거 같다. 그리고 코딩하면서 갑작이 걱정같은게 가끔식 머리속에서 스쳐가는데 그 부분이 다시 한번 짚고 넘어가 이런 버그를 방지해야겠다.



***
<br>
<br>
<br>
<br>

# ⭐️ List 순회 중 만난 ConcurrentModificationException 에러
📍  `에러 발생한 배경`  

아래의 테스트코드는 originStringList에 A~E가 문자열로 저장되어있다. originStringList를 for-loop를 사용해 특정 값을 제거하는 로직에서 에러가 발생했다.    
* 실제 비지니스로직에서도 DB에서 전체리스트를 불러와 특정값을 제거하는 로직에서 같은 에러가 발생했다.

```java
class Scratch {

    public static void main(String[] args) {
        List<String> originStringList = new ArrayList<>();// 전체 리스트
        originStringList.add("A");
        originStringList.add("B");
        originStringList.add("C");
        originStringList.add("D");
        originStringList.add("E");

// 반복문을 이용하여 지우고 싶은 리스트를  전체리스트에서 찾아 삭제
for (String target : originStringList) {
            if (target.equals("B")) {
                originStringList.remove(target);
            }
        }
    }
}
```

📍 `에러 발생`

위 테스트코드를 진행하면 아래와 같은 에러가 발생한다.  
실제 비지니스 로직에서 같은 에러가 발생했다.  

```java
Exception in thread "main" java.util.ConcurrentModificationException
	at java.util.ArrayList$Itr.checkForComodification(ArrayList.java:911)
	at java.util.ArrayList$Itr.next(ArrayList.java:861)
	at Scratch.main(scratch_5.java:19)
```  


<br>
<br>





📍  `에러 원인`  

해당 Exception 은 대부분 Collection 객체에 remove 메소드 호출 시 발생을 하는데 문제는 for loop에서 순회하면서 요소를 삭제하기 때문에, Index가 변경되어 일부 요소는 순회하지 않을 수 있습니다. List에서 문제가 발생할 수 있는 것을 감지하여 ConcurrentModificationException를 발생시킬 수 있다는 것이다.  


<br>
<br>




📍  `해결 방안`  

아래 코드느 List를 순회시키는 것이 아니라 iterator 타입으로 만들어 주고 iterator를 소모시켜 삭제하는 과정이다.  

```java
public static void main(String[] args) {
    List<String> originStringList = new ArrayList<>();// 전체 리스트
    originStringList.add("A");
    originStringList.add("B");
    originStringList.add("C");
    originStringList.add("D");
    originStringList.add("E");

// iterator를 사용해 B에 해당되면 iterator의 메소드 remove를 사용한다.
for (Iterator<String> iterator = originStringList.iterator(); iterator.hasNext();){
        String target = iterator.next();
        if(target.equals("B")){
            iterator.remove();
        }
    }
    System.out.println(originStringList);//[A, C, D, E]
}
```

<br>
<br>



📍  `iterator를 삭제하는데 originStringList가 삭제가 되는건지 의문이 남을 수 있을 것이다.`  

아래 코드는 iterator의 next의 HashCode 와 List의 "B" 의 hashCode가 같기 때문에 iterator를 삭제하더라도 List의 B가 삭제되는 것이다. **즉, List를 iterator로변환 하더라도 복사가 되는 것이 아니라 참조가 되는 것이다.**

```java
for (Iterator<String> iterator = originStringList.iterator(); iterator.hasNext();){
    String target = iterator.next();
    if(target.equals("B")){

        System.out.println(System.identityHashCode(target));
         // iterator 의 target HashCode : 565760380

        System.out.println(System.identityHashCode(originStringList.get(1)));
          //List의 B HashCode : 565760380

    }
}
```

<br>
<br>


📍  `이 문제를 통해 배운점`  

<br>
<br>

- iterator는 잘 안써왔기엔 깊게 모르고 있었다 하지만 이번기회에 iterator에 대해 공부하게 되었다.
- List의 remove(Object) 메소드가  fastRemove(int)를 호출하고 있는데  remove  Count를 증가를 시키고, System.arraycopy를 통해 remove할 데이터가 위치한 곳에 index+1부터 마지막까지 남은 데이터를 copy하고 해당 List의 맨 끝부분의 데이터를 null로 바꾸게 된다는 것을 알게 되었다.
- 라이브러리를 뜯어볼 수 있는 용기가 생겼다.


