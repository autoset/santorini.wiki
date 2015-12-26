# 소개

`Controller` Class에는 요청 받는 URI를 처리할 수 있는 메서드를 정의합니다.

# URI 만들기

아래 예제 코드는 `http://~~/sample/index` 주소를 생성하고, `sample/index`를 리턴하고 있습니다.

클라이언트의 요청을 받으면, `Santorini Framework`는 `sample/index`를 처리할 수 있는 `Viewer Resolver`를 찾으며,
`Viewer Resolver`는 `common-servlet.xml`에서 등록된 정보를 기반으로 설정된 우선 순위에 따라 처리됩니다.


```PHP
<?php

namespace example\front\home\controller;

use org\autoset\santorini\Controller;

use org\autoset\santorini\http\HttpServletRequest;
use org\autoset\santorini\http\HttpServletResponse;

class SampleController extends Controller
{
	/**
	 * @RequestMapping(value='/sample/index')
	 */
	public function index(HttpServletRequest $req, HttpServletResponse $res)
	{
		return "sample/index";
	}
}
```

**기본 설정된 값을 기준**으로 `Tiles` 설정 파일인 `/WEB-INF/config/tiles2def/tiles_def.xml`에 정의된 템플릿 명을 검색합니다.

만약 `tiles_def.xml` 에 아래와 같은 정의가 있다면 `sample/index` 요청에 대해 `/WEB-INF/php/sample/index.php` 파일을 읽어 들여 응답합니다.

```XML
	<definition name="sample/index" template="/WEB-INF/php/sample/index.php">
	</definition>
```

`Tiles` 설정이 없는 경우에는 `/WEB-INF/php/` 디렉토리 아래에서 해당 경로의 파일이 존재하는지 찾게 됩니다.
리턴 값은 아래와 같이 결합됩니다.

`/WEB-INF/php/` + `sample/index` + `.php`

위 2가지 뷰 리졸버를 통해서도 처리되지 않은 경우에는 빈 값을 응답합니다.
