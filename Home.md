Welcome to the MeiLiJiaZu wiki!
# 20180608,这一个多月很忙
# 极光的应用内消息
### 应用内消息文档虽然解释为不需要配置apns环境，但是必须要使用registerForRemoteNotificationConfig注册方法，在回调didRegisterForRemoteNotificationsWithDeviceToken方法里面注册token，设置alias别名，然后才能登陆成功，正常接收应用内消息。
# TIM腾讯云即时通讯
### 目前项目里面使用的是美洽在github上面开源的UI库