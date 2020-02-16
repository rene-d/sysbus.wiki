```
sysbys Scheduler:getCompleteSchedules type=ToD


sysbus Scheduler:addSchedule type=ToD \
   info='{"base":"Weekly","def":"Enable","ID":"<MAC>","schedule":[],"enable":true,"override":"Enable"}'

sysbus Scheduler:getSchedule type=ToD ID=<MAC>
sysbus Scheduler:overrideSchedule type=ToD ID=<MAC> override=Disable

sysbus Devices.Device.<MAC>:get
sysbus Devices.Device.<MAC>:setName name="nom-equipement"

type=ToD|WLAN|RUE

```