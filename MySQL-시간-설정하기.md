# MySQL 시간 설정

시간을 DB에 저장할 때 서버시간을 설정하고 저장한다면 DB와 서버에선 한국 시각으로 표시되지만, 실제 Api에서 저장하면 시간 정보는 UTC로 저장된다. 이를 해결하려고 Java code에서 추가하면

```java
    private static String seoulTime() {
        return ZonedDateTime.now(ZoneId.of("Asia/Seoul")).format(DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm"));
    }
```

그런데, DB에 저장할 땐 정확하게 한국 시각으로 저장되지만 Api출력할 땐 +9 추가 되어 출력한다. 이럴 때는 DB의 
time_zone을 변경하면 된다.

```sql
mysql> select @@global.time_zone,@@session.time_zone;
+--------------------+---------------------+
| @@global.time_zone | @@session.time_zone |
+--------------------+---------------------+
| SYSTEM             | SYSTEM              |
+--------------------+---------------------+
1 row in set (0.00 sec)

```

시간 설정 /etc/mysql/my.cnf 에서 변경하기

```shell
[mysqld]
**other variables**
default_time_zone='+00:00'

sudo service mysql restart
```

그 이후 확인하면 저장되는 시각은 한국 시각으로 저장된다.

추가적으로 mysql이 실행되지 않을 땐 설정파일 my.cnf에서 [mysqld]에서 잘못된 추가문을 넣었기 때문이다. 
그땐 꼭 지울것.

