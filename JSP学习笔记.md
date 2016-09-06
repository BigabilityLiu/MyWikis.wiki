<h3>常用标签</h3>
<% %>用于在<body>标签中加入java代码。例如
***SWIFT
<body>
<%
    for (int i = 0 ;i < 5 ; i++){
        out.println("<font size = " + i + ">Hello Sail</font>" + "<br />");
    }
%>
</body>
***
<%! %>用语在<head>和<body>之间声明java变量使用。
<%=表达式%>表示输出表达式

