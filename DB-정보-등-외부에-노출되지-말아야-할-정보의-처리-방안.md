### ver. 2015.09.15
- Property를 개발 장비에서만 가지고 VCS에 등록하지 않는 형태로 진행.
- Maven builder를 이용하여 build 시 특정 위치의 properties를 classpath로 이동시킨 후 WAR로 생성하는 방법 사용 중
- WAS 기동 시 Classpath를 추가해서 Build되어 변화하는 Web Application에 종속적이지 않게 하는 방법도 있긴 하지만 Property가 업데이트될 시 deploy 때 빼먹을 가능성이 있음

- DB Connection 정보의 경우 제일 깔끔한건 WAS Connection Pool을 쓰는 것 아닐지.....
- 하지만 내부 연동 ip라던가... 서버 내부 경로라던가... 는 결국 property를 숨기는 수 밖엔...

> - 구현된 참고 소스 위치
> - https://github.com/kr-zephyr/private-project-devsvr/blob/master/pom.xml#L130-L132
> - https://github.com/kr-zephyr/private-project-devsvr/blob/master/src/main/java/com/sz21c/common/config/mybatis/MyBatisConfig.java#L21