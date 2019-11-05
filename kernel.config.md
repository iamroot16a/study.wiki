# kernel config value


### CONFIG_STACK_GROWSUP  
    * 스택이 상향으로 push되는 경우에 사용 (작은주소 -> 큰주소)
    * 대부분의 스택은 하향으로 push 된다. (큰주소 -> 작은주소)

### CONFIG_THREAD_INFO_IN_TASK
```
Select this to move thread_info off the stack into task_struct. 
To make this work, an arch will need to remove all thread_info fields except flags and fix any runtime bugs.

One subtle change that will be needed is to use try_get_task_stack() and put_task_stack() in save_thread_stack_tsk() and get_wchan().
```
    * task_struct 구조체안에 thread_info 구조체를 포함 시킬때 사용한다.
    * 이 옵션이 없을때 thread_info 구조체는 stack에 존재한다.

