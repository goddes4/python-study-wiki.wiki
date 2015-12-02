```
.
├── module.py
└── package
    └── __init__.py
```

```py
import package # json
import module # os, time
```

```
├── module.py
└── package1
    ├── __init__.py
    └── package2
        ├── __init__.py
        ├── submodule.py
        └── package3
            └── __init__.py
```
다중 계층의 패키지를 import 하는 경우 하위에 이어지는 패키지의 `__init__.py`이 호출된다.<br>
예를 들어, `package2`의 `__init__.py` 에서 submodule 을 import 했다고 가정하면 나중에 `package3`의 내용만을 사용하고자 <br>
`import package1.package2.package3` or `from package1.package2 import package3` 를 구문을 호출해도 `submodule`도 같이 로딩된다.
```py
import package1.package2.package3
import package1.package2.submodule
```

```py
from package1.package2 import package3
from package1.package2 import submodule
```

```py
from package1.package2.submodule import some_function
import package1.package2.submodule.some_function  # not allowed.
```