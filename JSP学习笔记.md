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
<%! %>用于声明java变量使用。例如：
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
<!-- OR -->
      <form action="login" onsubmit="return validate_form(this)" method="post">
        Email: <input type="text" id="email" size="30" value=<%=request.getParameter("email")%>>
        Password: <input type="text" id="password" size="30" value=<%=request.getParameter("password")%>>
        <input type="submit" value="Submit">
      </form>
```
<h4>
常用把汉字编码转型和转换回来的操作
```java
java.net.URLEncoder.encode(name,"gbk")
```
```java
java.net.URLDecoder.decode(c.getValue(),"gbk")
```