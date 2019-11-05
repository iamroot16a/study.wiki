# fork.c   

### ??? init_task의 stack 초기값 설정 ??? 



### set_task_stack_end_magic()
```  
void set_task_stack_end_magic(struct task_struct *tsk)
{
	unsigned long *stackend;

	stackend = end_of_stack(tsk);
	*stackend = STACK_END_MAGIC;	/* for overflow detection */
}
```
주어진 tsk(task_struct)의 스택의 끝에(마지막 push) 특정 값(MAGIC number)을 설정한다.  
이 값은 스택이 overflow가 발생했는지 판단할때 사용한다.


### end_of_stack()
```  
/*
 * Return the address of the last usable long on the stack.
 *
 * When the stack grows down, this is just above the thread
 * info struct. Going any lower will corrupt the threadinfo.
 *
 * When the stack grows up, this is the highest address.
 * Beyond that position, we corrupt data on the next page.
 */
static inline unsigned long *end_of_stack(struct task_struct *p)
{
#ifdef CONFIG_STACK_GROWSUP
	return (unsigned long *)((unsigned long)task_thread_info(p) + THREAD_SIZE) - 1;
#else
	return (unsigned long *)(task_thread_info(p) + 1);
#endif
}
```
* 주어진 task_struct의 스택의 끝을 리턴한다.  
* CONFIG_STACK_GROWSUP의 설정에 따라 스택의 끝을 다르게 계산한다.  


