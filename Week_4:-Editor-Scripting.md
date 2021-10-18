## Execute In EditMode
에디터 스크립트를 작성할 때 'play mode'가 아닌 게임이 실행되지 않는 'edit mode'중에서도 특정 스크립트가 실행되도록 할 수 있다.

```
//Example WireBehaviour.cs
[ExecuteInEditMode]
```

이렇게 간단하게 editmode에서 스크립트를 실행할 수 있지만, 이 방법은 에디터 툴을 직접 만들 수 없다.
## 커스텀 에디터 생성
Unity에서 작성하는 스크립트는 기본적으로 Monobehaviour을 상속받는다. 이를 게임 오브젝트에 올려놓으면 Unity인스펙터에 표시가능한 모든 public 변수를 보고 편집할 수 있는 default interface가 표시된다. 커스텀 에디터는 이 default layout을 사용자가 선택하는 에디터 컨트롤로 대체하는 별도의 스크립트이다.

어떤 스크립트를 위한 커스텀 에디터를 만들고 싶다면 별도의 이름이 같지만 editor가 추가된 다른 스크립트를 작성해야 한다.

```
//Example WireBehaviourEditor.cs
using UnityEngine;
using UnityEditor;
[CustomEditor(typeof(WireBehaviour))]
[CanEditMultipleObjects]
```

 이 클래스는 Editor에서 파생되어야 한다.
CustomEditor 속성은 이 Editor script가 어떤 컴포넌트를 위해 동작해야하는지 Unity에 알린다. CanEditMultipleObject 속성은 사용자가 이 에디터 스크립트로 여러 오브젝트를 선택하고 모두 동시에 변경할 수 있음을 Unity에 알린다.

```
public class WireBehaviourEditor : Editor
{
 public override void OnInspectorGUI()
 {
  ~
 }
}
```
OnInspectorGUI는 Unity가 인스펙터에 에디터를 표시할때마다 실행이 된다. 

