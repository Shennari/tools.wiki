# Спойлер: SSL (бесплатный) можно настроить только когда домен уже прикрепили к этому серверу.
Перейдите в меню по разделам: 8. Manage web nodes in the pool -> 3. Certificates configuration -> 1. Configure Let's encrypt certificate.
Укажите следующие данные:
сайт, для которого заказывается SSL (можно указать сразу несколько сайтов, для этого перечислите их через запятую: site.ru, site2.ru, site3.com);
доменные имена сайтов (также через запятую);
контактный e-mail для уведомлений от Let's Encrypt.

Подтвердите действие, нажав Y.
После сертификат будет автоматически выпущен и установлен. Его перевыпуск при истечении срока действия также будет производиться автоматически. 

# Если не помогло, то нужно провести настройку вручную
yum install git
mkdir /opt/letsencrypt && cd "$_"
git clone https://github.com/certbot/certbot
cd certbot
 /opt/letsencrypt/certbot/certbot-auto certonly --webroot --agree-tos --email admin@email.ru -w /path/to/dir/site/ -d domain.ru -d www.domain.ru

Созданный сертификат прикрепляем к каждому сайту отдельно. Для этого заменяем в папке /etc/nginx/bx/site_avaliable в файлах, содержащих ssl в названии




Вместо include bx/conf/ssl.conf; Прописать пути к сертификатам

  ssl     on;
  ssl_certificate   /etc/letsencrypt/live/iarga.ru/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/iarga.ru/privkey.pem;
  ssl_trusted_certificate /etc/letsencrypt/live/iarga.ru/chain.pem;

И не забываем авто обновление в  CRON  
3 6 * * * /opt/letsencrypt/certbot/certbot-auto renew --post-hook "systemctl reload nginx"


 Если надо 1 сертификат для всех поддоменов (это называется Wildcard-сертификат), то команда создания ssl чуть иная
./certbot-auto certonly --agree-tos --manual --preferred-challenges dns --server https://acme-v02.api.letsencrypt.org/directory  -d "*.domain.ru" -d "domain.ru"

В процессе система попросит проверку через доменную запись
Для этого надо будет создать TXT запись с поддоменом _acme-challenge и содержимым, которое предложит выполняемая команда.
ТОЛЬКО псле того, как DNS запись применится, надо будет нажать Enter в консоли

Такой сертификат можно прикрепить, указав в nginx-файле поддомен через *.domain.ru
И не забываем авто обновление в  CRON
43 6 * * * /opt/letsencrypt/certbot/certbot-auto renew --post-hook "systemctl reload nginx"
АХТУНГ

Автоматом не обновляется.
Надо продлевать руками:
./certbot-auto certonly --agree-tos --force-renew --manual --preferred-challenges dns --server https://acme-v02.api.letsencrypt.org/directory  -d "*.domain.ru" -d "domain.ru"