
# What is Roslyn
Roslyn是微软开源的.net编译器。编译器支持C#和VB代码编译，并提供丰富的代码分析API。

# How to install Roslyn
Visual Studio中安装，在Package Manager Console：`Install-Package Microsoft.CodeAnalysis -Version 1.1.1 `

在非Visual Studio中，使用`nuget`命令行工具：
```
nuget install Microsoft.Net.Compilers   # Install C# and VB compilers
nuget install Microsoft.CodeAnalysis    # Install Language APIs and Services
```
以下以Visual Studio中为例。

# How Roslyn work
Roslyn将C#源码解析为SyntaxTree，分为3部分：Syntax Nodes，Syntax Tokens和Trivia。以如下代码为例：
``` c#
    class TestFindReference
    {

        public void test()
        {
           
        }
      
    }
```
在`Syntax Visualizer`中可以显示Syntax Tree的节点信息


