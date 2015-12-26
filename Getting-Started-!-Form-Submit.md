# 소개

GET/POST 방식으로 전달되는 파라미터 값을 아래 코드와 같이 `$this->getRequestParam('파라미터 명')` 메서드를 통해 획득할 수 있습니다. `Spring Framework`의 `@RequestParam`에 대응되지만, `Santorini Framework`에서는 어노테이션으로 제공되지 않습니다.

획득하고자 하는 파라미터의 값이 없거나, 빈 값일 경우 `NULL`이 리턴됩니다.

```PHP
<?php

namespace example\front\home\controller;

use org\autoset\santorini\Controller;

use org\autoset\santorini\util\ModelMap;

use org\autoset\santorini\http\HttpServletRequest;
use org\autoset\santorini\http\HttpServletResponse;

class SampleController extends Controller
{

	/**
	 * @RequestMapping(value='/sample/index')
	 */
	public function index(HttpServletRequest $req, HttpServletResponse $res)
	{
		// 파라미터 획득
		$email = $this->getRequestParam('email');

		// 뷰로 email 값 전달
		$this->model = new ModelMap();
		$this->model->addAttribute('email', $email);

		return "sample/index";
	}
}
```

# 필수 값 설정

아래 코드와 같이, 2번째 인자를 `true`로 하면 해당 파라미터는 필수 전달 값이 되며 전달되지 않은 경우 `Exception` 처리됩니다. (`추후, Exception 종류 구분되도록 개선 예정`)

```PHP
		$email = $this->getRequestParam('email', true);
```

# 기본 값 설정

아래 코드와 같이 3번째 인자를 통해 값이 전달되지 않은 경우 기본 할당될 값을 설정할 수 있으며, 2번째 인자 값은 `false`로 지정되어야 합니다.

```PHP
		$email = $this->getRequestParam('email', false, 'your-email@example.com');
```

# multipart/form-data 파일 처리

`multipart/form-data` 방식으로 전송되는 파일 데이터는 `$this->getRequestParam()` 메서드를 통해 획득할 수 있으며, `MultipartFile` 클래스의 인스턴스가 리턴됩니다.

`MultipartFile` 클래스는 `Spring Framework`의 `MultipartFile` 클래스와 동일한 인터페이스를 제공합니다.

```PHP
<?php

namespace example\front\home\controller;

use org\autoset\santorini\Controller;

use org\autoset\santorini\util\ModelMap;

use org\autoset\santorini\http\HttpServletRequest;
use org\autoset\santorini\http\HttpServletResponse;
use org\autoset\santorini\http\MultipartFile;

class SampleController extends Controller
{

	/**
	 * @RequestMapping(value='/sample/index')
	 */
	public function index(HttpServletRequest $req, HttpServletResponse $res)
	{
		// 파라미터 획득
		$imageFile = $this->getRequestParam('imageFile'); // new MultipartFile($_FILES['imageFile']);

		if (!$imageFile->isEmpty())
		{
			$imageFile->transferTo('/var/www/uploadedFile/'.$imageFile->getOriginalFilename());
		}

		return "sample/index";
	}
}
```