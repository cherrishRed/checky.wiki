
setting 화면에서 reminder, calendar의 속성을 변경해주고 뒤로가기를 눌렀을때 속성이 바뀐 값을 바로 업데이트 해주어야 하는데 바로 업데이트가 되지 않는 문제가 있었습니다. 이 문제를 해결하기 위해 Combine의 NotificationCenter.default.publisher를 활용하여 userdefault 값이 변경될 때마다 Publisher를 보내주고, 변경된 값을 업데이트 해주는 방식을 통해 문제를 해결하였습니다.
    
```swift
  var ChangedNotification = NotificationCenter.default
    .publisher(for: UserDefaults.didChangeNotification)
    
    
   .onReceive(ChangedNotification) { _ in
      color = fetchUserDefaultColor(calendarIdentifier: category.calendarIdentifier)
      if mode == .calendar {
        emoji = fetchUserDefaultEmoji(calendarIdentifier: category.calendarIdentifier)
      }  
```    