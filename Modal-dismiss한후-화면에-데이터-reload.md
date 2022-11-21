```swift
private func closedModal() {
  NotificationCenter.default.post(name: Notification.Name("closedModal"), object: nil, userInfo: ["modal": true])
}
                                                      
```