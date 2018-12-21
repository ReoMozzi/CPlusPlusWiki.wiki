### constexpr이란?
C++11부터 지원되는 한정자(qualifier). 일반화된 상수 표현식(Generalized constant expression)을 사용할 수 있게 해주며, 일반화된 상수 표현식을 통해 **변수**나 **함수**, **생성자 함수**에 대하여 **컴파일 타임에 평가**될 수 있도록 처리해 줄 수 있다.
#### constexpr이 등장한 이유
C++에는 두 가지 다른 종류의 상수가 있음.
1. 런타임 상수(runtime constant) : 초기값을 런타임에서만 확인할 수 있는 상수. ex) 함수 parameter에 붙어있는 상수값, 런타임 때 사용자 입력에 의존하는 변수.
2. 컴파일 시간 상수(compile-time constant) : 컴파일 시간에 초기값을 확인할 수 있는 상수 (ex. 일반적인 const가 붙어있는 상수값)
사실 상수 값이 런타임인지 컴파일 시간인지 중요하지 않지만, C++에서 런타임 상수 대신에 컴파일 타임 상수를 요구하는 몇 가지 경우가 존재함 (ex. 고정 크기 배열의 길이를 정의하는 경우) 이에 따라 더 많은 특수성을 제공하기 위해 C++에서 *constexpr*을 도입함. _constexpr_ 키워드를 사용한 상수는 **컴파일 시간 상수**여야한다!
#### const와의 차이점?
1. const로 지정한 변수에 상수인 식을 대입하려고 하면 컴파일 오류가 나지 않지만, _constexpr_을 사용하면 반드시 상수인 식을 대입하거나 constexpr 키워드를 사용한 상수값을 대입해야 한다.
```
float i = 1.1f;
const float x = 42.5f;
const float y = i + 2.2f; // OK`
float z = 42.11f;`
constexpr float zoo = z + 3.2f; // error, 식에 상수값이 있어야합니다.`
constexpr float goo = 11.2f;`
constexpr float hoo = goo + 4.4f; // OK
------------------------------------------------
constexpr int _arraySize = 3;
std::array<int, _arraySize> tmp;  // OK
const int _arraySize = 5;
std::array<int, _arraySize> tmp;  // error!
```
2. constexpr은 함수, 생성자에서도 사용 가능하다.
```
constexpr int factorial(int n)
{
    // not local variables.
    // only one return.
    return n <= 1 ? 1 : (n * factorial(n-1));
}
```
But, 사용할 때 아래와 같은 제약들이 따른다.
- override된 함수가 아니어야 함.
- 반환값의 타입은 반드시 LiteralType이어야 함.