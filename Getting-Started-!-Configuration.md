# 소개

설정은 대부분 XML 파일에 의해 설정하도록 되어 있으나, 다음의 정보를 수정하고자 할 때에는 `servlet.php` 파일을 직접 수정해야 합니다. (`개선 대상 항목임`)

* 사용하는 DBMS 유형 정보

```PHP
define('DB_TYPE',	'mysql');
```

* 설정 XML 파일 위치 정보, URL 패턴 정보, 컴포넌트 스캔 정보 캐싱 여부

```PHP
$arrWebConfig = array(
			'contextConfigLocation'	=> 'WEB-INF/config/common-servlet.xml',
			'url-pattern'		=> array('*'),
			'alwaysReload'		=> !file_exists('WEB-INF/config/common-servlet.xml.contextComponentSacn.obj')
		);
```

* 시간대 정보

```PHP
date_default_timezone_set('Asia/Seoul');
```

* 메모리 사용 제한 정보

```PHP
ini_set("memory_limit", "1024M");
```

# 시스템 설정

시스템 전반적인 설정은 `WEB-INF/config/common-servlet.xml` 파일을 통해 할 수 있으며, 다음 항목을 지원합니다.

* 컴포넌트(현재는 Controller만 스캔)를 스캔할 위치 지정
```XML
	<context:component-scan base-package="example">
	</context:component-scan>
```

* 사용할 데이터 소스 설정 (MySQL의 사용 예)
```XML
    <bean id="dataSource" class="org.autoset.santorini.BasicDataSource">
        <property name="driverClassName" value="org.autoset.santorini.database.MysqlDriver"/>
        <property name="url" value="mysql://localhost:3306/example" />
        <property name="username" value="root"/>
        <property name="password" value="autoset"/>
    </bean>
```

* 인터셉터(Interceptor) 클래스 등록
```XML
	<mvc:interceptors>
		<bean class="example.common.interceptor.LoginCheckIntercepter"/>
	</mvc:interceptors>
```

* 뷰 리졸버 등록
```XML
	<bean id="tilesViewResolver" class="org.autoset.santorini.view.UrlBasedViewResolver" >
		<property name="viewClass" value="org.autoset.santorini.view.TilesView" />
		<property name="order" value="2" />
	</bean>

	<bean id="tilesConfigurer" class="org.autoset.santorini.view.TilesConfigurer">
		<property name="definitions">
			<list>
				<value>/WEB-INF/config/tiles2def/tiles_def.xml</value>
			</list>
		</property>
	</bean>

	<bean class="org.autoset.santorini.view.InternalResourceViewResolver">
		<property name="prefix" value="/WEB-INF/php/" />
		<property name="suffix" value=".php" />
		<property name="order" value="3" />
	</bean>
```

* 프로퍼티(Property) 처리기 등록

```XML
	<bean id="sysPropService" class="org.autoset.santorini.property.impl.PropertyServiceImpl" destroy-method="destroy">
		<property name="properties">
	        <map>
	        	<entry key="pageUnit" value="10"/>
	        	<entry key="pageSize" value="10"/>	
	        </map>
		</property>
		<property name="extFileName">
			<set>
		        <map>
		        	<entry key="encoding" value="UTF-8" />
		        	<entry key="filename" value="/WEB-INF/config/properties/system.properties" />
		        </map>
			</set>		
		</property>
	</bean>
```

* 예외(Exception) 처리기 등록

```XML
	<bean class="org.autoset.santorini.handler.SimpleMappingExceptionResolver">
		<property name="defaultErrorView" value="common/error_default"/>
		<property name="exceptionMappings">
			<props>
				<prop key="org.autoset.santorini.exception.DataAccessException">common/error_database</prop>
				<prop key="example.common.exception.HttpSessionRequiredException">common/error_session</prop>
			</props>
		</property>
	</bean>
```