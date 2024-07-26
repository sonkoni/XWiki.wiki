> [[Objc]] | [[NSObject|Objc-Class-NSObject]]

[dealloc](https://developer.apple.com/documentation/objectivec/nsobject/1571947-dealloc?language=objc)
==============================

```objc
- (void)dealloc;
// 리시버를 메모리에서 해제시킨다.
```

리시버에 대한 후속 메시지는 해제된 객체에 메시지가 전송되었음을 나타내는 오류를 생성할 수 있다.
이 메서드를 재정의하여 객체의 인스턴스가 아닌 다른 리소스를 제거한다. 예를 들면 다음과 같다.

```objc
- (void)dealloc {
    free(myBigBlockOfMemory);
}
```

dealloc을 이용하여 파일스크립터 같은 제한된 리소스의 lifetime을 관리하는 것을 피해야한다.
그리고 직접적으로 - dealloc 메시지를 호출해서는 안된다. 런타임시에 객체의 `- dealloc`이 자동으로 호출된다. 자세한 내용은 [Advanced Memory Management Programming Guide](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/MemoryMgmt/Articles/MemoryMgmt.html#//apple_ref/doc/uid/10000011i)를 참고하라.

## dealloc 재정의
ARC를 사용할 경우 retain / release / autorelease 셋 모두 사용해서는 안된다. 즉, 코드 상에 출현해서는 안된다.
단, dealloc도 프로그래머가 호출하는 것은 안되지만, 재정의는 가능하다.

⚠️ 주의 MRC에서의 성격과는 다르다. MRC에서는 소유객체를 `release`하고 `[super dealloc];`을 호출했지만, ARC에서는 둘다 해서는 안된다. 단지 할당 해제되었을 때 어떤 할일 또는 알림정도로 보면된다. 릴리즈와 관련된 일은 ARC가 알아서 한다.
* MRC에서의 dealloc재정의 : 소유객체의 `release` -> 수퍼클래스의 `dealloc` 메서드 호출.
* ARC에서의 dealloc재정의 : 해당 객체가 해제되었을 때, 프로그래머가 하고 싶은 행위.

### 예시코드 : ARC에서의 dealloc재정의

```objc
- (void)dealloc {
    NSLog(@"dealloc 되부렀구만. 캬캬캬");
    // ARC 메모리를 관리하므로 release메서드 호출이나, [super dealloc];을 해서는 안된다.
}
@end
```

### 예시코드 : MRC에서의 dealloc재정의

```objc
- (void)dealloc {
    [_myDate release]; // 소유한 객체를 릴리즈한다.
    [super dealloc];   // 소유한 객체를 릴리즈한뒤 수퍼클래스의 dealloc를 호출한다!! 반드시!!
}
@end
```

## 참고
* MRC
* ARC