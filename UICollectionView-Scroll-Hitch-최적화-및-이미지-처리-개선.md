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

캐싱 결과 스크롤 Hitch ratio는 16.67ms로, 스크롤 성능이 개선된 점을 확인할 수 있었습니다.

<br>

## 5. 디스크 용량

테스트 도중 디스크에서 앱이 차지하는 용량을 확인해보니 "울다"는 무려 874.2MB를 차지하고 있었습니다.<br> 
유저가 일기를 작성하면서 추가하는 사진 데이터가 누적되면 디스크 용량 이슈가 발생할 것이라고 생각했습니다.<br>

따라서 유저가 등록한 사진을 어떤 식으로 저장할지 고민하게 되었고 결과적으로는 JPEG와 HEIC 두 가지 형태를 고려하게 되었습니다.<br>

<img width="200" alt="스크린샷 2025-01-15 오후 4 50 21" src="https://github.com/user-attachments/assets/bb1687fd-ca11-4dfe-b4d6-4f61367fff9a" />
<img width="200" alt="스크린샷 2025-01-15 오후 4 50 19" src="https://github.com/user-attachments/assets/1f537491-3c3c-47c4-9266-4cc63898da3f" />

동일한 이미지 데이터를 JPEG와 HEIC으로 압축한 결과를 다음과 같이 비교해보았습니다.<br>

<img width="200" alt="스크린샷 2025-01-15 오후 6 03 55" src="https://github.com/user-attachments/assets/1cb45a2a-6289-47db-a43e-cc2975c8f9b4" />
<img width="200" alt="스크린샷 2025-01-15 오후 6 39 20" src="https://github.com/user-attachments/assets/249db9ea-e126-4814-910f-dc4c01c77c1f" />

994개의 이미지 데이터에 대해 동일한 품질로 압축을 진행했을 때, JPEG / HEIC 에 따른 차이는 다음과 같았습니다.<br>

따라서 이미지 원본 파일을 HEIC으로 관리하게 되었습니다.<br>

고해상도 이미지의 경우 여전히 용량이 크기 때문에 최대 디바이스 크기만큼 리사이징하여 저장하기로 하였습니다.<br>

<img width="200" alt="스크린샷 2025-01-15 오후 9 25 41" src="https://github.com/user-attachments/assets/bad24eab-e208-4c1f-8c08-56984b55a98e" />

동일한 이미지에 대해 리사이징을 진행한 결과 994개의 고해상도 이미지 데이터 용량을 약 200MB로 줄일 수 있었습니다.<br>

또한 heic으로 관리할 때 압축 품질을 결정하기 위해 테스트를 진행했습니다.<br>
각 0.5~1.0까지 압축 품질을 조절하였고 용량 및 디바이스에서 확인할 수 있는 차이는 다음과 같았습니다.<br>

<img src="https://github.com/user-attachments/assets/217d1738-5048-430d-a28f-3c1d794159ad" width=700>


