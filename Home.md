Will likely use the _thread library in the loboris MicroPython port: https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/wiki/thread

Initial concept:

Router/main task started
1. Worker tasks started
2. Worker 1 task subscribes to topic info
3. Router adds an list to the subscription dictionary called info and adds worker 1 queue to the info list
4. Worker 2 sends { info: data } to router queue
5. Router sends { info: data } to all queues in the info topic queue list
