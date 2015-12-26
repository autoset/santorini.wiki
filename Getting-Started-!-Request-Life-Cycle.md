# 소개

Santorini Framework 요청 사이클은 `Spring Framework`와 처리 방식과 유사합니다.

다음과 같은 방식으로 Method의 주석으로 `@RequestMapping` 어노테이션(Annotation)을 기술하여 URI와 처리할 메서드를 연결시킬 수 있습니다.

**주의** : @RequestMapping은 반드시 PHP의 주석문 `//` 혹은 `/* */` 안에 정의되어 있어야합니다. PHP에서는 JAVA와 같은 @Annotation 문법(Syntax)이 없기 때문입니다.

```PHP
	/**
	 * @RequestMapping(value='/home')
	 */
	public function home(HttpServletRequest $req, HttpServletResponse $res)
	{
		return "front/home";
	}
```

# 처리 순서

`common-servlet.xml`에 등록된 `인터셉터(interceptor)`가 있다면, 요청 받은 URI를 처리할 `@RequestMapping` 어노테이션을 찾아 실행하기 이전에 우선 호출하여 실행됩니다.

1. `인터셉터` Class에 등록된 `preHandle()` 메서드 호출
2. URI를 처리할 수 있는 `@RequestMapping`이 있는 Class 인스턴스 생성
  1. `HttpServlet`의 `__construct()` 메서드 호출
  2. `Controller`의 `service()` 메서드 호출
  3. `Controller`를 상속 받은 클래스의 `init()` 메서드 호출
  4. URI를 처리할 수 있는 `@RequestMapping`이 정의된 Method 호출
3. `인터셉터` Class에 등록된 `postHandle()` 메서드 호출

* 등록된 `인터셉터`가 여러개일 경우, 등록된 순서대로 호출됩니다.

# 인터셉터 예제

인터셉터는 `org\autoset\santorini\handler\HandlerInterceptorAdapter`를 상속 받아 아래의 메서드를 필요에 따라 구현할 수 있습니다.

```PHP
class LoginCheckIntercepter extends HandlerInterceptorAdapter
{
	public function preHandle(HttpServletRequest &$request, HttpServletResponse &$response, &$handler)
	{
		// 요청받은 URI를 처리할 @RequestMapping 메서드를 실행하기에 앞서 실행될 로직을 기술
		// 리턴 값이 true일 경우, 다음 인터셉터 혹은 @RequestMapping 메서드가 호출됨.
		// 리턴 값이 false면, 해당 로직까지만 수행하고 종료됨.
		return true;
	}

	public function postHandle(HttpServletRequest &$req, HttpServletResponse &$resp)
	{
		// 요청받은 URI를 처리한 이후에 실행될 로직을 기술
	}

	public function afterCompletion(HttpServletRequest &$req, HttpServletResponse &$resp, &$handler)
	{
		// postHandle() 메서드가 실행 된 이후, 등록된 뷰 리졸버가 처리된 다음 수행될 로직을 기술
	}
}
```


# 요청 처리기 예제

요청 처리기는 `org\autoset\santorini\Controller` 상속 받는 `Class`에서 사용할 수 있으며, `Spring Framework`의 `@Controller` 어노테이션을 사용하는 것과 유사합니다.

```PHP
class HomeController extends Controller
{
	function init()
	{
		parent::init();
	}

	/**
	 * @RequestMapping(value='/home')
	*/
	public function home(HttpServletRequest $req, HttpServletResponse $res)
	{
		return "front/home";
	}
}
```

## @RequestMapping 어노테이션(Annotation) 참고사항
* `JAVA`의 `Spring Framework`와는 달리 메서드에만 위치할 수 있습니다.
* value 속성에 지정하는 값은 URI의 `PATH` 전체에 해당합니다.
* method, headers 속성을 지정할 수 있지만 `Santorini Framework`가 지원하는 기능은 없습니다. `개선 예정임`
* 메서드의 인자(argument)의 순서는 `HttpServletRequest`, `HttpServletResponse` 순으로 고정되어 있습니다. (JAVA와 달리 순서를 임의로 변경 할 수 없습니다.)
