Dym roollap için subdomain yönlendirme

Bu klavuzda yönlendirilecekleriniz:
1. Node sunucunuza SSL kurulumu
2. Node sunucunuza Nginx kurulumu
3. Domain alımı, hosting kiralamanız
4. Hostinginiz üzerinden sub domainler açıp, node sunucunuza yönlendirmeniz.


## 1. Ssl kurulumu

Aşağıdaki Komut ile openssl kurun
    
    sudo apt install openssl
Özel Anahtar oluşturun
    
    openssl genrsa -out private.key 2048

Csr oluşturacağız. Bu esnada size isim, şehir, Tr falan soracak. Sembolik birşeyler yazın
    
    openssl req -new -key private.key -out csr.pem

CSR kullanarak Sertifika oluşturalım (1yılık)

    openssl x509 -req -days 365 -in csr.pem -signkey private.key -out public.crt
    
Sertifika dosyalarını (/etc/ssl/certs) dizinine kopyalayın.


Sertifika public.crt dosyalarını (/etc/ssl/certs) dizinine kopyalayın.
    
    cp public.crt /etc/ssl/certs/public.crt
    cp csr.pem /etc/ssl/certs/csr.pem
    cp private.key /etc/ssl/private/private.key
    
Özel anahtar private.key dosyasını  (/etc/ssl/private) dizinine kopyalayın.

    cp private.key /etc/ssl/private/private.key

## 2. Nginx kurulumu
      
  Bu anlatımda sunucunuzda apache olmadığı, gerek olmadığı veya kaldırdığınız varsayılmıştır.
  Node sunucunuzun işletim versiyonuna göre nginx kurmuş olmanız gerekiyor. Bu adımda ubuntu 22.04 için kurulumu anlatılacak.

		sudo apt update
		sudo apt install nginx

Güvenlik duvarı ayarları. Ufw yüklü ise

		sudo ufw app list

