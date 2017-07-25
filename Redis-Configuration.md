```yml
redis-ip: 127.0.0.1   #The IP of your redis server
redis-port: 6379   #The port of your redis server (You should not change this)
redis-password: password-here #The password of your redis server (If you do not have one then delete " password-here")

#Channels allow you to easily separate messages for different purposes.
#This server will only listen for the channels you specify, however, messages can be sent over any channel.
#Note that channels are CaSe SeNsItIvE.
#Variables can be accessed globally regardless of channels.

channels:
    - channel1
    - channel2
    - channel3
```