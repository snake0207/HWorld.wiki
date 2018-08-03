## Thread 구현 방법
* Thread 클래스를 상속
* Thread 클래스 상속의 경우 다른 클래스를 상속받을 수 없음
 MyThread t = new MyThread()
* Runnable interface 구현
> Runnable interface를 정의한 클래스의 인스턴스를 생성 후 Thread 클래스의 인스턴스 생성 시 인자로 넘겨줘야 한다
> Runnable r = new RunnableClass()
> Thread t = new Thread(r)