Como montar seu bolaoito:

# No seu Intel Edison
* Instale e conecte seu Intel Edison
  Guia [Intel Edison Getting Started](https://software.intel.com/en-us/iot/library/edison-getting-started)
* Conecte o Arduino Breakout Board, Grove Kit e componentes:
  * Touch Sensor na porta D2 do Grove Kit
  * LCD em qualquer porta I2C
  
# No seu Desktop

* Clone este Repositorio
```
git clone https://github.com/jfaerman/bolaoito/
cd bolaoito
```

## AWS CLI
* Instale o AWS CLI
* Configure suas credenciais da AWS

## AWS IoT
* Crie um 'certificate' do seu dispositivo e capture o ARN gerado
```
certARN=$(aws iot create-keys-and-certificate \
   --set-as-active \
  --public-key-outfile public.key \
  --private-key-outfile private.key \
  --certificate-pem-outfile certificate.pem \
  --query='certificateArn' \
  --output=text)
echo $certARN
```
* Crie uma 'thing' chamada 'bolaoito'
```
aws iot create-thing \
  --thing-name bolaoito
```
* Crie uma 'policy' chamada 'AllIoT' que autorize todas chamadas do AWS IoT
```
policyName='AllIot'
aws iot create-policy \
  --policy-name "$policyName" \
  --policy-document file://all_iot.policy.json

```
* Associe sua 'policy' com seu 'certificate'
```
aws iot attach-principal-policy \
  --principal "$certARN" \
  --policy-name "$policyName"
```

## AWS Lambda
* Compacte o javascript da função
* Crie a 'role' da função

```
roleName="mkfortune_role"

roleARN =$(aws iam create-role \
  --role-name  $roleName \
  --assume-role-policy-document file://mkfortune_role.trust.json
  --query='Role.Arn' \
  --output=text)

aws iam put-role-policy \
  --role-name $roleName \
  --policy-name mkfortune_policy \
  --policy-document file://mkfortune_role.policy.json

```
* Crie a funcao do Lambda
```
iotEndpoint=$(aws iot describe-endpoint \
  --query="endpointAddress" \
  --output=text \
)

sed -e "s/\$iotEndpoint/$iotEndpoint/" mkfortune.js.orig > mkfortune.js

zip mkfortune.zip mkfortune.js

lambdaARN=$(aws lambda create-function \
  --function-name mkfortune \
  --runtime nodejs \
  --zip-file fileb://mkfortune.zip \
  --handler mkfortune.handler \
  --role $roleARN \
  --query="FunctionArn" \
  --output=text)
echo $lambdaARN
```

* Crie a 'rule'
```
iot_rule=$(sed -e "s/\$lambdaARN/$lambdaARN/" iot_rule.json)
aws iot create-topic-rule \
  --rule-name "mkfortune_rule" \
  --topic-rule-payload $iot_rule 
```

#
* Copie o código, chaves e certificado para o Edison
```
scp -r . root@192.168.1.107:/home/root/bolaoito
```
* Acesse seu Edison
```
ssh root@192.168.1.107
```
* Instale as bibliotecas do NPM
```
cd /home/root/bolaoito
npm install .
```
* Execute o codigo
```
npm run-script bolaoito
```