
[Sumber Artikel](https://codedestine.com/redis-jedis-pub-sub-java/)

Setup java
```
<dependency>
  <groupId>redis.clients</groupId>
  <artifactId>jedis</artifactId>
  <version>3.0.1</version>
</dependency>
```
Subscribe to channels

```
import redis.clients.jedis.Jedis;
import redis.clients.jedis.JedisPubSub;
 
public class ChannelSubscribe {
 
  public static void main(String[] args) {
         
    Jedis jedis = null;
 
    try {
             
    /* Creating Jedis object for connecting with redis server */
    jedis = new Jedis();
         
    /* Creating JedisPubSub object for subscribing with channels */
    JedisPubSub jedisPubSub = new JedisPubSub() {
                 
        @Override
        public void onMessage(String channel, String message) {
            System.out.println("Channel " + channel + " has sent a message : " + message );
            if(channel.equals("C1")) {
                /* Unsubscribe from channel C1 after first message is received. */ 
                unsubscribe(channel);
            }
        }
                 
        @Override
        public void onSubscribe(String channel, int subscribedChannels) {
            System.out.println("Client is Subscribed to channel : "+ channel);
            System.out.println("Client is Subscribed to "+ subscribedChannels + " no. of channels");
        }
             
        @Override
        public void onUnsubscribe(String channel, int subscribedChannels) {
            System.out.println("Client is Unsubscribed from channel : "+ channel);
            System.out.println("Client is Subscribed to "+ subscribedChannels + " no. of channels");
        }
             
    };
             
    /* Subscribing to channel C1 and C2 */
    jedis.subscribe(jedisPubSub, "C1", "C2");
             
    } catch(Exception ex) {         
             
        System.out.println("Exception : " + ex.getMessage());   
             
    } finally {
             
        if(jedis != null) {
            jedis.close();
        }
    }       
  }
}
```
send messages to channels
```
import redis.clients.jedis.Jedis;
 
public class ChannelPublish {
 
  public static void main(String[] args) {
         
    Jedis jedis = null;
         
    try {           
        /* Creating Jedis object for connecting with redis server */
        jedis = new Jedis();
             
        /* Publishing message to channel C1 */
        jedis.publish("C1", "First message to channel C1");
             
        /* Publishing message to channel C2 */
        jedis.publish("C2", "First message to channel C2");
         
        /* Publishing message to channel C1 */
        jedis.publish("C1", "Second message to channel C1");
             
        /* Publishing message to channel C2 */
        jedis.publish("C2", "Second message to channel C2");
         
    } catch(Exception ex) {         
             
        System.out.println("Exception : " + ex.getMessage());
    } finally {
             
        if(jedis != null) {
          jedis.close();
        }       
    }
  }
}
```