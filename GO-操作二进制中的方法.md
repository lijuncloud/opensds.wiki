#GO 为什么要操作二进制
    在使用linux过程中，本地调试为root用户，执行机为普通用户，有些命令需要提权才能执行，为了不更改源代码，需要将需要提权的方法编译为二进制，供普通用户调用
# 操作流程,以一个简单例子演示
  GOPATH: E:\Go\GOPATH
  GOROOT: C:\Go\
  ## 步骤1：在GOPATH的src下新建一个main.go文件，将需要编译的方法放进去
     main.go文件内容：
     package main

     import(
        "demo"
        "fmt"
        "os"
      )

     func main() {
        var peo = &demo.People{
        "zhangsan", 
        25, 
        []string{"lisi", "wangwu"}, 
        "Jinlin China",
      }
      a:=peo.Add(1,2)
      fmt.Println(a)
      fmt.Println(os.Args[1])
     }    
## 步骤2：在GOPATH的src下新建一个demo文件夹，在demo文件夹中新建Add.go文件，内容如下：
   package demo
   type People struct {
	Username string
	Age      int
	Friend   []string
	Addr     string
   }

   func (p *People) Add(a, b int) int {
	return a + b
   }
## 步骤3：编译demo 
  使用go install demo编译demo包中的文件，编译的demo.a存放在%GOPATH%\pkg\windows_amd64下
  注意：如果只是需要调用二进制中的方法，后面两部不需要执行
## 步骤4：编译main.go
   go tool compile -I E:\Go\GOPATH\pkg\windows_amd64 main.go
   编译过后会生成一个main.o文件，E:\Go\GOPATH\pkg\windows_amd64为demo.o所在目录
## 步骤5：链接main.o
   go tool link -o main.exe -L E:\Go\GOPATH\pkg\windows_amd64 main.o
   执行后会生成一个main.exe文件，E:\Go\GOPATH\pkg\windows_amd64为demo.o所在路径
## 步骤6：执行main.exe
    main.exe hello
   执行结果：
    3
    hello