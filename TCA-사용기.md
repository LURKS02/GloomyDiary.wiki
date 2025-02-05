# TCA
TCA는 단방향 아키텍처로서 State, Effect, Action, Reducer를 분리하여 상태 변화에 대한 흐름을 파악할 수 있도록 해줍니다.<br> 더불어 TCA와 함께 쓰이는 Dependencies는 보다 명확한 방식으로 테스트 가능한 의존성을 주입할 수 있습니다.

처음 프로젝트에 TCA를 사용하기로 결정했던 것은 단순히 공부가 목적이었습니다. <br> MVVM/MVI 패턴을 도입할 수도 있었지만 Effect 등의 장치를 통해 좀 더 명확한 분리가 가능하고 조합형으로 사용할 수 있다는 특징 때문에 직접 적용해보면서 작동 원리를 공부해보고자 했던 것 같습니다. <br> 하지만 프로젝트를 진행하면서 점차 다양한 구현 방식과 기술에 대해 깊게 생각해보게 되었고 이 프로젝트에서 정말 TCA가 필요한가에 대한 고민을 하지 않을 수 없게 되었습니다.

<br>

## TCA에서 느낀 장벽들

- 우선 제일 어려움을 겪었던 부분은 높은 러닝 커브였다고 생각합니다. <br>TCA를 정말 잘 활용하려면 이 라이브러리에 대한 높은 이해도와 학습이 필요하다는 것을 느꼈습니다. <br>단순히 Action과 State만 존재하는 것이 아니라 @Dependency 매크로를 활용하는 의존성 주입 방식이나 TestStore를 활용하여 TCA 방식으로 테스트 구조를 짜는 법, Reducer를 조합하여 사용하는 방식 등 제대로 이해하고 사용해야 빛을 발하는 기능들이 많았습니다. <br>사실 진행 중인 프로젝트는 규모가 작고 비교적 간단한 구조이기에 높은 러닝 커브를 지닌 라이브러리가 정말 필요할지에 대한 고민을 했던 것 같습니다.

- TCA는 SwiftUI에서 MVVM 구조의 대안으로 자주 언급되며, SwiftUI와 자주 쓰이는 것 같았습니다. <br>하지만 그만큼 UIKit과 TCA를 결합하여 사용한 코드를 찾기가 상대적으로 어렵다고 느껴졌습니다.

- TCA를 사용하면서 제가 사용하는 기능은 매우 일부였기에, 대체할 방법이 존재한다는 생각이 들었습니다.<br> 익숙하지 않은 라이브러리를 사용하기 보다는, MVVM 패턴으로 필요한 기능만 구현할 수 있지 않을까 고민했습니다.

<br>

## TCA를 사용해야겠다고 생각한 이유

- TCA에서 제공하는 여러 기능이 매력적으로 다가왔습니다. <br>상태 변화에 따른 비즈니스 로직을 테스트하기 용이하며, 쉽게 Mocking이 가능합니다. <br>또한 상태에 따른 앱의 흐름을 명확하게 관리하며 일관된 방식으로 앱을 구성할 수 있다는 이점이 있습니다.

- 경험의 폭을 넓혀야겠다는 생각이 들었습니다. <br>이전에 사용해 본 적이 있는 Input-Output 기반 MVVM 구조를 사용하면 프로젝트를 좀 더 익숙한 방식으로 구현할 수 있을 것이라고 생각하여 고민하였습니다.<br> 하지만 다양한 방법을 알아보고 선택의 폭을 늘린 뒤 최선의 선택을 하는 것 또한 개발자의 몫이라고 생각합니다.<br> TCA는 최근 많은 사람들이 사용하며 관심을 가지는 라이브러리인 만큼 TCA를 사용하여 얻을 수 있는 이점이 분명히 존재하리라고 생각했습니다. <br>구현 방식이나 장단점만 보고 바로 도입 여부를 판단하기가 어려웠기 때문에, 러닝 커브가 높더라도 두려워하지 않고 직접 사용해보고 느껴봐야 제 경험에도 도움이 될 것이라고 생각했습니다. <br>그리고 TCA 구현 방식에 대해 학습하기 위해 오픈 소스 코드를 찾아보며 다른 사람의 코드를 읽게 되면서 자연스럽게 시야 또한 넓힐 수 있었습니다.

