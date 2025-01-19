# UICollectionView Scroll Hitch 최적화 및 이미지 처리 개선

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

<br>

https://github.com/user-attachments/assets/e5281494-4050-417c-8b0b-e6caf8054fcc

<img src="https://github.com/user-attachments/assets/41c6e2b7-4f70-403f-bac3-af082d4cc0ee" width=800>

<br>
<img width="480" alt="스크린샷 2024-12-30 오전 5 05 12" src="https://github.com/user-attachments/assets/9f5026b5-faf9-46e4-8bc3-eaea0dbe2d17" />

<br>

이렇게 구현된 기능을 테스트 해보았을 때,<br>
컬렉션 뷰가 화면에 나타나기까지 약 7초의 시간이 걸리며<br>
셀을 아래로 스크롤할 때 어마어마하게 버벅이는 모습을 확인할 수 있습니다.<br>

<br>

## 1. Pagenation 도입

<img src="https://github.com/user-attachments/assets/f83102ab-6b26-44d7-aee8-03d51a7e06f4" width=300>

<img src="https://github.com/user-attachments/assets/b7f89f67-20c5-4e8c-b612-18f0f1baf116" width=600>

<br>

앱에서 사용하는 메모리를 확인해 본 결과,<br>
컬렉션 뷰가 있는 화면에 진입하기 전에는 34.2MB의 메모리를 사용하고 있었으나<br>
화면에 진입하는 순간 최대 2GB의 메모리를 사용하게 됩니다.<br>

따라서 페이지네이션을 도입하여 전체 데이터 중 일부 데이터만 불러올 수 있도록 변경하였습니다.<br>

Session 데이터 모델은 최대 10개의 사진 데이터를 들고 있는데, 고해상도 사진 데이터 하나 당 평균 100KB로 전체 데이터 모델의 크기는 최대 1MB까지 차지하게 됩니다.<br>
따라서 페이지 당 데이터를 가져올 때 너무 많은 데이터를 로드하면 부하가 클 것으로 예상하였고, 화면에 보여지는 셀 크기의 두 배로 설정하였습니다.

> 현재는 모델이 데이터를 직접 들고 있지 않고 경로 정보를 가지고 있어 모델 크기가 약 0.1KB로 줄어들었습니다. 따라서 페이지네이션을 사용하지 않아도 무방하다고 생각했지만, 화면에 보여지지 않는 데이터를 로드하지 않는다는 점에서 의미가 있다고 생각하여 유지하였습니다.

<br>

<img src="https://github.com/user-attachments/assets/47d2e650-5333-4db9-9cd6-5c08d3e11773" width=600>

<br>
<img src="https://github.com/user-attachments/assets/c4060578-998b-4f12-81ab-2814126cec8b" width=400>

초기 로드 시 메모리가 약 1.5GB에서 418MB로 줄어들었고, 컬렉션 뷰가 보여지기까지 걸리는 시간이 7.26s -> 1.56s로 감소한 것을 확인할 수 있었습니다.


<br>


## 2. 모델이 데이터 대신 경로 정보를 가지도록 변경

<img src="https://github.com/user-attachments/assets/1ae74cfb-673a-4eff-800f-5efac1d5b56b" width=600>

페이지네이션을 적용하더라도,페이지를 넘기면서 동일하게 메모리가 많이 쌓이는 문제가 있었습니다.<br>
따라서 컬렉션 뷰에서 불러오는 모델에서는 이미지 데이터의 경로 정보만 가지고, 셀이 보여질 때 디스크에 접근하여 실제 이미지 데이터를 불러올 수 있도록 하였습니다.<br>

<br>

## 3. 이미지 다운샘플링

https://github.com/user-attachments/assets/f23e94ef-d02d-47ec-8c64-73575b910627

<img src="https://github.com/user-attachments/assets/327594a9-eebb-4a75-8f87-6f11c06952fd" width=600>
<br>
<img src="https://github.com/user-attachments/assets/d9a43fd7-1cba-4208-ba40-243ad057e723" width=600>


고해상도 이미지를 메인 스레드에서 로드하여 그대로 이미지 뷰에서 보여주고 있기 때문에, 여전히 사용하는 메모리가 최대 523.7MB로 크고 화면이 버벅이는 문제점이 있었습니다.<br>

스크롤 시 다수의 Hang이 발생하였고, prepare_image에서 오랜 시간이 걸린다는 것을 확인할 수 있었습니다.<br>

<br>

https://github.com/user-attachments/assets/2e47cfe6-cb10-4ed0-83b9-84ad1c6ad698

<img src="https://github.com/user-attachments/assets/bbdb4b66-db94-4b39-b6ab-a7e1a9767fec" width=600>

이미지를 보여줄 크기에 맞게 다운샘플링하여 사용하자 대부분의 큰 Hang이 사라지고 스크롤 성능이 개선된 것을 확인할 수 있었습니다.<br>
다운샘플링은 두 가지 버전으로 구현하였습니다.<br>
- 1. 특정 사이즈 내에 Fit하게 표시하고 싶은 경우
- 2. 특정 사이즈 내에 Fill하게 표시하고 싶은 경우

다운샘플링은 백그라운드 스레드에서 진행하도록 구현하였고, 셀 재사용을 고려하여 작업 취소 로직을 구현하였습니다.<br>

<br>

## 4. 셀 사이즈 계산으로 인한 Hang 제거

위에서 확인할 수 있듯이 다운샘플링 이후에도 여전히 간헐적인 버벅임과 Hang이 발생하였고, Hitch ratio는 무려 89.91ms로 측정되었습니다.<br>
원인을 파악해보니 collectionView(_:layout:sizeForItemAt:) 메서드에서 셀의 사이즈를 계산하는 작업 때문이라는 것을 알게 되었습니다.<br>
사이즈 계산이 빈번하게 발생하므로, 이를 캐싱하여 반복적인 계산을 피할 수 있도록 구현하였습니다.<br>

캐싱은 별도의 구조체를 Key로 사용하였습니다.<br>
```swift
struct DiffableSection {
    let id: UUID
    let response: String
    let urls: [URL]
}
```

https://github.com/user-attachments/assets/9c96e10f-d3f0-4466-837d-15c682d33011

<img src="https://github.com/user-attachments/assets/00eb5fc0-c596-4810-adac-21c9d5761b04" width=600>

캐싱 결과 스크롤 Hitch ratio는 16.67ms로, 유의미하게 스크롤 성능이 개선된 점을 확인할 수 있었습니다.