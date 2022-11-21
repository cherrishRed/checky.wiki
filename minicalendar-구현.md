Monthly에 
`WeeklyView`의 `miniCalendar`를 구현해야 했습니다.

`MonthlyView`와 똑같은 매커니즘으로 작동하기 때문에 구현자체에는 큰 어려움이 없었습니다. 

중요한 점은 이번주가 몇번째 주 인지를 계산해서 표시해주고, 주차 이동시 변경이 되어야 하는 점 이었습니다. 

<img src="https://i.imgur.com/20NMhRG.png" width=300>
<p>

이런 코드를 통해서 계산을 ...

```swift
let dates = calendarHelper.extractMonthDates(date)
```
위의 코드를 실행하면 이번달의 모든 날짜와 
화면에 나와야 하는 전달과 다음달 날짜를 배열에 담아서 알려줍니다.
    
```swift
dates: [checky.DateValue(date: 2022-10-29 15:00:00 +0000, id: "8E4A8174-A595-45C2-B9D1-DBE1C3411F13", isCurrentMonth: false), 
        checky.DateValue(date: 2022-10-30 15:00:00 +0000, id: "18A478DA-6C4D-4B26-A1D9-B7C68DEF8859", isCurrentMonth: false), 
        checky.DateValue(date: 2022-10-31 15:00:00 +0000, id: "BEB93A04-EBD6-495B-AAED-EB72C7385D6C", isCurrentMonth: true), 
        checky.DateValue(date: 2022-11-01 15:00:00 +0000, id: "3A545389-0B3D-4709-A036-8DBF9A33A0E1", isCurrentMonth: true)
        ...
        // 이렇게 날짜들이 들어있어요
        ]
```
필요한 정보만 가져오기 위해서, 이번달 날짜가 맞는지? 몇 일인지를 스트링으로 나타내도록 하였습니다.
```swift
let dates = calendarHelper.extractMonthDates(date)
      .map { (dateValue) -> String in
        let isThisMonth = dateValue.isCurrentMonth ? "ThisMonth" : ""
        let dayString = dateValue.date.day
        return isThisMonth + dayString
      }
```
프린트문으로 찍어보면, 이런 결과가 나옵니다.
```swift
dates: ["30", "31", 
        "ThisMonth1", "ThisMonth2", "ThisMonth3", "ThisMonth4", 
        "ThisMonth5", "ThisMonth6", "ThisMonth7", "ThisMonth8", 
        "ThisMonth9", "ThisMonth10", "ThisMonth11", "ThisMonth12", 
        "ThisMonth13", "ThisMonth14", "ThisMonth15", "ThisMonth16", 
        "ThisMonth17", "ThisMonth18", "ThisMonth19", "ThisMonth20", 
        "ThisMonth21", "ThisMonth22", "ThisMonth23", "ThisMonth24", 
        "ThisMonth25", "ThisMonth26", "ThisMonth27", "ThisMonth28", 
        "ThisMonth29", "ThisMonth30", 
        "1", "2", "3"]
```
    
이제 dateHolder에 선택되어 있는 날짜가, 몇주차 인지 알면 됩니다!

```swift
let date = "ThisMonth" + date.day

// dateHolder에 선택되어 있는 날짜를 구한 후 "ThisMonth" 붙여주고 
// 그 날짜에 해당하는 index를 찾습니다.

guard let index = dates.firstIndex(of: date) else {
    return CGFloat(0)
}
```
<img src="https://i.imgur.com/DPQCpdS.png" width=500>

인덱스는 이런식으로 매겨지기 때문에, 
index / 7 을 하면 
1주차 인 경우 0, 
2주차인 경우 1
이런식으로 값이 나오게 됩니다. 

이번주 임을 나타내는 하얀 바가 
1주차 인 경우 0
2주차인 경우 16
3주차인 경우 32 

로 주차가 늘어날 때마다 offset 값이 변경 되어야 하기 때문에 
```swift
CGFloat(index / 7) * CGFloat(16)
```
아래의 로직을 추가 해 주었습니다.
    
완성된 로직을 아래 처럼 만들었습니다. 
```swift
  func minimunCalendarWeekheight(_ date: Date) -> CGFloat {
    let dates = calendarHelper.extractMonthDates(date)
      .map { (dateValue) -> String in
        let isThisMonth = dateValue.isCurrentMonth ? "ThisMonth" : ""
        let dayString = dateValue.date.day
        return isThisMonth + dayString
      }

    let date = "ThisMonth" + date.day
    
    guard let index = dates.firstIndex(of: date) else {
      return CGFloat(0)
    }
    
    return CGFloat(index / 7) * CGFloat(16)
  }
```