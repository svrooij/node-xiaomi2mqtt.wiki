To run this application in the background I would suggest to use [PM2](http://pm2.keymetrics.io).

## Running this application with PM2

1. Install PM2 [see this guide](http://pm2.keymetrics.io/docs/usage/quick-start/)
1. Start xiaomi2mqtt.

```bash
# Without config parameters.
pm2 start xiaomi2mqtt

# With config parameters.
pm2 start xiaomi2mqtt -x -- [regular-options-here]
pm2 start xiaomi2mqtt -x -- -d /home/pi/device-list.json -g gatewaypass -m mqtt://xiaomi:password@127.0.0.1:1883
```
