<h3>常用标签</h3>
<% %>用于在<body>标签中加入java代码。例如
```java
<body>
<%
    for (int i = 0 ;i < 5 ; i++){
        out.println("<font size = " + i + ">Hello Sail</font>" + "<br />");
    }
%>
</body>
```
<%! %>用于在head和body之间声明java变量使用。例如：
```java
<%!
    public int count;
    public String info(){
        return "Hello";
    }
%>
```
<%=表达式%>表示输出表达式,例如
```java
<%=count++%>
<!-- 等同于 -->
<%
    out.println(count++);
%>
```