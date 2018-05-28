
1. 创建 GLSL 程序：glCreateProgram
2. 加载 shader 代码：glShaderSource 和 glCompileShader
3. attatch shader 代码：glAttachShader
4. 链接 GLSL 程序：glLinkProgram
5. 使用 GLSL 程序：glUseProgram
6. 获取 shader 代码中的变量索引：glGetAttribLocation
7. 启用 vertex：glEnableVertexAttribArray
8. 绑定 vertex 坐标值：glVertexAttribPointer

Vclip = Mprojection * Mview * Mmodel * Vlocal