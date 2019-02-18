## unlink
`int unlink(const char* pathname)`

将pathname指定的文件的链接数-1，但并不会直接删除文件，由操作系统根据文件的链接数以及是否有进程仍打开该文件来决定是否删除。
举例：
1. 用户fopen新建temp文件
2. ls 可以查看到temp文件
3.  用户unlink该文件
4. ls无法查看到文件
5. 用户进程仍然可以往文件中写入数据，证实文件并未被关闭

demo：[http://blog.chinaunix.net/uid-28852942-id-3688903.html](http://blog.chinaunix.net/uid-28852942-id-3688903.html)

## offsetof
`size_t offsetof(structName, memberName)`

返回结构体成员在结构体中的偏移字节数
demo：http://www.runoob.com/cprogramming/c-macro-offsetof.html

## WIFEXITED
`int WIFEXITED(pid_t status)`

判断程序是否正常退出，正常退出返回非零值

## __NR_gettid
`uint32_t thread_id=syscall(_NR_gettid)`

获取线程id

## strtoul

`unsigned long strtoul(const char* nptr, char** endptr, int base)`

将nptr代表的数字字符串方按base进制到十进制进行转换

## strchr

`char* strchr(const char *s, char *c) : 查找c在s中第一次出现的位置`

## strcspn

`size_t strcspn(const char *s, const char *reject): 从s开头的连续且没有任意一个字符属于reject的，返回这个子字符串长度`

## strspn

`size_t strspn(const char *s, const char *accept): 与strcspn相反，返回s开始的且均在accept中的字符串长度`

## strpbrk
`char *strpbrk(const char *s1, const char *s2): 查找s1中第一个含有s2中任意字符串的位置，并返回`


## strtok
`char  *strtok(char s[], const char* delim)`

源码

`    

    char *s;        
    
    const char *delim; 
 
{

    static char *lasts;

    register int ch;

    if (s == 0)
	s = lasts;
    do {
	if ((ch = *s++) == '\0')
	    return 0;
    } while (strchr(delim, ch));
    --s;
    lasts = s + strcspn(s, delim);
    if (*lasts != 0)
	*lasts++ = 0;
    return s;
}
`

使用：
1）一维分割：

`
int in=0;

char buffer[]="a,b,c";

char *p[3];

char *buf=buffer;

while((p[in++]=strtok(buf, ","))!=NULL) {

     buf=NULL;

}
`

2) 二维分割，对于二维情况使用strtok会将lasts破坏
源码：https://blog.csdn.net/sjin_1314/article/details/8242098
demo:https://www.jb51.net/article/43744.htm
