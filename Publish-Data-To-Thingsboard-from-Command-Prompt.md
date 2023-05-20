You can  post data to ThingsBoard using Windows Command Prompt by follwing steps:

Step 1: Go to CommandPrompt
Step 2: Install curl
Step 3: For https protocol, execute following command

curl -v -X POST -d "{\"temperature\": 25}" $THINGSBOARD_HOST_NAME/api/v1/$ACCESS_TOKEN/telemetry --header "Content-Type:application/json"

$THINGSBOARD_HOST_NAME = https://demo.thingsboard.io/
$ACCESS_TOKEN – <device token>

You can test the same by creating device on ThingsBoard demo version as follows:

![HttpsCommandPrompt](https://github.com/jollytrivedi2019/ThingsBoardSetup/assets/58602491/c0bceb1f-f786-49a0-9f5f-90be6b5c672c)


Step 4: For CoAP protocol, install aiocoap library using following command

pi install aiocoap

Step 5: Execute command in following format

echo -n '{"temperature": 25}' | coap post coap://demo.thingsboard.io/api/v1/ABC123/telemetry 


![CoAP](https://github.com/jollytrivedi2019/ThingsBoardSetup/assets/58602491/fe1d639c-59ed-40d5-8286-e9a535a0445b)
