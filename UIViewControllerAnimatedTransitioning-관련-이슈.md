# UIViewControllerAnimatedTransitioning 관련 이슈

화면 전환 Transition 수행 도중 발생한 문제입니다.<br>

```mermaid
flowchart LR

subgraph TabBarController
subgraph viewControllers
HomeViewController["HomeViewController (selected)"]
HistoryViewController
end
end

subgraph NavigationController
StartCounselingViewController
ResultViewController
StartCounselingViewController -.-> ViewControllers[...]
ViewControllers -.-> ResultViewController
end

HomeViewController --present--> NavigationController
ResultViewController --dismiss-->HomeViewController
```

현재 뷰 계층 구조는 TabBarController위에 HomeViewController가 존재하고,<br>
HomeViewController에서 NavigationController로 감싸진 StartCounselingViewController를 present하고 있으며<br>
네비게이션 push를 통해 ResultViewController까지 이동하여 ResultViewController에서 홈 버튼을 누르면 present 되었던 NavigationController가 dismiss 되는 구조입니다.<br>

이 과정에서 ResultViewController → HomeViewController로 돌아가는 과정을 animateTransition으로 커스텀 dismiss 애니메이션을 적용해주려고 했지만,<br>
Transition에서 transitionContext.viewController(forKey: .to)로 얻어온 뷰 컨트롤러는 HomeViewController가 아니라 **CircularTabBarViewController**입니다.

```swift
extension HomeViewController {
    func navigateToCharacterSelection() {
        let store: StoreOf<Choosing> = Store(initialState: .init(), reducer: { Choosing() })
        let choosingViewController = ChoosingViewController(store: store)
        let navigationViewController = UINavigationController(rootViewController: choosingViewController)
        
        self.present(navigationViewController, animated: false)
        
        print(">>> self presnting", navigationViewController.presentingViewController)
    }
}
```
위처럼 HomeViewController에서 navigationController를 present 했음에도 불구하고,<br>
NavigationController의 presentingViewController를 찍어보면 다음과 같이 TabBarController인 것을 확인할 수 있습니다.<br>

<img src="https://github.com/user-attachments/assets/bc6f9c11-4aa4-4ad0-8e88-8caa4786d118" width=500>

이에 따라 TabBarController가 가지고 있는 뷰 컨트롤러에서 present가 발생하더라도 TabBarController가 presentingViewController가 된다고 추론할 수 있습니다.<br>

이 문제는 currentContext를 활용하여 해결할 수 있습니다.<br>

[UIModalPresentationStyle.currentContext 공식 문서](https://developer.apple.com/documentation/uikit/uimodalpresentationstyle/currentcontext)<br>
[definesPresentationContext 공식 문서](https://developer.apple.com/documentation/uikit/uiviewcontroller/1621456-definespresentationcontext)<br>

위 내용에 따라, definesPresentationContext 설정이 true인 ViewController 상에서 present가 실행되도록 설정할 수 있습니다.<br>

<img src="https://github.com/user-attachments/assets/5b71ed44-bb0b-4063-9f7d-f04851ffc9c0" width=500>

설정 후 다시 실행하면 presentingViewController가 HomeViewController로 설정된 것을 확인할 수 있습니다.<br>

<br>

### [참고] dismiss와 animationTransition의 transitionContext

dismiss가 발생할 때는 transitionContext 내의 to를 key로 가지는 뷰에 접근할 수 없는 문제가 있습니다.<br>
(dismiss의 경우, 목적지 뷰는 움직이지 않고 present 되었던 뷰만 움직이기 때문에 context에서 제공하지 않는 것으로 예상됩니다.)<br>
따라서 목적지 viewController의 뷰를 직접 조작한 뒤, 기존의 superview에 다시 추가해주는 방법을 사용했습니다.<br>

