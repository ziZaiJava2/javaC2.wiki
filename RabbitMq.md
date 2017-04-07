# 安装
* 安装 erlang环境 http://www.erlang.org/downloads
* 安装rabbitMQ 

# 配置  
用rabbitmqctl.bat命令    https://www.rabbitmq.com/man/rabbitmqctl.1.man.html

## 添加用户 用户名 test  密码 test
%RabbitMQ_HOME%/sbin/rabbitmqctl.bat add_user test test

## 创建vhost  创建一个名字为my_test 的vhost
%RabbitMQ_HOME%/sbin/rabbitmqctl.bat add_vhost /my_test


## 配置用户权限 
rabbitmqctl.bat set_permissions -p /my_test test ".*" ".*" ".*"

## 开启rabbitmq 管理插件
rabbitmq-plugins.bat enable rabbitmq_management
http://127.0.0.1:15672/      guest/guest


# Demo
## P2P
Sender 把消息发送到指定的Queue, Receiver从指定的Queue拿消息

Sender
```java
package p2p.sender;

import java.util.concurrent.TimeoutException;

import com.rabbitmq.client.Channel;
import com.rabbitmq.client.Connection;
import com.rabbitmq.client.ConnectionFactory;

public class Sender {

    private final static String QUEUE_NAME = "test_queue";
    public static void main(String[] argv) throws java.io.IOException, TimeoutException {
        ConnectionFactory factory = new ConnectionFactory();
        factory.setHost("localhost");
        factory.setUsername("test");
        factory.setPassword("test");
        factory.setVirtualHost("/my_test");
        Connection connection = factory.newConnection();
        Channel channel = connection.createChannel();
        
        channel.queueDeclare(QUEUE_NAME, false, false, false, null);
        
        String message1 = "Hello World1!";
        channel.basicPublish("", QUEUE_NAME, null, message1.getBytes());
        System.out.println(" [x] Sent '" + message1 + "'");
        
        
        String message2 = "Hello World2!";
        channel.basicPublish("", QUEUE_NAME, null, message2.getBytes());
        System.out.println(" [x] Sent '" + message2 + "'");
        
        
        String message3 = "Hello World3!";
        channel.basicPublish("", QUEUE_NAME, null, message3.getBytes());
        System.out.println(" [x] Sent '" + message3 + "'");
        
        
        String message4 = "Hello World4!";
        channel.basicPublish("", QUEUE_NAME, null, message4.getBytes());
        System.out.println(" [x] Sent '" + message4 + "'");
        
        channel.close();
        connection.close();
    }
}
```

Receiver
```java
package p2p.receiver;

import java.io.IOException;
import java.util.concurrent.TimeoutException;

import com.rabbitmq.client.AMQP;
import com.rabbitmq.client.Channel;
import com.rabbitmq.client.Connection;
import com.rabbitmq.client.ConnectionFactory;
import com.rabbitmq.client.Consumer;
import com.rabbitmq.client.DefaultConsumer;
import com.rabbitmq.client.Envelope;

public class Receive1 {

    private final static String QUEUE_NAME = "test_queue";
    private final static String receiver = "Receive1"; 

    public static void main(String[] argv)
            throws java.io.IOException, java.lang.InterruptedException, TimeoutException {

        ConnectionFactory factory = new ConnectionFactory();
        factory.setHost("localhost");
        factory.setUsername("test");
        factory.setPassword("test");
        factory.setVirtualHost("/my_test");
        Connection connection = factory.newConnection();
        Channel channel = connection.createChannel();

        channel.queueDeclare(QUEUE_NAME, false, false, false, null);

        Consumer consumer = new DefaultConsumer(channel) {
            @Override
            public void handleDelivery(String consumerTag, Envelope envelope,
                    AMQP.BasicProperties properties, byte[] body) throws IOException {
                String message = new String(body, "UTF-8");
                
                System.out.println(" Receive1 received '" + message + "'");
            }

        };


        channel.basicConsume(QUEUE_NAME, true, consumer);
        System.out.println(" [*] Waiting for messages. To exit press CTRL+C");

        Thread.currentThread().sleep(100000000);
    }
}
```

## publish-subscibe
订阅机制是在前面queue的基础上加了一层 exchange

Publisher
```java
package exchange.publisher;

import java.util.concurrent.TimeoutException;

import com.rabbitmq.client.BuiltinExchangeType;
import com.rabbitmq.client.Channel;
import com.rabbitmq.client.Connection;
import com.rabbitmq.client.ConnectionFactory;

public class Publisher {
//    private final static String QUEUE_NAME = "test_queue";
    public static void main(String[] argv) throws java.io.IOException, TimeoutException {
        ConnectionFactory factory = new ConnectionFactory();
        factory.setHost("localhost");
        factory.setUsername("test");
        factory.setPassword("test");
        factory.setVirtualHost("/my_test");
        Connection connection = factory.newConnection();
        Channel channel = connection.createChannel();
        
        channel.exchangeDeclare("news", BuiltinExchangeType.FANOUT);
        channel.exchangeDeclare("tech", BuiltinExchangeType.FANOUT);
        
        String message1 = "news1!";
        channel.basicPublish("news", "", null, message1.getBytes());
        System.out.println(" [x] Sent '" + message1 + "'");
        
        
        String message2 = "news2!";
        channel.basicPublish("news", "", null, message2.getBytes());
        System.out.println(" [x] Sent '" + message2 + "'");
        
        
        String message3 = "tech1!";
        channel.basicPublish("tech", "", null, message3.getBytes());
        System.out.println(" [x] Sent '" + message3 + "'");
        
        
        String message4 = "tech2!";
        channel.basicPublish("tech", "", null, message4.getBytes());
        System.out.println(" [x] Sent '" + message4 + "'");

        
        channel.close();
        connection.close();
    }
}
```

Subscriber
```java
package exchange.subscriber;

import java.io.IOException;
import java.util.concurrent.TimeoutException;

import com.rabbitmq.client.AMQP;
import com.rabbitmq.client.BuiltinExchangeType;
import com.rabbitmq.client.Channel;
import com.rabbitmq.client.Connection;
import com.rabbitmq.client.ConnectionFactory;
import com.rabbitmq.client.Consumer;
import com.rabbitmq.client.DefaultConsumer;
import com.rabbitmq.client.Envelope;

public class NewsSubscriber {

    public static void main(String[] argv)
            throws java.io.IOException, java.lang.InterruptedException, TimeoutException {

        ConnectionFactory factory = new ConnectionFactory();
        factory.setHost("localhost");
        factory.setUsername("test");
        factory.setPassword("test");
        factory.setVirtualHost("/my_test");
        Connection connection = factory.newConnection();
        Channel channel = connection.createChannel();

        channel.exchangeDeclare("news", BuiltinExchangeType.FANOUT);
        String queueName = channel.queueDeclare().getQueue();
        channel.queueBind(queueName, "news", "");

        Consumer consumer = new DefaultConsumer(channel) {
            @Override
            public void handleDelivery(String consumerTag, Envelope envelope,
                    AMQP.BasicProperties properties, byte[] body) throws IOException {
                String message = new String(body, "UTF-8");
                
                System.out.println(" NewsSubscriber1 received '" + message + "'");
            }

        };


        channel.basicConsume(queueName, true, consumer);
        System.out.println(" [*] Waiting for messages. To exit press CTRL+C");

        Thread.currentThread().sleep(100000000);
    }
}

```