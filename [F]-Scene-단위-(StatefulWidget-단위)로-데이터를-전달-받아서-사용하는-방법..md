화면을 Scene 이라는 단위의 이름으로 지정해서 사용하는 편.

Login 화면이라고 하면,

`class SceneLogin extends StatefulWidget { ... }`

이런 형태로 이름을 짓는 편.

..

먼저, 

데이터를 받으려고 하는 Scene 을 정리하면,

`class SceneBoxOpen extends StatefulWidget {
  final dynamic boxID;
  const SceneBoxOpen({Key? key, required this.boxID}) : super(key: key);
`

