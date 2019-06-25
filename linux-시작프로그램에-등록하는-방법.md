알아둘 상식
sh
/etc/init.d
service구동법
chkconfig 문법

처리절차
1. init.d 에 등록 shell script 등록
2. chkconfig 등록 --add order_send
3. chkconfig 권한 변경
4. 구동 확인

1. init.d 에 등록 shell script 등록

/etc/init.d 에 order_send로 아래와 같이 작성한다.
기존에는 별도로 프로그램이 종료 될 때마다 실행 해주었지만 번거로운 관계로 chkconfig를 사용하려 했으나 잘 안되었고 우여 곡절 끝에 등록 하였다.
345에 등록 .

```
#!/bin/sh

# order_send		This scripts runs 
#
# chkconfig: - 50 50
# description: Order_send is a cashq.boss_app alrim fcm, apns alrim server.
# try ten.
# processname: order_send

# Source function library.
. /etc/init.d/functions

RETVAL=0

start() {
  echo "Starting order_send"
	# Start daemons.
 # nohup /home/point/order_send/startw.sh 로 호출해야 백그라운드로 구동됨
 # 이것을 작업관리자에 등록하면 윈도우 서비스처럼 구동이 가능함.<단, 경로를 적절히 수정>
 /home/point/order_send/stop.sh >>"/home/point/order_send/killme.txt"
 
 ping 127.0.0.1 -c 4
 ps -ef | grep order_send/bin | grep java | grep -v grep | awk '{print $2}' | xargs kill -9
 /home/java/bin/java -Dfile.encoding=UTF-8 -classpath ".:/home/point/order_send/bin:/home/point/order_send/libs/mysql-connector-java-5.1.35.jar:/home/point/order_send/libs/log4j-1.2.17.jar" kr.co.cashq.order_send.ORDER_SEND /home/point/order_send 1>/dev/null 2>&1 &
	RETVAL=$?
	return $RETVAL
}


status() {
 STATUS=$(ps -ef|grep order_send/bin|grep java|grep order_send|awk 'BEGIN {FS=" "} {print $2}')
 if [ $STATUS > 0 ];then 
  echo "order_send processid : $STATUS is running"
 else
		echo "order_send terminated"
 fi
	RETVAL=$?
	return $RETVAL
}

stop() {
	echo "Shutting down order_send"
	RETVAL=$?
	ps -ef | grep order_send/bin | grep java | grep -v grep | awk '{print $2}' | xargs kill -9
	return $RETVAL
}

# See how we were called.
case "$1" in
  start)
  start
	;;
  stop)
	stop
	;;
  restart)
	stop
	start
	RETVAL=$?
	;;
  reload)
	killproc ${oddjobd} -HUP
	RETVAL=$?
  	;;
  condrestart)
	if [ -f /var/lock/subsys/oddjobd ]; then
	    stop
	    start
	    RETVAL=$?
	fi
	;;
  status)
	status
	;;
  *)
	echo $"Usage: $0 {start|stop|restart|condrestart|reload|status}"
	exit 1
esac

# 출처: https://itposting.tistory.com/6 [IT 관련 포스팅] 
exit $?
return $RETVAL
```

2. chkconfig 등록
```
chkconfig --add order_send
```

3. chkconfig 권한 변경
```
cd /etc/init.d/
chomd 755 order_send
chwon ?
 
chkconfig --level 345 order_send on
```
4. 구동 확인
```
service order_send start

service order_send restart

service order_send stop

service order_send status
order_send processid : 13357 is running

chkconfig --add order_send

# chkconfig --list|grep order_send
order_send      0:off   1:off   2:off   3:off   4:off   5:off   6:off
345에 구동 등록 

# chkconfig --level 345 order_send on

# chkconfig --list|grep order_send
order_send      0:off   1:off   2:off   3:on    4:on    5:on    6:off
```