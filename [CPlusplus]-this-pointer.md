## this pointer
* instance를 가리키는 포인터이자, 자기자신을 가르키는 포인터. 
* C와 C++의 가장 큰 차이점

## calling class method through nullptr class pointer
* 기본적이지만 중요한 개념. instance에 nullptr을 대입하고 function call이 가능한가?
* **가능하다.** But, Undefined Behavior을 유발할 수 있다.
```c++
class Test {
public:
  int a = 1;
  Test() {
      cout << "constructor call" << endl;
  }
  void print() {
      cout << "print test" << endl;
  }
  void dereference() {
      a = 5;
  }
};
...
int main() {
   Test* a = nullptr;
   a->print();  // ok
   // a->print()를 디스어셈블 해보면 실제로 print 함수를 호출하는건 a object와 독립적인 일.
   // internal code로 변환해보면
   // struct _Test {
   //    int a = 5;
   // }
   // void _test_print(Test* this); 
   // 따라서, 우리가 a = nullptr을 넣더라도 this pointer가 null이 되는것임.
   a->dereference();  // error
   // But, a->dereference 함수내에 a에 접근하는건 조금 다른일.
   // dereference 함수에서 a = 5;로 접근하는 일은 this->a = 5;하고 같은 말인데
   // 우리는 this에 nullptr을 집어넣었으니 이것은 Undefined Behavior이 되버림. 그래서 crash!
}
```
