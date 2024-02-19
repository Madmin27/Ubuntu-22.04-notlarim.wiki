Bu klavuzda tarif edilecekler:

1. Nginx kurulumu

2. Let’s Encrypt SSL kurulumu

3. Nginx Ssl Konfigürasyonu

4. Domain alımı, hosting kiralamanız

5. Hostinginiz üzerinden sub domainler açıp, node sunucunuza yönlendirmeniz.


## 1. Nginx Kurulumu
`sudo apt update && sudo apt upgrade -y`

`sudo apt install nginx`

`systemctl status nginx`


aşağıdaki gibi görmeniz lazım
![](https://raw.githubusercontent.com/Madmin27/Ubuntu-22.04-notlarim/main/Ekran%20g%C3%B6r%C3%BCnt%C3%BCs%C3%BC%202024-02-11%20171648.png)

Buraya kadar tamamsa http://sunucu_ipiniz ile nginx karşılama sayfasını görmeniz lazım

![](https://raw.githubusercontent.com/Madmin27/Ubuntu-22.04-notlar-m/main/indir.jpg)


# 1.1 Nginx konfigüre edelim

Bu komutu girip, kendi domain adınızla conf dosyası oluşturacağız 

`sudo nano /etc/nginx/sites-available/domaininiz.com.conf`

Açılan sayfaya bunları girin ve Ctrl + X sonra Y tıklayarak kaydedin


    server {
        listen 80;

        root /var/www/html;
        index index.html index.htm index.nginx-debian.html;

        server_name domaininiz.com www.domaininiz.com;

        location / {
                try_files $uri $uri/ =404;
        }

        error_log /var/log/nginx/domaininiz.com.error;
        access_log /var/log/nginx/domaininiz.com.access;
    }


Aşağıdaki komutu girerek, dosyayı klonlayalım

 `sudo ln -s /etc/nginx/sites-available/domaininiz.com.conf /etc/nginx/sites-enabled/domaininiz.com.conf`

`nginx -t` girince aşağıdaki çıktıyı almanız lazım

`_nginx: the configuration file /etc/nginx/nginx.conf syntax is ok_`
`_nginx: configuration file /etc/nginx/nginx.conf test is successful_`

`systemctl restart nginx` diyerek nginx başlatalım

## 2. Let’s Encrypt  Ssl kurulumu
`sudo apt install certbot python3-certbot-nginx`

`certbot --version`
 `_certbot 1.21.0_ gibi` versiyon numarasını görmeniz lazım

## 3 Nginx Ssl Bağlanması

Buraya kadar geldiniz ve http://domaininiz.com ile nginx karşılama sayfasına ulaşıyorsanız

`sudo nano /etc/nginx/sites-available/domaininiz.com.conf` ile içine girerek aşağıdakileri ekleyin.

    server {
       listen 80;
       server_name rpc.domaininiz.com;

    location / {
        proxy_pass http://localhost:26657;
    }   
    }
    server {
       listen 80;
       server_name rest.domaininiz.com;

    location / {
        proxy_pass http://localhost:1317;
    }  
    }
    server {
       listen 80;
       server_name evm.domaininiz.com;

    location / {
        proxy_pass http://localhost:8545;
    }   
    }

altına ekleyin. Birazdan certbot bunları değiştirecek.

### 3.1   Aşağıdaki komutu girerek ngix'de kullanılacak Sertifikamızı oluşturup, nginx içerisine adapte edeceğiz.
Bu sırada sizden email vs soracak, onaylayarak işlemlerin bitmesini bekleyin.
Aşağıdaki komutun kendi domain ve subdomainlerinize uygun olması önemli 

`certbot --nginx -d domaininiz.com -d rpc.domaininiz.com -d rest.domaininiz.com -d evm.domaininiz.com` 

Aşağıdaki gibi bir çıktı alacaksınız
![image](https://github.com/Madmin27/Ubuntu-22.04-notlarim/assets/94014225/0b370500-f3df-483b-990d-eabfb9643a24)

_hata verirse! hata logunu okuyup, 3.1 dekileri kontrol edin ve uyarı logunun alt satırında geçen 
`certbot install --cert-name domaininiz.com.tr-0001` gibi komutu tekrar girin._

`service nginx  restart`

# 4  Domain alıp Sunucunuza Yönlendirme
> Bir domain satın alacaksınız. domaininiz.com  gibi veya tr uzantlı vs farketmez. En uygun ve akılda kalıcı.
> Bir hosting kiralayacaksınız. Subdomain açma ve ip yönlendirme paneli olmalı veya kendileri yapmalı
> Domain adınızın Ns ip lerini, hostinginizde size verilen ip ye yönlendirecekiniz.
> Hosting panelinizde domaininiz.com tanımlamalısınız
> Birkaç saat sonra Domaininiz.com tıkladığınızda hostinginizde bir yerler açılmalı

## 4. Sub Domain yönlendirme


### 1.Yöntem: 
Node sunucunuza cpanel, plesk, cwp benzeri bir panel kurabilirsiniz veya

### 2.Yöntem: 
Bir Domain aldınız, bir de dışarıdan hosting aldınız. Domain aldığınız yerden ns1 leri hostinginize sorarak isimlerini ve ip lerini ilgili alanlara girerek hostinginize yönlendiriyorsunuz.

Burada mantık, dış hostingi domain ile sunucu arasında köprü olarak kullanmak.

Hosting paneline girip, rpc.domaininiz.com, evm.domaininiz.com, rest.domaininiz.com şeklinde 3 tane sub domain oluşturuyorsunuz. A kayıtlarını düzenleme yerine girip bunların ve domaininiz.com olanların vs hepsini, node kurduğunuz sunucu ip si yapıyorsunuz. ns1 ve ns leriniz hosting p si ile kalacak.

Panelden Dns yeniden başlatıyorsunuz.

6 saat kadar sonra http://domaininiz.com/ linkine tıkladığınızda node sunucunuzun nginx sayfasına ulaşmanız lazım

Şimdi rpc.domaininiz.com adresinize girdiğinizde aşağıdaki gibi bir görüntüye ulaşmanız lazım 

![](https://raw.githubusercontent.com/Madmin27/Ubuntu-22.04-notlar-m/main/Ekran%20g%C3%B6r%C3%BCnt%C3%BCs%C3%BC%202024-02-11%20172940.png)



