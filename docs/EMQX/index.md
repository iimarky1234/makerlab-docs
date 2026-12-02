# **EMQX Tutorial**

> Offical Docs: <https://docs.emqx.com/en/emqx/latest/>

## <u>**Ports Enabled**</u>

| Port Number (used on the container) | Service | Real Path |
| --------------- | --------------- | --------------- |
| 1883 | MQTT | mqtt.iimarky123.io.vn:1883 |
| 8883 | Secure MQTT | mqtt.iimarky123.io.vn:8883 |
| 8083 (un-responsive) | WebSocket | mqtt.iimarky123.io.vn/ws:8083 |
| 8084 (un-responsive) | Secure WebSocket | mqtt.iimarky123.io.vn/wss:443 |

---

## <u>**Add a MQTT User**</u>

:octicons-shield-check-24: Access Control  >  Authentication  >  Users (:material-database-sync: Built-in Database)

![type:video](videos/add_mqtt_user.mp4)

---

## <u>**Authorization for a MQTT User**</u>

:octicons-shield-check-24: Access Control  >  Authorization  >  Permissions (:material-database-sync: Built-in Database)

Inside the Permissions, there are 3 types of target that we can set permissions:

**Client ID, Username and All Users**

<u>Example</u>: User 'test2' is going to subscribe and publish to channel `channels/test2/#`.

![sub&pub](images/4.png)
!!! note
    I have set the permission for All Users to deny subscribe and publish to **channel #**

---

## <u>**REST API**</u>

Yes, EMQX supports REST API. I'm too lazy to write down the tutorial on how to use the REST API so here just go to the [offical EMQX REST API docs](https://docs.emqx.com/en/emqx/latest/guides/api.html).
