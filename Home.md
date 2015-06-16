Welcome to the wiki-syntax-practice wiki!

  
{| border="1"
|-
|  
== Contents ==
  
* [[Python Style Guide]]

|}
----
 
= Python Style Guide =
 
[[BR]] [[BR]]

 
== Imports ==
 
* 한줄에 여러 import 대상을 선언하지 말것
 
{{{
Yes: import os

 
<pre>
    import sys

</pre>
 
No: import sys, os
}}}

 
* 특정 모듈에 속한 경우는 허용
 
{{{
from subprocess import Popen, PIPE
}}}

 
* imports 그룹 순서
 
<pre>
1. standard library imports
2. related third party imports
3. local application/library specific imports



</pre>
 
* full pathname 을 사용 (가독성 및 실수 방지)
 
{{{
import mypkg.sibling
from mypkg import sibling
from mypkg.sibling import example
}}}

 
* import &#60;module&#62; import * 사용을 자제
 
----
 
== Naming Conventions ==
 
<pre>
|| *Type* || *Public* || *Internal* ||
||Packages||{{{lower_with_under}}}|| ||
||Modules||{{{lower_with_under}}}||{{{_lower_with_under}}}||
||Classes||{{{CapWords}}}||{{{_CapWords}}}||
||Exceptions||{{{CapWords}}}|| ||
||Functions||{{{lower_with_under()}}}||{{{_lower_with_under()}}}||
||Global/Class Constants||{{{CAPS_WITH_UNDER}}}||{{{_CAPS_WITH_UNDER}}}||
||Global/Class Variables||{{{lower_with_under}}}||{{{_lower_with_under}}}||
||Instance Variables||{{{lower_with_under}}}||{{{_lower_with_under (protected) or __lower_with_under (private)}}}||
||Method Names||{{{lower_with_under()}}}||{{{_lower_with_under() (protected) or __lower_with_under() (private)}}}||
||Function/Method Parameters||{{{lower_with_under}}}|| ||
||Local Variables||{{{lower_with_under}}}|| ||


</pre>

----
 
== Programming Recommendations ==
 
* if x 구문은 if x is not None 으로 사용할 때 주의해야 한다. (대상 변수가 Boolean 이면 사용하지 말것)
 
{{{
e.g) 변수나 전달인자등의 데이터의 기본값이 None 인지 다른 값인지 확인할 때, 다른값이 False 라면 None 이 아님을 체크 할 수 없다. 
}}}

 
* None or singleton object 는 == 로 비교하지 말고, is or is not 를 사용해야 함
 
{{{
- == or != 은 __eq__ 메소드를 호출하는데, __eq__ 를 재정의 했을 경우 오류 발생
}}}

 
* True or False 는 ==, != 로 비교하지 말고, if check: 로 비교
 
* not ... is 구문 대신에 is not 구문 사용
 
* 람다식 대신에 def 문 사용
 
{{{
Yes:

 
<pre>
  def f(x): return 2*x

</pre>
 
No:

 
<pre>
  f = lambda x: 2*x

</pre>
 
}}}

 
* Use ''.startswith() and ''.endswith() instead of string slicing to check for prefixes or suffixes.
 
* startswith() and endswith() are cleaner and less error prone. For example:
 
{{{
Yes: if foo.startswith(&#39;bar&#39;):
No: if foo[:3] == &#39;bar&#39;
}}}

 
* For sequences, (strings, lists, tuples), use the fact that empty sequences are false.
 
{{{
Yes: if not seq:

 
<pre>
    if seq:

</pre>
 
No: if len(seq)

 
<pre>
    if not len(seq)

</pre>
 
}}}

 
* Don&#39;t compare boolean values to True or False using == .
 
{{{
Yes: if greeting:
No: if greeting == True:
Worse: if greeting is True:
}}}