![](https://raw.githubusercontent.com/Madmin27/Ubuntu-22.04-notlar-m/main/12.png)

Ufw Güvenlik duvarına Nginx tanıtalım

		sudo ufw allow 'Nginx Full'
  kontrol edelim
  		
    sudo ufw status


![image](https://github.com/Madmin27/Ubuntu-22.04-notlar-m/assets/94014225/add41e75-aa15-46f8-a7ad-814c92c78c4e)

    systemctl status nginx

Nginx çalışıyor mu kontrol edin

		systemctl status nginx

Aşağıdakine benzer bir çıktı almanız lazım
![](https://raw.githubusercontent.com/Madmin27/Ubuntu-22.04-notlar-m/main/Ekran%20g%C3%B6r%C3%BCnt%C3%BCs%C3%BC%202024-02-11%20171648.png)

Herşey normal görünüyorsa chrome veya benzeri http://sunucu_ipiniz  ile nginx karşılama sayfasını görmeniz lazım
![](https://raw.githubusercontent.com/Madmin27/Ubuntu-22.04-notlar-m/main/indir.jpg)


2.1 Nginx domain tanımlama

		sudo mkdir -p /var/www/domaininiz.com
  		sudo chown -R $USER:$USER /var/www/domaininiz.com
    		sudo chmod -R 755 /var/www/domaininiz.com
Şimdi domain adresinize girdiğinizde açılmasını istediğiniz sayfayı kabaca tasarlayalım


		nano /var/www/domaininiz.com/index.html
  içerisine aşağıdakini girip ctrl+x yes çıkalım

  		<html>
    <head>
        <title>Nignx calisiyor</title>
    </head>
    <body>
        <h1>Bu sayfaya acildiysa Nginx calisiyor demektir</h1>
    </body>
	</html>

Şimdi domainizi Nginx'e tanıtacağız
	
 	sudo nano /etc/nginx/sites-available/domaininiz.com

  Aşağıdakileri girin
  
  	server {
        listen 80;
        listen [::]:80;

        root /var/www/domaininiz.com;
        index index.html index.htm index.nginx-debian.html;

        server_name domaininiz.com www.domaininiz.com;

        location / {
                try_files $uri $uri/ =404;
        }
	}

 Dosyayı etkinleştirin

 	udo ln -s /etc/nginx/sites-available/domaininiz.com /etc/nginx/sites-enabled/
  
Ufak bir ayar kaldı

	sudo nano /etc/nginx/nginx.conf

 aşağıdaki değeri bulup başındaki # işaretini kaldırın
 
 	http {
    ...
    server_names_hash_bucket_size 64;
    ...
	}

 Nginx yapılandırmasını kontrol edelim

  	 nginx -t

Hata vermediyse 

	systemctl restart nginx

 

## 3. Ubuntu Nginx ssl sertifikası yükleme
Nginx yüklediyseniz

        nano /etc/nginx/nginx.conf
        
/etc/nginx/nginx.conf içerisinden # SSL Settings kısmına girip, aşağıdaki satırların başlarındaki # işaretlerini kaldıralım
 	
	
	ssl_protocols TLSv1 TLSv1.1 TLSv1.2 TLSv1.3; # Dropping SSLv3, ref: POODLE
	ssl_prefer_server_ciphers on;
ctrl +x 
yes

aşağıdaki komutu girip
    sudo nano /etc/nginx/snippets/self-signed.conf

içerisine
    ssl_certificate /etc/ssl/certs/nginx-selfsigned.crt;
    ssl_certificate_key /etc/ssl/private/nginx-selfsigned.key;

aşağıdaki komutu girip
    sudo nano /etc/nginx/snippets/ssl-params.conf

içerisine
    ssl_protocols TLSv1.3;
    ssl_prefer_server_ciphers on;
    ssl_dhparam /etc/nginx/dhparam.pem; 
    ssl_ciphers EECDH+AESGCM:EDH+AESGCM;
    ssl_ecdh_curve secp384r1;
    ssl_session_timeout  10m;
    ssl_session_cache shared:SSL:10m;
    ssl_session_tickets off;
    ssl_stapling on;
    ssl_stapling_verify on;
    resolver 8.8.8.8 8.8.4.4 valid=300s;
    resolver_timeout 5s;
    # Disable strict transport security for now. You can uncomment the following
    # line if you understand the implications.
    #add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload";
    add_header X-Frame-Options DENY;
    add_header X-Content-Type-Options nosniff;
    add_header X-XSS-Protection "1; mode=block";


Nginx yeniden başlatalım

      service nginx  restart

## 4. Sub Domain yönlendirme
   1.  Yöntem
       Node sunucunuza cpanel, plesk, cwp benzeri bir panel kurabbilirsiniz veya
   
   2. Yöntem 
   Bir Domain aldınız, bir de dışarıdan hosting aldınız. Domain aldığınız yerden ns1 leri hostinginize sorarak isimlerini ve ip lerini ilgili alanlara girerek hostinginize yönlendiriyorsunuz.

  Burada mantık, dış hostingi domain ile sunucu arasında köprü olarak kullanmak.
   
 Hosting paneline girip, rpc.domaininiz.com, evm.domaininiz.com, rest.domaininiz.com şeklinde 3 tane sub domain oluşturuyorsunuz.
 A kayıtlarını düzenleme yerine girip bunların ve domaininiz.com olanların vs hepsini, node kurduğunuz sunucu ip si yapıyorsunuz.
 ns1 ve ns leriniz hosting p si ile kalacak.

   Panelden Dns yeniden başlatıyorsunuz.

   6 saat kadar sonra http://domaininiz.com linkine tıkladığınızda node sunucunuzun nginx sayfasına ulaşmanız lazım

## 5. Nginx dosyalarının yapılandırılması

    nano etc/nginx/sites-available/domaininiz.com

içerisine

    server {
       listen 443 ssl;
       listen [::]:443 ssl;
       include snippets/self-signed.conf;
       include snippets/ssl-params.conf;
       server_name domaininiz.com www.domaininiz.com;
       root /var/www/domaininiz.com;
       index index.html;
    location / {
               try_files $uri $uri/ =404;
       }
    }
    server {
       listen 443 ssl;
       listen [::]:443 ssl;
       include snippets/self-signed.conf;
       include snippets/ssl-params.conf;
       server_name stark.domaininiz.com;

    location / {
        proxy_pass http://localhost:4000;
    }   
    }

    server {
       listen 443 ssl;
       listen [::]:443 ssl;
       include snippets/self-signed.conf;
       include snippets/ssl-params.conf;
       server_name rpc.domaininiz.com;

    location / {
        proxy_pass http://localhost:26657;
    }   
    }
    server {
       listen 443 ssl;
       listen [::]:443 ssl;
       include snippets/self-signed.conf;
       include snippets/ssl-params.conf;
       server_name rest.domaininiz.com;

    location / {
        proxy_pass http://localhost:1317;
    }   
    }
    server {
       listen 443 ssl;
       listen [::]:443 ssl;
       include snippets/self-signed.conf;
       include snippets/ssl-params.conf;
       server_name evm.domaininiz.com;

    location / {
        proxy_pass http://localhost:8545;
    }   
    }

    server {
    listen 80;
    listen [::]:80;
	root /var/www/domaininiz.com;
	index index.html;
    server_name domaininiz.com www.domaininiz.com;

    return 301 https://domaininiz.com;
    }
    server {
     listen 80;
     listen [::]:80;

     return 301 https://46.196.214.35;
    }

aynısını bu defa da sites-enabled/domaininiz.com
    
    nano etc/nginx/sites-enabled/domaininiz.com

içerisine yukarıdakilerin aynısını girin


Nginx yeniden başlatalım

      service nginx  restart


Şimdi rpc.domaininiz.com adresinize girdiğinizde aşağıdaki gibi bir görüntüye ulaşmanız lazım
![](https://raw.githubusercontent.com/Madmin27/Ubuntu-22.04-notlar-m/main/Ekran%20g%C3%B6r%C3%BCnt%C3%BCs%C3%BC%202024-02-11%20172940.png)
