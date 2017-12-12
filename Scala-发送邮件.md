## 使用QQ邮箱发送
```scala
def sendMail = Action{

    val to = "lxd1130471993@163.com"
    val cc = "xudong.liu@techcul.com"
    val from = "1130471993@qq.com"
    val user = "1130471993"
    val password = "..."//QQ邮箱生成的16位授权码
    val host = "smtp.qq.com"
    val port = 465

    var properties = new Properties()
    properties.put("mail.smtp.starttls.enable", "true")
    properties.put("mail.debug","true")
    properties.put("mail.smtp.auth", "true")

    val msf = new MailSSLSocketFactory();
    msf.setTrustAllHosts(true);
    properties.setProperty("mail.smtp.ssl.enable", "true");
    properties.put("mail.smtp.ssl.socketFactory", msf);

    val session = javax.mail.Session.getInstance(properties)

    try{
      val msg = new MimeMessage(session)
      msg.setFrom(new InternetAddress(from))
      msg.setRecipient(Message.RecipientType.TO,new InternetAddress(to))
      msg.setRecipient(Message.RecipientType.CC,new InternetAddress(cc))
      msg.setSubject("JavaMail Test")
      msg.setText("This is an E-mail from JavaMail test.")

      val transport = session.getTransport("smtp")
      transport.connect(host,port,user,password)//
      msg.saveChanges()
      transport.sendMessage(msg,msg.getAllRecipients)
      transport.close()
      Ok("success")
    }catch {
      case e: MessagingException => Ok("failed")
      case _: Throwable => Ok("failed")
    }
  }
```
## 使用163邮箱发送
更换一下设置即可
```scala
val host = "smtp.163.com"
val user = "lxd1130471993@163.com"
val password = "授权码"
```