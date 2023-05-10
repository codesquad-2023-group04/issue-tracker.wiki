## 1. 약어 사용을 지양한다.

[Swift-API-Design-guidelines/naming/use-terminology-well](https://cozzin.gitbook.io/swift-api-design-guidelines/naming/use-terminology-well)

- 최대한 한눈에 잘 알아볼 수 있도록 단어나 구절을 풀어서 사용한다.

## 2. 강제 언래핑 사용을 지양한다.

- 예기치 않은 크래시를 피하기 위해 강제 언래핑 사용을 지양한다.
    - Storyboard에서 기본으로 제공하는 IUO에 대해서도 생각해볼 만한 지점인 것 같다.
    - memory warning을 상태에서는 UI가 내려가게 되는데, 그 때 접근하게 되면 앱이 crash 되기 때문
- 관련 Swift Lint Rule
    - [https://realm.github.io/SwiftLint/force_unwrapping.html](https://realm.github.io/SwiftLint/force_unwrapping.html)

## 3. 타입은 UpperCamelCase, 그 외에는 lowerCamelCase로 구성한다.

## 4. Delegate를 채택할 때는 extension을 사용해 구분한다.

```swift
class MyViewController: UIViewController {
  // class stuff here
}

// MARK: - UICollectionViewDataSource
extension MyViewController: UICollectionViewDataSource {
  // collection view data source methods
}

// MARK: - UICollectionViewDelegate
extension MyViewController: UICollectionViewDelegate {
  // collection view delegate methods
}

```

## 5. 현재 인스턴스의 자신을 참조할 때는 self키워드를 생략하지 않는다.

```swift
class ViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()
        self.doSomething() // Good 👍
        doSomething() // Bad 👎
    }

    func doSomething() {
        // do something
    }
}
```

- 타입의 응집도를 한눈에 확인할 수 있도록 하게 하기 위해 self키워드를 생략하지 않는다.
    - self키워드 함수 내에 존재 유무를 파악하여, 해당 함수는 다른 클래스 혹은 다른 타입에 존재해도 되는지 여부를 한눈에 판단하기 위함

## 6. import 는 최소화한다.

- UIKit를 Import했을 때 Foundation import하지 않는다.
- import 순서는 퍼스트파티 라이브러리가 먼저 나오고 서드파티 라이브러리가 나오는 순으로 구성한다.
- 각각의 순서는 알파벳 순을 따른다.
- 서드파티 라이브러리를 import를 할 경우 퍼스트파티 라이브러리와 한칸 공백으로 구분한다.

```
import UIKit

import Toaster

```

### 

## 7. 10-200 Rule을 적용한다.

- 객체지향을 의식적으로 연습하기 위해 함수는 10줄, 하나의 타입은 200줄을 갖도록 한다.
    - 만약 함수가 10줄, 타입이 200줄을 넘어간다면 함수를 나눌 수 있는지, 타입을 나눌 수 있는지 고민한다.
- 관련 SwiftLint Rule
- [type-body-length](https://realm.github.io/SwiftLint/type_body_length.html)
- [function-body-length](https://realm.github.io/SwiftLint/function_body_length.html)

## 8. 메서드 호출 시 파라미터가 4개 이상이라면 라인을 구분해서 쓴다.

```
let frame = CGRect(
    x: Int,
    y: Int,
    width: Int,
    height: Int
)

```

## 9. 상속을 하지 않는 class의 경우에는 final 키워드를 붙인다.

- 상속을 하지 않을 것이라는 것을 명시적으로 알린다.

## ⚒️ 코드 스타일 가이드를 고려하여 설정한 .swiftlint.yml

```
included:
  - IssueTracker
disabled_rules:
  - todo
  - trailing_whitespace

indentation_width:
  indentation_width: 4

force_unwrapping:
  severity: error

function_body_length:
  - 10 # warning
  - 20 # error

type_body_length:
  - 200 # warning
  - 400 # error

opt_in_rules:
  - force_unwrapping
  - indentation_width
  - sorted_imports
  - multiline_arguments
  - multiline_parameters_brackets

```

### 참고

- [swift-api-design-guidelines](https://cozzin.gitbook.io/swift-api-design-guidelines/)
- [StyleShare/swift-style-guide](https://github.com/StyleShare/swift-style-guide)