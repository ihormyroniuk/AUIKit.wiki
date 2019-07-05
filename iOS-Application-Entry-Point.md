# iOS Application Entry Point
In the document it is proposed approach to implement entry point to iOS application.

### Default

Xcode create `AppDelegate.swift` by default. It contains class `AppDelegate`, which implements protocol `UIApplicationDelegate`. 

### Implementation

#### Шаг 0

Удалить класс AppDelegate

#### Шаг 1

Создать класс который будет реализовывать протокол AUIApplication. Есть возможность свой класс унаследовать от AUIDefaultApplication.

```swift
class Application: AUIDefaultApplication {

}
```

#### Шаг 2

В корневой папке проекта создать файл _main.swift_

```swift
UIApplicationMain(
  CommandLine.argc, CommandLine.unsafeArgv,
  NSStringFromClass(Application.self), NSStringFromClass(Application.self)
)

```

Теперь объект класса _Application_ является UIApplication.shared и этот же объект является делегатов приложения UIApplication.shared.delegate


По умолчанию в качестве точки входа в приложение используется класс реализующий протокол UIApplicationDelegate и назначеный в качестве делегата у UIApplication.shared

Делается это при помощи @UIApplicationMain (https://docs.swift.org/swift-book/ReferenceManual/Attributes.html). 




UIApplicationMain (https://developer.apple.com/documentation/uikit/1622933-uiapplicationmain)



Предлагается заменить его на более расширеный

```swift
public protocol AUIApplication: UIApplicationDelegate where Self: UIApplication {
  
  // MARK: Launching
  
  func willFinishLaunching()
  func willFinishLaunchingLocation()
  func didFinishLaunching()
  func didFinishLaunchingLocation()
  
  // MARK: States
  
  func willEnterForeground()
  func didBecomeActive()
  func willResignActive()
  func didEnterBackground()
  func willTerminate()
  
  // MARK: Memory Warning
  
  func didReceiveMemoryWarning()
  
}
```

этот метод вызывается когда наше приложение запустилось

```swift
- (BOOL)application:(UIApplication *)application 
didFinishLaunchingWithOptions:(NSDictionary<UIApplicationLaunchOptionsKey, id> *)launchOptions;
```

в launchOptions приходит информация о том по какой причине запустилось приложение


main.swift
https://developer.apple.com/swift/blog/?id=7