<br>

만약 제가 팀 단위로 작업했다면, 여러 가지 이유로 도입을 망설이게 되었을 것 같습니다. <br>하지만 개인적으로 진행하는 프로젝트인 만큼 최대한 많은 시도를 해보자고 생각했고, 결과적으로는 사용해보길 잘했다는 생각이 들었습니다.<br>

<br>

## 적용 과정
기존 코드에서는 뷰에 기타 로직들이 포함되어 있었고, Reducer를 리팩토링하면서 뷰에 있던 로직들을 모두 Reducer로 옮기고자 하였습니다. <br>

```swift
enum Action: Equatable {
    case viewDidAppear
    case didTapBackground
    case didTapStartButton
    case checkNotiRequestStatus
    case checkReviewRequestStatus
    case checkIfReviewRequestable(Date?)
    case requestReview
    case requestNoti
    ...
}
```
처음에는 Action에 모든 케이스를 정의하였고, 뷰에서 보내는 액션과 이펙트에서 발생하는 액션이 구분되지 않아 불편하다는 생각이 들었습니다. <br>

[[채널톡 블로그 - Swift Composable Architecture 를 도입하며 겪었던 문제와 해결법]](https://channel.io/ko/blog/articles/416ea23e)

대안을 검색해보았고, 채널톡 팀에서 사용하신 방법대로 Action을 나눠보았습니다.<br>

```swift
enum ViewAction: Equatable {
    case viewDidAppear
    case didTapBackground
    case didTapStartButton
}
    
enum InnerAction: Equatable {
    case checkNotiRequestStatus
    case checkReviewRequestStatus
    case checkIfReviewRequestable(Date?)
    case requestReview
    case requestNoti
}

...
```
Action을 나누니 가독성도 좋고 사용법이 좀 더 깔끔하게 보였습니다.<br>

<br>

```swift
@Dependency(\.userSetting) var userSetting

...

case .checkReviewRequestStatus:
    return .run { send in
        let lastDate = userSetting.get(keyPath: \.lastReviewDeclinedDate)
        let hasReviewed = userSetting.get(keyPath: \.hasReviewed)
                        
        if !hasReviewed {
            await send(.inner(.checkIfReviewRequestable(lastDate)))
        }
    }
```
swift-dependencies를 활용하여 의존성을 정의한 뒤, 이를 이펙트에서 활용해 각 경우에 맞게 플로우를 정의해주었습니다.<br>
TCA는 이펙트와 상태 변화를 명확하게 분리하는데, 이 부분도 장점이라고 생각했습니다.<br>

TCA를 사용하면서 제일 어려웠던 부분은 네비게이션이었던 것 같습니다. <br>상태 기반으로 관리한다는 점이 저에게는 생소하게 느껴졌습니다. <br>

```swift
if let store = store.scope(state: \.destination?.notification, action: \.scope.notification) {
    let vc = LocalNotificationViewController(store: store)
    vc.modalPresentationStyle = .overFullScreen
    notiController = vc
    present(vc, animated: false)
} else {
    notiController?.dismiss(animated: false)
    notiController = nil
}
```

<br>

하지만 적용해보니 장점도 느껴졌습니다. <br>저는 Destination으로 상태를 관리했는데, 이렇게 하니 관리해야 할 상태가 한 곳에 집중된 효과를 얻을 수 있었습니다.<br>
저는 swift-navigation을 사용해서 present 로직을 구현했습니다.<br>
(swift-navigation, swift-dependencies 둘 다 point-free에서 TCA와 함께 제공하는 라이브러리입니다.)

```swift
present(item: $store.scope(state: \.destination?.notification, action: \.scope.notification).transaction(transaction)) { store in
    let vc = LocalNotificationViewController(store: store)
    vc.modalPresentationStyle = .overFullScreen
    return vc
}
```

<br>

Reducer를 모두 구현한 뒤에는 테스트 코드를 작성했습니다. <br>
캐시를 구현할 때 테스트 코드를 작성했었는데, 구현을 바꾸게 되더라도 핵심 로직이 잘 동작하는지 쉽게 확인할 수 있어 유용했던 기억이 있습니다. <br>
따라서 TCA가 제공하는 기능을 이용해 플로우를 테스트하기로 했습니다.<br>

```swift
@Test
func 리뷰_요청_후_승인_Flow() async throws {
    // isFirstAppearance == false
    // hasSuggestedNotification == true
    // now - lastReviewDeclinedDate == 604800
    // hasReviewed == false
    // 앱 실행 중 홈으로 돌아왔고, 알람 요청을 한 적이 있고,
    // 아직 리뷰를 작성하지 않았으며, 마지막 요청 날짜로부터 7일 이상 지난 상태에서
    // 리뷰 작성 버튼을 누른 경우
        
    let store = TestStore(
    initialState: Home.State(
        isReviewSuggested: false,
        isFirstAppearance: false)
    ) {
        Home()
    } withDependencies: {
        let referenceDate = Date(timeIntervalSinceReferenceDate: 1234567890)
        let oneWeekAgo = referenceDate.addingTimeInterval(-7 * 24 * 60 * 60)
        $0.date.now = referenceDate
            
        let mock = MockUserData()
        mock.data[\.hasSuggestedNotification] = true
        mock.data[\.lastReviewDeclinedDate] = oneWeekAgo
        mock.data[\.hasReviewed] = false
        $0.userSetting = mock
    }
    store.exhaustivity = .off
        
    // MARK: - Flow Start
    await store.send(.view(.viewDidAppear)) {
        $0.destination = nil
    }
    await store.receive(.inner(.checkNotiRequestStatus))
    await store.receive(.inner(.checkReviewRequestStatus))
    await store.receive(.inner(.checkIfReviewRequestable(Date(timeIntervalSinceReferenceDate: 1234567890).addingTimeInterval(-7 * 24 * 60 * 60))))
    await store.receive(.inner(.requestReview)) {
        $0.destination = .review(.init())
    }
        
    await store.send(.scope(.presented(.review(.delegate(.didRequestReview))))) {
        $0.isReviewSuggested = true
    }
}
```
이렇게 정의한 플로우대로 실행 흐름이 정상적인지 확인할 수 있었습니다.<br>
date와 userdefaults를 모킹하여 테스트 환경을 제어하였고, 앱이 원하는 흐름대로 동작하는지 쉽게 파악할 수 있었습니다.<br>

<br>

---

<br>

TCA를 활용하면서 단방향으로 데이터의 흐름을 관리하는 방법과 상태 관리에 대해 좀 더 잘 알게 된 것 같습니다. <br>
TCA는 계속 발전 중인 라이브러리이고, 지속적으로 업데이트가 진행되고 있습니다. (이 점이 공부할 때 쉽지 않은 부분이었습니다)<br>
최대한 최신 정보를 찾아보려고 Discussion이나 PR 목록을 들락날락 했던 것 같습니다...<br>
그래도 그 덕분에 다른 사람들의 코드를 많이 읽을 수 있었고, 다양한 생각을 접할 수 있는 좋은 경험이 되었습니다.<br>
앞으로도 다양한 아티클이나 코드를 많이 읽어보는 것을 습관으로 들여서 성장의 발판으로 사용해야겠다는 생각이 들었습니다.<br>
개발자는 계속 공부하는 직업이라는 말이 와닿는 것 같습니다 🙂

<br>

