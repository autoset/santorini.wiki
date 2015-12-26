# 다운로드를 통해 설치

Santorini GitHub의 [Download Zip](https://github.com/autoset/santorini/archive/master.zip) 버튼을 눌러 ZIP 파일을 다운로드 합니다.

그리고 웹 서버의 `DOCUMENT_ROOT`에 압축을 해제합니다.
`servlet.php` 파일이 있는 폴더가 `DOCUMENT_ROOT`로 설정되어야 합니다.

압축 해제한 파일 중에 `ddl_example.sql` 파일에 기술된 쿼리를 MySQL 서버에서 실행하여, `session 테이블`과 `user 테이블`을 생성합니다.

# 서버 요구사항

Santorini 프레임워크는 몇 가지의 시스템 요구사항이 있습니다.

* PHP 5.3.5 이상

# 설정

설정이 거의 필요하지 않으므로 바로 개발을 시작해도 상관 없습니다.

아래의 파일들을 통해 할 수 있습니다.

* 시스템 전반적인 설정 : `WEB-INF/config/common-servlet.xml`
* Tiles 템플릿 설정 : `WEB-INF/config/tiles2def/tiles_def.xml`
* 애플리케이션 자체 설정 : `WEB-INF/config/properties/system.properties`

# 퍼미션

`WEB-INF/config` 폴더에는 `파일 쓰기` 권한이 필요합니다.
실시간으로 컨트롤러(Controller)에 정의된 `@RequestMapping` 어노테이션(Annotation)을 찾지 않고, 캐싱(Caching)된 파일을 통해 빠른 접근성을 제공합니다.

아래 파일들이 구동 과정에서 자동으로 생성됩니다.

* common-servlet.xml.contextComponentSacn.obj
* common-servlet.xml.parseAnnotation.obj

# 리소스 파일 위치

CSS, JS 파일 등의 정적인 리소스 파일들은 `DOCUMENT_ROOT` 폴더 아래에 위치해도 됩니다.

`.htaccess` 파일에 의해, 물리적으로 존재하는 파일은 해당 파일로 응답하고 물리적으로 존재하지 않는 경우에는 `servlet.php`에 의해 Santorini Framework에 의해 처리될 수 있도록 유도합니다.

`.htaccess` 파일의 내용은 아래와 같습니다.

```
RewriteEngine On

RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.*)$ servlet.php/$1 [L,QSA]
```

