> [[Objc]] | [[NSObject|Objc-Class-NSObject]]

[prepareForInterfaceBuilder](https://developer.apple.com/documentation/objectivec/nsobject/1402908-prepareforinterfacebuilder?language=objc)
==============================

```objc
- (void)prepareForInterfaceBuilder;
// Interface Builder에서 designable한 객체가 생성될 때 호출된다.
```

* Interface Builder는 IB_DESIGNABLE 속성을 사용하여 클래스를 인스턴스화할 때 이 메서드를 호출하여 resulting 객체에 디자인 타임에 생성되었음을 알린다. designable한 클래스에서 이 메서드를 구현하고 이를 사용하여 디자인 타임 appearance를 구성할 수 있다. 예를 들어, 이 메서드를 이용하여 디폴트 string으로 커스텀 텍스트 컨트롤을 구성할 수 있다. 시스템은 이 메서드를 호출하지 않는다. 오직 Interface Builder만이 호출한다.
* Interface Builder는 이 메서드를 호출하기 전에 그래프상의 모든 객체가 생성 및 초기화될 때까지 기다린다. 따라서 객체의 런타임 구성이 하위 뷰 또는 상위 뷰에 의존하는 경우 이 메서드가 호출될 때까지 해당 객체가 존재해야한다.
* ⚠️ 주의 : 이 메서드의 구현은 특정 시점에서 super를 호출해야한다.

```objc
//! 실제 코드 자체에 영향을 주지 않는 것으로 판단된다. 실제 Run 에서 코드가 실행되지 않는 것으로 사료된다.
//! #if TARGET_INTERFACE_BUILDER ~ #endif 문을 넣든 말든 똑같다.
//! 그냥 Run 하기 전에 compile 단계에서 랜더링된 이미지를 확인하기 위해 사용하는 것으로 사료된다.
#if TARGET_INTERFACE_BUILDER
- (void)prepareForInterfaceBuilder {
    [super prepareForInterfaceBuilder];
    self.testColor = UIColor.blueColor;
}
#endif
```

## 참고
* MKRingProgressView 프로젝트에 등장함. [MKRingProgressView](https://github.com/maxkonovalov/MKRingProgressView)