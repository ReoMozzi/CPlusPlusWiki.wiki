## constexpr이란?
C++11부터 지원되는 한정자(qualifier). 일반화된 상수 표현식(Generalized constant expression)을 사용할 수 있게 해주며, 일반화된 상수 표현식을 통해 **변수**나 **함수**, **생성자 함수**에 대하여 **컴파일 타임에 평가**될 수 있도록 처리해 줄 수 있다.

***
### const와의 차이점?
1. const로 지정한 변수에 상수인 식을 대입하려고 하면 컴파일 오류가 나지 않지만, constexpr을 사용하면 반드시 상수인 식을 대입하거나 constexpr 키워드를 사용한 상수값을 대입해야 한다.
`float i = 1.1f;
 const float x = 42.5f;
 const float y = i + 2.2f; // OK
 --------------------------------
 float z = 42.11f;
 constexpr float zoo = z + 3.2f; // error, 식에 상수값이 있어야합니다.
 constexpr float goo = 11.2f;
 constexpr float hoo = goo + 4.4f; // OK
`