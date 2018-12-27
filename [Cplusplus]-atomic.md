## atomic
* atomic class는 정수형 또는 포인터 타입에 대해 산술 연산(+,-,&,|,^)들을 atomic하게 수행할 수 있도록 해 주는 template class이다.
### atomic operation?
* 더이상 나눌 수 없는 연산이며 asm기준으로 명령어 딱 한줄!
* atomic operation은 Multi-Thread program에서 shared resource에 대해 여러 thread가 동시에 access하는 race condition을 막기위한 방법. 쉽게 말하면 동기화를 위한 방법 중 하나.
* atomic operation을 위한 조건
1. 모든 조작이 완료할 때까지 어떤 프로세스도 변경을 알지 못하도록 비가시적이여야 한다.
2. 조작중에 어느 하나라도 실패한다면 조작 전체도 실패하고 시스템의 상태를 조작 이전 상태로 복구해야 한다.
* atomic operation을 통해 얻고자 하는건
1. race condition으로 인한 예기치못한 동작을 피함.
2. 서로 다른 thread에서 write 순서를 맞추고 싶을 때.

## c++의 atomic class
```c++
template<typename T>
struct atomic;

// 정수형에 대한 완전 특수화
template<>
struct atomic<Intergral>;

// 포인터 타입에 대한 부분 특수화
template<typename T>
struct atomic<T*>;

// atomic_flag, atomic<bool>, atomic<T*>, atomic<int> atomic<T> 이렇게 크게 5개로 나눌 수 있음.
```
* atomic 객체간 복사생성/대입은 금지.
* atomic<type>에서 type이 다르면 다른 객체!!

## Appendix
### Lock free란?
* Lock 없이 연산을 즉시 완료할 수 있으면 Lock free.
* mutex나 critical section 같은 lock은 획득하지 못했을 시 thread sleep을 유발 -> 성능에 치명적
* lock은 원래 적을 수록 좋음.
* ex) InterlockedAdd(), InterlockedExchange(), InterlockedCompareExchange()
* Compare And Swap(CAS)로 잘알려짐.
### 표준 atomic types
* #include <atomic>
* 표준에서는, 오로지 이 타입들의 연산만이 원자적으로 사용될 수 있다! 아니면 lock 이용해야함.
* is_lock_free() 멤버함수를 가짐.
```c++
atomic<int> a;
cout << a.is_lock_free() << endl;
// 해당 객체가 lock-free이면 return true, 아니면 false return.
```

