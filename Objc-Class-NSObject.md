> [[Objc]]

Class [NSObject](https://developer.apple.com/documentation/objectivec/nsobject?language=objc)
====================
```objc
@interface NSObject
```

Objective-C 클래스 상속계보 상에서 루트클래스이다. 객체 관련 기능이 정의되어 있다.

*  \+ [[copyWithZone:|Objc-Class-NSObject-copyWithZone-C]] ~ 리시버 반환. `<NSCopying>` 에 비슷하게 생긴 메서드가 존재한다.
*  \- [[dealloc|Objc-Class-NSObject-dealloc]] ~ 리시버를 메모리에서 해제시킨다.
*  \+ class ~ 클래스 오브젝트 반환
*  \+ superclass ~ 슈퍼클래스 오브젝트 반환
*  \+ isSubclassOfClass: ~ 리시버가 지정된 클래스의 서브클래스인지 여부
*  \+ instancesRespondToSelector: ~ 클래스의 인스턴스가 지정된 셀렉터에 반응할 수 있는지 여부
*  \+ instanceMethodSignatureForSelector: ~ NSMethodSignature 인스턴스 객체를 반환
*  \- methodSignatureForSelector: ~ 메서드의 NSMethodSignature 인스턴스 객체를 반환
*  \- performSelector:withObject:afterDelay: ~ 딜레이 후 현재 쓰레드에서 리시버의 지정된 메서드 호출
*  \+ [[cancelPreviousPerformRequestsWithTarget:selector:object:|Objc-Class-NSObject-cancelPreviousPerformRequestsWithTarget-so-C]] ~ 위의 딜레이 후 지정 메서드 호출에 대한 요청 취소
*  \- forwardingTargetForSelector: ~ 포워딩에서, 메시지를 수용할 수 있는 객체를 반환
*  \- forwardInvocation: ~ 다른 객체에게 메서드 전달
*  \- setValue:forKey: ~ 키밸류코딩으로 키에 값을 할당한다.
*  \- awakeFromNib ~ 닙 파일에서 로드된 후(객체가 생성된 후) 부가적인 작업을 준비
*  \- addObserver:forKeyPath:options:context: ~ KVO 옵저버 객체 등록
*  \- observeValueForKeyPath:ofObject:change:context: ~ 관찰 대상이 변경됐을 때 옵저버에게 알림
*  \- removeObserver:forKeyPath: ~ 옵저버 객체 수신 중지
*  \- removeObserver:forKeyPath:context: ~ 옵저버 객체 수신 중지
*  \- [[prepareForInterfaceBuilder|Objc-Class-NSObject-prepareForInterfaceBuilder]] ~ IB에서 designable 한 객체가 생성될 때 호출
*  isAccessibilityElement ~ 리시버가 accessibility element 인지 여부
*  accessibilityTraits ~ 리시버의 accessibility 접근성 특성의 조합
*  accessibilityLabel ~ 지역화 문자열에서 accessibility element 를 식별하는 간결한 라벨