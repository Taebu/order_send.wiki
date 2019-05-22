```java
import java.util.Timer;
import java.util.TimerTask;

/**
 * @author Taebu
 * timer 4 개를 선언하여 4개의 주문을 동시에 처리 할수 있도록, Timer 와 TimerTask 를 선언하고 구동 중여부를 판단 할 수 있는 변수를 선언 한다.
 * 
 * 그리고 구동 중이면 구동중이기에 구동 중인 Timer에게는 일을 시키지 않는다. 
 */
public class Example {

	public static int count1;
	
	public static Timer m_timer1,m_timer2,m_timer3,m_timer4;
	public static TimerTask m_task1,m_task2,m_task3,m_task4;
	public static boolean hasStarted1,hasStarted2,hasStarted3,hasStarted4;

	/* 생성자 초기화 변수 */
	Example(){
		hasStarted1 = false;
		hasStarted2 = false;
		hasStarted3 = false;
		hasStarted4 = false;
	}
	
	/* timer machine 1 호기 */
	static void timer_machine1(){
		m_timer1 = new Timer();
		m_task1 = new TimerTask(){
			private int count = 0;
			/* 주문 초기 진입시 무조건 초기 값은 0 값입니다. 승인시 "1"로 선언하고, 거절시 "2"로 선언 됩니다. */
			String order_result = "0";
			public void run() {
				hasStarted1 = true;
			    
				
				if(this.count<5){
					
					System.out.println("첫번째 머신이 주문을 시도 합니다. " + count + " 번째 아직 주문이 아직 승인되지 않았습니다 !!! ");
					this.count++;
				}
				
				if(count>4&&hasStarted1){
					System.out.println("cancel1 : "+count);
					m_timer1.cancel();
					hasStarted1 = false;
				}
			}
		};
		m_timer1.schedule(m_task1, 0,10000);
	}

	/* timer machine 2 호기 */
	static void timer_machine2()
	{
		m_timer2 = new Timer();
		m_task2 = new TimerTask(){
			private int count = 0;
			
			public void run() {

				hasStarted2 = true;
				
				if(count<5){
					System.out.println("두번째 머신이 주문을 시도 합니다. " + count + " 번째 아직 주문이 아직 승인되지 않았습니다 !!! ");
					count++;
				}
				
				if(count>4&&hasStarted2){
					System.out.println("cancel2 : "+count);
	
					m_timer2.cancel();
					hasStarted2 = false;
					
				}

				}
		};
		m_timer2.schedule(m_task2, 0,10000);
	}
	

	public static void main(String[] args) {

		count1 = 0;
		
		hasStarted1 = false;
		hasStarted2 = false;
		hasStarted3 = false;
		hasStarted4 = false;
		
		timer_machine1();
		timer_machine2();

		
		if(hasStarted1)
		{
			System.out.println("1호기 구동 중입니다.");
		}else{
			
			System.out.println("1호기 구동 중단 되었 습니다.");
		}

		if(hasStarted2)
		{
			System.out.println("2호기 구동 중입니다.");
		}else{
			System.out.println("2호기 구동 중단 되었 습니다.");
			
		}

		if(hasStarted3)
		{
			System.out.println("3호기 구동 중입니다.");
		}else{
			System.out.println("3호기 구동 중단 되었 습니다.");
			
		}

		if(hasStarted4)
		{
			System.out.println("4호기 구동 중입니다.");
		}else{
			System.out.println("4호기 구동 중단 되었 습니다.");
		}

		
	}
}

```
