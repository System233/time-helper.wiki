
以下是程序支持的所有运行参数，参数均通过环境变量传递，详细的配置过程请查看右侧目录。

## 所有运行参数

除了`TYPE`、`USERNAME`、`PASSWORD`、`APP_ID`、`DEVICE_SEED`以及`DEVICE_ID`外，其他参数都不是必要的，

参数名称|默认值/可选值|说明
-|-|-
TYPE|sms、password、token|登录类型（短信、密码、令牌）
USERNAME||用户名(手机号)
PASSWORD||密码
APP_ID||打卡项目ID，参阅`运行参数获取`章节
DEVICE_SEED|Math.random()*0xFFFF0000|设备ID种子，用于生成`DEVICE_ID`(二选一)
DEVICE_ID||设备ID(二选一)
SCKEY||Server酱推送SCKEY
QMSG_KEY||QMsg推送KEY
QMSG_QQ||QMsg推送QQ
MSG_KEY||自定义推送KEY
MSG_URL||自定义推送URL
TEXT_OK|芜湖~打卡完成！|打卡完成提示内容
TEMP_RANGE|35.4-36.9|随机体温范围设置
LOCATION||随机定位范围设置
MODEL|HUAWEI INE-AL00|手机型号
MODEL_CODE|INE-AL00|手机代号
SYSTEM_VERSION|9|系统版本
SYSTEM_TYPE|android|系统类型
MODEL_CODE|INE-AL00|手机代号
USER_AGENT|Dalvik/2.1.0...|登录UA(Android VM UA)
USER_AGENT2|Mozilla/5.0...|打卡UA（浏览器UA）
PROXY_HOST||代理主机
PROXY_PORT||代理端口
BMAP_AK||百度地图AK（用于随机定位范围）