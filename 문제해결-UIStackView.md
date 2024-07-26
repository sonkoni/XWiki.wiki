
# 마진 넣기
## iOS
<p align="letft"><img src="./images/20240723a1.png" width="600"></p>

```objective-c
stackView.layoutMargins = UIEdgeInsetsMake(10.0, 10.0, 10.0, 10.0); // <- UIView 의 property이다.
stackView.layoutMarginsRelativeArrangement = YES;
```

```swift
stackView.layoutMargins = UIEdgeInsets(top: 15.0, left: 16.0, bottom: 0.0, right: 16.0)
stackView.isLayoutMarginsRelativeArrangement = true
```

## macOS
- 500.0
- [stackoverflow](https://stackoverflow.com/questions/39299560/nsstackview-and-content-hugging-priority)
- [developer.apple.com](https://developer.apple.com/library/archive/documentation/UserExperience/Conceptual/AutolayoutPG/AnatomyofaConstraint.html#//apple_ref/doc/uid/TP40010853-CH9-SW19)
- WindowSizeStayPut
- DragThatCanResizeWindow
