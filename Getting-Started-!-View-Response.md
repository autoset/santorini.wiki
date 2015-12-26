# 소개

응답에 사용될 뷰는 기본적으로 `common-servlet.xml`에서 정의된 순서대로 참조되어 사용되며, 임의로 지정하고자 할 때에는 `ModelAndView` 클래스를 통해 응답 뷰를 고정할 수 있습니다.

뷰에 전달될 값은 `ModelMap` Class의 인스턴스로 전달해야 하며, `common-servlet.xml` 파일 정의에 따라 처리되는 경우에는,  `Santorini Framework`에서는 `반드시` `$this->model` 변수를 통해 전달해야 합니다.

```PHP
<?php

namespace example\front\home\controller;

use org\autoset\santorini\Controller;

use org\autoset\santorini\util\ModelMap;
use org\autoset\santorini\ModelAndView;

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

	/**
	 * @RequestMapping(value='/sample/index.json')
	 */
	public function indexJson(HttpServletRequest $req, HttpServletResponse $res)
	{
		// 파라미터 획득
		$email = $this->getRequestParam('email');

		// 뷰로 email 값 전달
		$model = new ModelMap();
		$model->addAttribute('email', $email);

		return new ModelAndView('JSONView', $model);
	}
}
```

# 뷰에서 모델 값 참조

지정된 뷰에서는 컨트롤러에서 전달 받은 값을 아래 코드와 같이 `$model` 변수를 통해 획득할 수 있습니다.

```PHP
<?=$model->get('email');?>
```
