다크모드를 on/off 할때 searchbar의 textColor가 계속 검은색으로 유지가 되어서 유저가 입력한 글자가 보이지 않는 현상이 발생하였습니다.

`searchController.searchBar.searchTextField.textColor` 로 서치바의 글자색을 변경하려고 하였으나 변경되지 않았습니다.

서치바의 배경색을 하얀색으로 설정하면 다크모드시에는 서치바의 배경색이 하얀색으로 변경되어 글자를 볼 수 있었습니다.

```swift
searchController.searchBar.searchTextField.backgroundColor = .white
```

<img width="365" alt="image" src="https://user-images.githubusercontent.com/42196410/228593070-5c04281c-6762-424f-a280-9c87f7b081d4.png">
