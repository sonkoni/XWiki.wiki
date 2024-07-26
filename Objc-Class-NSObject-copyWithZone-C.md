> [[Objc]] | [[NSObject|Objc-Class-NSObject]]

[copyWithZone:](https://developer.apple.com/documentation/objectivec/nsobject/1571953-copywithzone?language=objc)
==============================

```objc
+ (id)copyWithZone:(struct _NSZone *)zone;
// zone: 이 매개변수는 무시된다. 메모리 zone은 Objective-C에서 더 이상 사용하지 않는다.
// 리시버를 반환한다.
```

이 메서드는 NSCopying 프로토콜을 준수하는 객체가 필요한 상황에서 클래스 객체를 사용할 수 있도록 제공된다. 예를 들어, 이 메서드를 사용하면 클래스 객체를 NSDictionary 객체의 키로 사용할 수 있다. **이 메서드를 재정의해서는 안된다**.

⚠️ 주의: 헷갈리지 말자.
> `+ (id)copyWithZone:(struct _NSZone *)zone;` <- NSObject 클래스 메서드 \
> `- (id)copyWithZone:(NSZone *)zone;` <- NSCopying 프로토콜 메서드

## 참고
* [[NSCopying|Foundation-NSCopying-PR]] 의  `- copyWithZone:` 항목