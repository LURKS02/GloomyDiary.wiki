# UIViewControllerAnimatedTransitioning 관련 이슈
화면 전환 Transition 수행 도중 발생한 문제

현재 프로젝트의 구조는 TabBarController 위에 HomeViewController → HomeViewController에서 NavigationController로 래핑된 SelectViewController present → 네비게이션 이동을 통해 ResultViewController까지 push → ResultViewController에서 홈 버튼을 누르면 dismiss 되는 구조이다.

이 과정에서, ResultViewController → HomeViewController로 돌아가는 과정을 animateTransition으로 커스텀 dismiss 애니메이션을 적용해주려고 했다.