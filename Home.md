Como montar seu bolaoito:

# Prepare o Intel Edison:
1. Instale o Intel Edison
1. Conecte o Edison no wi-fi
1. Conecte o Arduino Breakout Board 
1. Conecte o Grove Kit
1. Conecte os componentes:
  1. Touch Sensor
  2. LCD

# No seu computador
1. Clone este Repositorio
```
git clone https://github.com/jfaerman/bolaoito/
cd bolaoito
```
# AWS CLI
1. Instale o AWS CLI
1. Configure suas credenciais da AWS

# AWS IoT
1. Crie um 'certificate' do seu dispositivo e capture o ARN gerado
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
1. Crie uma 'thing' chamada 'bolaoito'
```
aws iot create-thing \
  --thing-name bolaoito
```
1. Crie uma 'policy' chamada 'AllIoT' que autorize todas chamadas do AWS IoT
```
policyName='AllIot'
aws iot create-policy \
  --policy-name "$policyName" \
  --policy-document file://all_iot.policy.json

```
1. Associe sua 'policy' com seu 'certificate'
```
aws iot attach-principal-policy \
  --principal "$certARN" \
  --policy-name "$policyName"
```

# AWS Lambda
1. Compacte o javascript da função
1. Crie a 'role' da função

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
1. Crie a funcao do Lambda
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

1. Crie a 'rule'
```
iot_rule=$(sed -e "s/\$lambdaARN/$lambdaARN/" iot_rule.json)
aws iot create-topic-rule \
  --rule-name "mkfortune_rule" \
  --topic-rule-payload $iot_rule 
```

#
1. Copie o código, chaves e certificado para o Edison
```
scp -r . root@192.168.1.107:/home/root/bolaoito
```
1. Acesse seu Edison
```
ssh root@192.168.1.107
```
1. Instale as bibliotecas do NPM
```
cd /home/root/bolaoito
npm install .
```
1. Execute o codigo