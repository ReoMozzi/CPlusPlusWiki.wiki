## Brace initialization
C++에서 지금까지 사용해오던 초기화 방법은 2가지가 있었음.
1. 대입을 통한 복사 초기화(copy initialization)
```c++
int i = 3;
float f = 3.4f;
```
2. 괄호()를 사용한 직접 초기화(direct initialization)
```c++
int i(4);
double z(4.5f);
```
그러나, C++을 사용하는 사람이라면 대입(=) 연산의 무서움을 알고 있어야함!
객체간 복사생성자 호출에 관한 내용을 무시할 수 없기 때문임.. 이부분을 잘 생각해두어야함
## uniform initialization

### 등장 배경
* C++98에서 개발자가 원하는 초기화가 지원되지 않는 경우가 있었기 때문
* std::vector<int> v를 1,2,3으로 생성과 동시에 초기화 하는 방법은 여태까지 없었음.
* 다양한 초기화 구문으로 인한 혼란에서 벗어나고, 이전에 다룰 수 없었던 초기화까지 다루기 위해 등장
* 책에서는 uniform initialization으로 소개된 개념으로, braced initialization을 실행 구문으로 얘기함.

### 사용방법
```c++
// vector의 생성과 동시에 초기화
std::vector<int> v{1,2,3}; // 1,2,3으로 초기화 되는 vector 객체

// 비상수 멤버에 대한 초기화
int x{0}; // ok
int y = 0; // ok 
std::atomic<int> ai1{0}; // ok
```
### 특이사항

### built-in type에 대한 암묵적 축소 변환(implicit narrowing conversion)의 제한
```c++
double x,y,z;
...
int sum1{x+y+z}; // compiler error, x+y+z가 int의 범위보다 클 수 있기 때문에 불가능
int sum(x+y+z); // ok
int sum3 = x+y+z; // ok
```
### {} 초기화 사용의 단점
* auto와 {}를 같이 사용할 때 조심해야함. auto를 사용하면 추론이 발생하기 때문.
* ex) auto x = {1}; -> 이 경우 x를 std::initial_list로 추론함.
* 아래의 예제코드에도 { } braces initializer를 std::initializer_list로 추론함으로써 문제가 발생할 수 있음.
```c++
class Widget {
public:
  Widget(int i, bool b); // 1번 생성자
  Widget(int i, double d); // 2번 생성자
  Widget(std::initializer_list<long double> il); // 3번 생성자
  Operator float() const;
  ...
};

Widget w1(10, true); // -> 1번 생성자 호출
Widget w2{10, true}; // 10과 true가 long double로 묵시적 형변환이 일어나면서 3번 생성자 호출
Widget w3(10, 5.0);  // -> 2번 생성자 호출
Widget w4{10, 5.0};  // 10과 5.0가 long double로 묵시적 형변환이 일어나면서 3번 생성자 호출
Widget w5(w4);       // copy constructor 호출
Widget w6{w4};       // call braces initializer 호출 -> std::initializer_list constructor 호출 -> 복사생성자 호출
Widget w7(std::move(w4)); // move constructor 호출
Widget w8{std::move(w4)}; // std::initializer_list constructor 호출 -> move constructor 호출.
```
여기까진 문제가 없지만 아래의 케이스에서 축소변환으로 인해 문제가 발생할 수 있다.
```c++
class Widget {
public:
  ...
  Widget(std::initial_list<bool> il); // bool을 T타입으로 가짐.
  ...
};

Widget w{10, 5.0};  // -> compiler error. double에서 bool로 축소변환 되기때문에.
class Widget {
public:
  Widget(int i, bool b);  //1번 생성자
  Widget(int i, double d); // 2번 생성자
  Widget(std::initializer_list<std::string> il);
  ...
};

Widget w{10, 5.0}; // double to string으로 형변환 불가능, but 2번 생성자를 찾아서 호출하기 때문에 컴파일 에러 x
```

### Appendix
* 함수를 찾는 순서는 아래와 같음! 기억해두면 좋아요
1. 정확한 타입
2. 변환 가능한 타입
3. template
4. 가변인자 사용
5. error
