```swift
struct Session {
    let id: UUID
    let counselor: CounselingCharacter
    let title: String
    ...
    let images: [Data]
}
```
새롭게 추가될 사진 기능을 위해 일기 데이터 모델에 이미지 데이터 배열을 추가하였고, 이를 보여주는 cell을 구현하였습니다.<br>

<br>

https://github.com/user-attachments/assets/4ad5299a-df34-467a-9233-e871f5846362

고해상도 이미지 데이터를 가지는 많은 양의 데이터가 있는 상황을 테스트하기 위해서, 디버그 모드를 제작하였습니다.<br>
디버그 세팅을 하게 되면 공개 API에서 받아온 994개의 이미지 데이터를 기반으로 약 300여개의 게시물이 만들어집니다.<br>

https://github.com/user-attachments/assets/e5281494-4050-417c-8b0b-e6caf8054fcc

<img width="480" alt="스크린샷 2024-12-30 오전 5 05 12" src="https://github.com/user-attachments/assets/9f5026b5-faf9-46e4-8bc3-eaea0dbe2d17" />

<br>

이렇게 구현된 기능을 테스트 해보았을 때,<br>
컬렉션 뷰가 화면에 나타나기까지 약 7초의 시간이 걸리며<br>
셀을 아래로 스크롤할 때 어마어마하게 버벅이는 모습을 확인할 수 있습니다.<br>

<br>