| 압축 품질 | 0.5    | 0.6    | 0.7    | 0.8    | 0.9    | 1.0    |
|------|--------|--------|--------|--------|--------|--------|
| 화면 | ![Simulator Screenshot - iPhone 16 Pro - 2025-01-17 at 04 10 49](https://github.com/user-attachments/assets/a6dd1617-93ca-4931-8cb3-686387b9c23c) | ![Simulator Screenshot - iPhone 16 Pro - 2025-01-17 at 04 11 48](https://github.com/user-attachments/assets/aefe889e-ab8c-4c94-91df-ef43dac63cfb) | ![Simulator Screenshot - iPhone 16 Pro - 2025-01-17 at 04 14 57](https://github.com/user-attachments/assets/3ad3d044-a2d6-42d5-8896-25409e3566a4) | ![Simulator Screenshot - iPhone 16 Pro - 2025-01-17 at 04 15 40](https://github.com/user-attachments/assets/ae6d3de1-7b40-40e8-b63f-6983f10b3446) | ![Simulator Screenshot - iPhone 16 Pro - 2025-01-17 at 04 12 46](https://github.com/user-attachments/assets/1f389043-29ce-49df-96db-b0875f6e2dcc) | ![Simulator Screenshot - iPhone 16 Pro - 2025-01-17 at 04 14 02](https://github.com/user-attachments/assets/03348bbf-5746-4ff0-bcee-61f622b4d4dc) |

<br>
원본 이미지는 디스크에서 제일 큰 용량을 차지하는 부분이고, 상세 화면에서 사용되는 이미지이므로 어떤 압축 품질을 사용할 지 결정하는 데 용량 및 보여지는 모습이 중요한 판단 요인이 되었습니다.<br>

따라서 각 압축 품질을 디바이스에서 직접 사용해 보았고, 적정한 압축 품질로 0.7을 선택하게 되었습니다.<br>

<br>

## 6. 메모리 캐시 도입
기존에는 스크롤 시 셀이 재사용되면서 원본 이미지를 다운샘플링하여 직접 가져오도록 구현되어 있었습니다.<br>
하지만 매번 원본 이미지를 다운샘플링하는 것은 반복적으로 동일한 작업을 하게 되므로 비효율적이라고 생각했습니다.<br>
따라서 다운샘플링한 썸네일 이미지를 값으로 하는 이미지 캐시를 만들었고, 직접 Cache 타입을 작성하여 구현했습니다.<br>

```swift
class Cache<Key: Hashable, Value> {
    private var _entries = Dictionary<Key, CacheEntry<Key, Value>>()
    private let _lock = NSLock()
    private var _totalCost = 0
    private var _head: CacheEntry<Key, Value>?
    private var _tail: CacheEntry<Key, Value>?
    
    var totalCostLimit: Int = 0
    var countLimit: Int = 0
    
    init() { }
    
    func value(forKey key: Key) -> Value? { ... }
    
    func setValue(_ value: Value, forKey key: Key) { ... }
    
    func setValue(_ value: Value, forKey key: Key, cost g: Int) { ... }
    
    func removeValue(forKey key: Key) { ... }
    
    func removeAllObjects() { ... }
}
```

Cache는 내부적으로 LinkedList 형태로, LRU 정책에 따라 관리되도록 구현하였습니다.<br>
또한 totalCostLimit를 두어 캐시할 수 있는 최대 용량을 정의하였습니다.<br>
Cache의 Key는 이미지의 ID(UUID)로 설정하여 사용하였습니다.<br>
로직 검증은 XCTest로 캐시 관련 테스트 코드를 작성하여 확인하였습니다.<br>

<br>

## 7. 썸네일 이미지 분리
앱을 실행하면 최초에는 이미지 캐시에서 miss가 발생할 수밖에 없으므로 무조건 원본 이미지를 다운샘플링하게 됩니다.<br>
매번 이미지를 다운샘플링하지 않고, 썸네일에 쓰이는 이미지를 분리하면 다운샘플링 비용을 줄일 수 있을 것이라 생각하였고 이를 별도의 디스크 캐시로 캐시 디렉토리에 저장하였습니다.<br>
동일한 썸네일 이미지를 jpeg와 heic으로 생성하여 각 경우의 디코딩 시간을 비교했습니다. (품질은 0.3으로 동일하게 설정하였습니다.) <br>

<img width="400" alt="스크린샷 2025-01-17 오후 5 05 49" src="https://github.com/user-attachments/assets/633018ad-2afd-42fb-87c3-43bef5d082cf" />
<img width="400" alt="스크린샷 2025-01-17 오후 5 06 46" src="https://github.com/user-attachments/assets/7e1faada-004a-40a0-b30f-8181a3d4d8eb" />

위 결과에 따라 jpeg가 heic보다 디코딩 속도가 빠르다는 것을 확인할 수 있었습니다.<br>

그러나 또 하나의 문제가 존재했는데, 당시 캐시 확인 매커니즘은 다음과 같았습니다.<br>

```mermaid
flowchart LR
    A("이미지 요청") --> B{"메모리 캐시 확인"}
    B -- hit --> C("return memoryCachedImage")
    B -- miss --> D{"디스크 캐시 확인"}
    D -- hit --> E("return diskCachedImage")
    D -- miss --> F{"원본 이미지 다운샘플링"}
    F --> G("return downsampledImage")
```

이때 최악의 경우에는 디스크를 2번 접근하게 되므로, 이를 완화하기 위해 썸네일을 미리 저장하여 사용하는 방향으로 로직을 수정하였습니다.<br>
```mermaid
flowchart LR
A("이미지 생성") --> B("원본 이미지")
A --> C("썸네일 이미지")

D("이미지 요청") --> E{"메모리 캐시 확인"}
E -- hit --> F("return memoryCachedImage")
E -- miss --> G("return diskThumbnailImage")
```

<br>

썸네일은 정방형으로 리사이징하였고, 이를 JPEG로 압축하여 저장하였습니다.<br>

썸네일의 압축 품질을 0.1부터 1.0까지 테스트 한 결과는 다음과 같습니다.<br>

<img src="https://github.com/user-attachments/assets/ee1e0ffa-4a8f-47fc-915c-02a700176eeb" width=700>

| 압축 품질 | 0.1    | 0.2    | 0.3    | 0.4    | 0.5    |
|------|--------|--------|--------|--------|--------|
| 사진 | ![test_0C539C73-4EC5-4DF6-973E-6ABE36CA2E98](https://github.com/user-attachments/assets/be4fd476-cda0-4570-b137-8ccc21463b2e) | ![test_0C539C73-4EC5-4DF6-973E-6ABE36CA2E98](https://github.com/user-attachments/assets/4503ee34-c02b-4416-85ce-4326acdf2db5) | ![test_0C539C73-4EC5-4DF6-973E-6ABE36CA2E98](https://github.com/user-attachments/assets/cf01ed62-8aef-4364-b232-3a42e2fca7ef) | ![test_0C539C73-4EC5-4DF6-973E-6ABE36CA2E98](https://github.com/user-attachments/assets/dd125444-091e-4675-ac2c-3909a705423c) | ![test_0C539C73-4EC5-4DF6-973E-6ABE36CA2E98](https://github.com/user-attachments/assets/8b87900a-08b6-4253-bd4c-f50d33b71552) |

| 압축 품질 | 0.6    | 0.7    | 0.8    | 0.9    | 1.0    |
|------|--------|--------|--------|--------|--------|
| 사진 | ![test_0C539C73-4EC5-4DF6-973E-6ABE36CA2E98](https://github.com/user-attachments/assets/2d2fe866-36a9-4b66-801d-b968c7c1415b) | ![test_0C539C73-4EC5-4DF6-973E-6ABE36CA2E98](https://github.com/user-attachments/assets/06b00a77-466f-4471-9604-86bb31aa8a43) | ![test_0C539C73-4EC5-4DF6-973E-6ABE36CA2E98](https://github.com/user-attachments/assets/28edab3f-dfda-4d2e-84b4-b276761a0d94) | ![test_0C539C73-4EC5-4DF6-973E-6ABE36CA2E98](https://github.com/user-attachments/assets/d0d35c9f-87b2-4be8-b9a8-3207cad9f73f) | ![test_0C539C73-4EC5-4DF6-973E-6ABE36CA2E98](https://github.com/user-attachments/assets/912bdf87-82a2-46e3-89a1-372d80065bda) |

썸네일 이미지를 압축하여 저장하면 JPEG에서 고민되는 부분이었던 용량 문제를 개선할 수 있을 것이라고 생각하였고, 디바이스 화면을 비교한 결과 썸네일 처럼 작은 이미지의 경우 디바이스에서 보여지는 품질 차이가 크게 느껴지지 않는다는 결론을 내렸습니다.<br>
따라서 썸네일 이미지는 0.3의 압축 품질을 선택하여 적용하기로 하였습니다.<br>

<br>

## 결론

#### 썸네일 이미지 및 캐시 적용 전
https://github.com/user-attachments/assets/890b0216-d7c7-4da6-b842-2807b62348c9

#### 썸네일 이미지 및 캐시 적용 후
https://github.com/user-attachments/assets/c153adf2-83a1-4a96-9370-ce7671d91566

<img width="400" alt="스크린샷 2025-01-17 오후 5 23 39" src="https://github.com/user-attachments/assets/4aa1a99f-62c5-40f7-b066-16177611a96f" />

<img width="400" alt="스크린샷 2025-01-17 오후 5 14 01" src="https://github.com/user-attachments/assets/a1992508-c6fb-41a6-a6ee-85087b9da4ce" />

<img width="400" alt="스크린샷 2025-01-17 오후 5 14 23" src="https://github.com/user-attachments/assets/ea1c9aac-5007-44c6-8447-31c25e7ca048" />

디스크의 원본 이미지를 직접 다운 샘플링하여 설정하는 것 보다 썸네일을 생성하여 사용하는 속도가 더 빨랐습니다.<br>

디스크에서 이미지를 가져오는 시간은 약 0.05s 이지만, 캐시된 이미지를 가져오는 경우에는 5e-05s로 매우 짧은 시간에 이미지를 로드할 수 있습니다.
<br>

다음은 디바이스에서 테스트한 내용입니다.<br>

|다운샘플링하는 경우|썸네일 이미지를 가져오는 경우|이미지 캐시를 활용하는 경우|
|-|-|-|
|<img src="https://github.com/user-attachments/assets/f99b695f-9d39-4aa8-a0f3-b4d7d157abc7" width=500>|<img src="https://github.com/user-attachments/assets/8c1e626f-24cc-4bdb-98d1-cade2f835572" width=500>|<img src="https://github.com/user-attachments/assets/2f1ba820-ac14-40ca-8edb-a15ead91e44f" width=500>|

각 경우의 메모리를 비교해보면, 원본 이미지를 다운샘플링하여 가져올 경우 최대 70MB까지 메모리가 튀는 것을 확인할 수 있습니다.<br>
디스크에 있는 최적화된 썸네일 이미지를 사용할 경우 메모리는 최대 35MB로 유지됩니다.<br>
이미지 캐시를 사용하면 스크롤 시 사용하는 메모리는 평균 28MB로 더 낮은 수준에서 유지됩니다. 스크롤을 계속 하더라도 totalCostLimit을 정해두었기 때문에 메모리가 일정하게 유지되는 모습을 확인할 수 있었습니다.<br>

#### 매번 다운샘플링을 진행한 경우
![image](https://github.com/user-attachments/assets/529ceb27-74fb-48af-9e86-c621bbe9f707)

#### 캐시를 활용한 경우
![image](https://github.com/user-attachments/assets/d3485648-a30a-4063-a51b-045bb01788fb)

CPU Usage를 확인해보면 CPU 사용량 또한 감소한 것을 확인할 수 있었습니다.<br>

![image](https://github.com/user-attachments/assets/116d5694-7a0a-4b33-85f5-33691e6f264a)


<img width="406" height="184" alt="image" src="https://github.com/user-attachments/assets/795b5477-170a-4f88-b3f1-fbb9e55bedd7" />

6.5s 동안 hitch rate는 Hitch Rate (%) = (총 Hitch Time / 전체 측정 구간) × 100로 계산하여 1.2% 정도로 측정되었습니다.
