### 지난주 변경점에 대한 고찰.
1. 저번주의 멘토링 결과 inport와 outport의 필요성에 대해 부정적인 결론을 도출하였다.
-> 하지만 이번주에 고심해본 결과 여러 종류의 gate와 연결이 될때, 동일한 컴포넌트를 가져오고 싶었고 그로인해 공통의 gatebehaviour 혹은 input output port 스크립트가 필요하다는 결론을 내렸다.
2. 연결 게이트끼리 오브젝트를 지정하는 방법에 대하여 저번주에는 직접 오브젝트를 지정하는 방식을 택하였다. 하지만 사전에 오브젝트를 지정해서 연결시키기가 너무 불편하다는 단점을 발견하였다.
-> 지난 주에는 rigidbody2d 옵션을 continuous에 always awake로 설정하여 OnTriggerStay2D를 작동시켰다. 하지만 이 것이 필요없다는 판단의 근거는 런타임상에서 게이트를 조작할 일이 없다는 것이었다. -> OnTriggerEnter2D를 사용한다면 어떨까. -> OnTriggerEnter2D를 사용하여 프로그램이 시작할때 collision한 오브젝트를 받아온다.(어짜피 런타임상에서 게이트 이동에 대한 조작은 없을 것이기 때문에

## Unity Rigidbody2D
https://docs.unity3d.com/ScriptReference/Rigidbody2D.html
Rigidbody2D component를 추가하면 물리엔진의 제어 하에 놓이게 된다. 그 자체로 sprite가 중력에 영향을 받고 force를 사용하여 script에서 영향을 받는다는 것을 의미한다. 이러한 동작은 전적으로 Unity physics system에서 비롯됩니다.
### body type
1. dynamic: 