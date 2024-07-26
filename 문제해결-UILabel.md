
# Auto Size
## 라벨
```objective-c
//! 아래 두 줄의 효과를 interface builder에서 내려면, AutoShrink 항목에서 Minimum Font Scale 항목을 선택하고 값을 주면된다.
self.label.adjustsFontSizeToFitWidth = YES;
self.label.minimumScaleFactor = 0.5;
button.titleLabel.adjustsFontSizeToFitWidth = YES;
button.titleLabel.minimumScaleFactor = 0.5;
```

- [AccessibilityKit](https://github.com/keleftheriou/AccessibilityKit) <- 이 프로젝트도 참고해 볼만하다.

## 버튼
- 대신 스타일(xib)이 default여야한다.
```objective-c
button.titleLabel.adjustsFontSizeToFitWidth = YES;
button.titleLabel.minimumScaleFactor = 0.5;
```
