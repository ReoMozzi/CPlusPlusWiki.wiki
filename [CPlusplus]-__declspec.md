## __declspec?
* DLL(dynamic library)에서 function, variable, class를 import, export하려면 DLL상의 EAT(Export Address Table)에 함수의 위치를 나타내도록 해주는 지시자. 
* export 할 때는 꼭 __declspec(dllexport) 지시자를 붙여야한다!
* import 할 때는 함수 원형이 __declspec(dllimport)로 정의되지 않았어도 DLL에서 제공된 함수를 사용할 수 있다.
* But, 성능상 __declspec(dllimport) 지시자를 사용하자!
```c
/// API export/import Header
#ifdef CALLEE_EXPORTS
#define CALLEE_API __declspec(dllexport)
#else
#define CALLEE_API __declspec(dllimport)
#endif

CALLEE_API DWORD __stdcall no_no_stdcall(DWORD);   // WINAPI
CALLEE_API DWORD __cdecl no_no_cdecl(DWORD);       // CDECL
CALLEE_API DWORD __fastcall no_no_fastcall(DWORD); // FASTCALL
```
* 위 헤더 파일의 핵심은 모듈을 제공하는 쪽과 사용하는 쪽에서 동일한 하나의 헤더 파일을 공유해서 사용하도록 하는 것!
* 프로젝트의 Preprocessor definitions에 특별히 CALLEE_EXPORTS를 선언하지 않은 사용자 프로젝트에서는 함수를 __declspec(dllimport)형식으로 정의해서 링크하게 됨.

### __declspec 지시자를 쓴 것과 안쓴것의 차이?
```c
DWORD __stdcall no_no_stdcall(DWORD);
__declspec(dllimport) DWORD __stdcall no_no_stdcall(DWORD);


// 1. 함수원형 앞에 __declspec(dllimport) 지시자를 사용해서 호출한 경우
0x01000000 : CALL DWROD PTR [0x56780000]; // CALL DWROD PTR[__imp__MyFunc];

// 2. __declspec(dllimport)없이 호출할 경우
0x01000000 : CALL 0X12340000;
0x12340000 : JMP DWROD PTR[0x56780000];
...
0x56780000 : real function address(IAT : Import Address Table 주소)
```
* 위의 코드에서 컴파일러는 `myFunc`을 참조하는 것이 아니라 `__imp__MyFunc`을 참조하는 코드(Stub Code)를 만들어 놓음.
* 이후 링커는 함수 이름에 붙어있는 `__imp__` prefix를 보고 외부 DLL에 존재하는 함수를 직접 호출한다는 사실을 알게됨.
* `__imp__`는 컴파일러가 붙여줌. 