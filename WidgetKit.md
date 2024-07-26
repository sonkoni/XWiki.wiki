* Show relevant, glanceable content from your app on the iOS Home screen or macOS Notification Center.
## Overview
* WidgetKit gives users ready access to content in your app by putting widgets on the iOS Home screen or macOS Notification Center. Your widgets stay up to date so users always have the latest information at a glance. When they need more details, your widget takes them directly to the appropriate place in your app.

* With three different sizes available (small, medium, and large), widgets can display a wide range of information. Users can personalize widgets to see details specific to their needs, and arrange their widgets in whatever way works best for them. When users stack widgets and enable Smart Rotate, WidgetKit automatically rotates the most relevant widget to the top, making sure users see the most important details at exactly the right time.

* To implement a widget, you add a widget extension to your app. You configure the widget with a timeline provider, and use [SwiftUI](https://developer.apple.com/documentation/SwiftUI) views to display the widget’s content. The timeline provider tells WidgetKit when to update your widget’s content.

<p align="center">
  <img src="https://docs-assets.developer.apple.com/published/a3427848523d8674136d588fcfbf4954/WidgetKit-Architecture@2x.png" width="300">
</p>

* To make a widget user-configurable, you add a custom SiriKit intent definition to your extension. WidgetKit automatically provides a customization interface to let users personalize their widgets.

## Topics
* Widget Creation
  * 📄 [Creating a Widget Extension](https://developer.apple.com/documentation/widgetkit/creating-a-widget-extension)
  * {} [Building Widgets Using WidgetKit and SwiftUI](https://developer.apple.com/documentation/widgetkit/building_widgets_using_widgetkit_and_swiftui)
  * {} [Fruta: Building a Feature-Rich App with SwiftUI](https://developer.apple.com/documentation/swiftui/fruta_building_a_feature-rich_app_with_swiftui)
  * protocol **[[Widget|WidgetKit-Protocol-Widget]]** ~ 
  * protocol **[[WidgetBundle|WidgetKit-Protocol-WidgetBundle]]**
  * struct **[[StaticConfiguration|WidgetKit-Struct-StaticConfiguration]]**
  * enum **[[WidgetFamily|WidgetKit-Enum-WidgetFamily]]**

* Configurable Widgets
  * 📄 [Making a Configurable Widget](https://developer.apple.com/documentation/widgetkit/making-a-configurable-widget)
  * struct **IntentConfiguration**
  * struct **WidgetInfo**

* Timeline Management
* 📄 [Keeping a Widget Up To Date](https://developer.apple.com/documentation/widgetkit/keeping-a-widget-up-to-date)
  * protocol **TimelineProvider**
  * protocol **IntentTimelineProvider**
  * struct **TimelineProviderContext**
  * protocol **TimelineEntry**
  * struct **Timeline**
  * class **WidgetCenter**

* User Interface
  * 📃[SwiftUI Views](https://developer.apple.com/documentation/widgetkit/swiftui-views)
  * ➿[Introducing SwiftUI](https://developer.apple.com/tutorials/SwiftUI)

* Location Services in Widgets
  * 📃[Accessing Location Information in Widgets](https://developer.apple.com/documentation/widgetkit/accessing-location-information-in-widgets)

* Smart Stacks
  * 📃[Increasing the Visibility of Widgets in Smart Stacks](https://developer.apple.com/documentation/widgetkit/widget-suggestions-in-smart-stacks)
  * struct **TimelineEntryRelevance**

* Widget Preview and Debugging
  * 📃[Debugging Widgets](https://developer.apple.com/documentation/widgetkit/debugging-widgets)
  * struct **WidgetPreviewContext**

## 주제별
* [[위젯구성|WidgetKit-위젯구성]]
* [[위젯구성|WidgetKit-위젯구성]]