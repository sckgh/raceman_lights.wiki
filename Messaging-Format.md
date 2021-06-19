# Messages
## Message Infrastructure
Broker: [Broker URL](https://b-190dfe39-4d59-4d66-8a2a-7140f17999e1-1.mq.ap-southeast-2.amazonaws.com:8162/)

Messages to and from MQTT for lights take the following format:

    { 'cat' : fl_ch,
      'colour': 0,
      'id': 1}
## colour
0 -- clear/off
1 -- single yellow
2 -- double yellow
3 -- safety car
4 -- green
5 -- blue

id:
ID of the flag point
