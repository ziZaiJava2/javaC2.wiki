#异常分类
异常从大类上分为两类：Error Exception 他们都继承于Throwable
* **错误 Error**: 错误(Error) 一般是指不可挽回的异常， 一旦程序出现了错误。 该程序会推出， 一般JVM会负责相关错误的处理。 程序不必关心。
* **异常 Exception**: 异常(Exception) 一般是指一些可以预见的，并且发生了以后可以补救挽回的问题可以用try{}catch{}来捕获异常并做补救措施。

#异常(Exception)
从行为上来看， 异常可以分为两种。 RuntimeException, CheckedException. Exception.class 本身是jdk中存在的一个类。
##RuntimeException(运行时异常)
*可能发生的问题，但是一般出现运行时异常的时候 都是因为程序代码本身问题引起。 所以java不会强制代码使用try catch去处理异常。
*不同于Error, 一般运行时异常发生时候一般只会影响一部分功能的正常工作。
*RuntimeException.class 是jdk真是存在的一个类。RuntimeException和所有继承它的异常都是运行时异常。

##CheckedException：
*jdk实际上是不存在一个类叫做CheckedException.class， 只是为了区分运行时异常(RuntimeException)取的名字。 
*除了RuntimeException.class 和继承于 RuntimeException.class 之外的异常都叫做 CheckedException。
*Java会强制代码进行异常处理。 声明抛出异常或者 用try catch 处理

##继承关系

## 异常的属性和方法 
message，printStackTrace()

## 自定义一个异常
通过继承于 Exception.class

##try-catch try-catch-finally

##throw, throws
