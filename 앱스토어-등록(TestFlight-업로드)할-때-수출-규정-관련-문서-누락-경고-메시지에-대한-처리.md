
<img width="425" alt="image" src="https://user-images.githubusercontent.com/42196410/228595440-901c3f67-dc92-4b04-a02b-8820300235b1.png">

해결: 

1) 단순히 `관리` 버튼을 누르고 `아니오`를 누르면 임시적으로 해결은 되지만, 앱 빌드시 해당 메시지가 계속 나타날 수 있으므로 영구히 해결하려면 2번을 따르는것이 좋습니다.  

2) info.plist에 App Usese Non-Exempt Encryption 항목을 NO로 설정합니다.

<img width="682" alt="image" src="https://user-images.githubusercontent.com/42196410/228595753-9075c03f-ef66-467f-bd8d-065110c8ade9.png">


3) 코드로 작성하는법은 아래와 같습니다.

```swift
<key>ITSAppUsesNonExemptEncryption</key>
<false/>
```