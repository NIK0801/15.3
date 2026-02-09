## Задание 1. Yandex Cloud
С помощью ключа в KMS необходимо зашифровать содержимое бакета:
создать ключ в KMS;
с помощью ключа зашифровать содержимое бакета, созданного ранее.
(Выполняется не в Terraform)* Создать статический сайт в Object Storage c собственным публичным адресом и сделать доступным по HTTPS:
создать сертификат;
создать статическую страницу в Object Storage и применить сертификат HTTPS;
в качестве результата предоставить скриншот на страницу с сертификатом в заголовке (замочек).

Пример bootstrap-скрипта:

```
#!/bin/bash
yum install httpd -y
service httpd start
chkconfig httpd on
cd /var/www/html
echo "<html><h1>My cool web-server</h1></html>" > index.html
aws s3 mb s3://mysuperbacketname2021
aws s3 cp index.html s3://mysuperbacketname2021
```
Выполнение задания 1
Нужно создать бакет с шифрованным содержимым. Для этого нужно помимо бакета создать ключ в KMS и связать его с бакетом

Готовим окружение
```
https://github.com/Spardoks/Terraform.-Yandex-Cloud
https://github.com/Spardoks/TerraformIntro
https://github.com/Spardoks/cloud_network_configuration
https://github.com/Spardoks/cloud_network_balancer
# Terraform v1.11.4
# debian 12
# sa-profile admin for folder
```
Разворачиваем инфраструктуру (src)

```
yc config profile activate sa-profile
export YC_TOKEN=$(yc iam create-token)
export YC_CLOUD_ID=$(yc config get cloud-id)
export YC_FOLDER_ID=$(yc config get folder-id)
cp .terraformrc ~/.terraformrc
cat > personal.auto.tfvars << EOF
token        = "${YC_TOKEN}"
cloud_id     = "${YC_CLOUD_ID}"
folder_id    = "${YC_FOLDER_ID}"
EOF
terraform init
terraform validate
terraform plan
terraform apply
```
<img width="805" height="354" alt="image" src="https://github.com/user-attachments/assets/fc7e77fe-4d81-44b9-818f-671e0305801c" />

Проверяем шифрование

```
wget "https://storage.yandexcloud.net/spardoks/picture.jpg"
curl -I -X HEAD "https://storage.yandexcloud.net/spardoks/picture.jpg"
```
<img width="754" height="297" alt="image" src="https://github.com/user-attachments/assets/dcedadeb-87da-430a-a9eb-581db3370ede" />

Чистим всё

```
terraform destroy
```
