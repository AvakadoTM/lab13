PS C:\Programowanie_Aplikacji_W_Chmurze\lab13> docker compose up -d
[+] up 67/67
 ✔ Image mysql:8.0           Pulled                                                                               92.7ss
 ✔ Image phpmyadmin:5.2      Pulled                                                                               67.7ss
 ✔ Image php:8.2-fpm         Pulled                                                                               100.3s
 ✔ Image nginx:1.25-alpine   Pulled                                                                               14.7ss
 ✔ Network lab13_backend     Created                                                                              0.2s
 ✔ Network lab13_frontend    Created                                                                              0.1s
 ✔ Volume lemp-stack_db_data Created                                                                              0.1s
 ✔ Container mysql_db        Created                                                                              6.2s
 ✔ Container php-fpm         Created                                                                              6.2s
 ✔ Container nginx           Created                                                                              1.2s
 ✔ Container phpmyadmin      Created                                                                              1.4s
PS C:\Programowanie_Aplikacji_W_Chmurze\lab13>

PS C:\Programowanie_Aplikacji_W_Chmurze\lab13> docker compose ps
NAME         IMAGE               COMMAND                  SERVICE      CREATED              STATUS              PORTS
mysql_db     mysql:8.0           "docker-entrypoint.s…"   mysql        About a minute ago   Up About a minute   3306/tcp, 33060/tcp
nginx        nginx:1.25-alpine   "/docker-entrypoint.…"   nginx        About a minute ago   Up About a minute   0.0.0.0:4001->80/tcp, [::]:4001->80/tcp
php-fpm      php:8.2-fpm         "docker-php-entrypoi…"   php-fpm      About a minute ago   Up About a minute   9000/tcp
phpmyadmin   phpmyadmin:5.2      "/docker-entrypoint.…"   phpmyadmin   About a minute ago   Up About a minute   0.0.0.0:6001->80/tcp, [::]:6001->80/tcp
PS C:\Programowanie_Aplikacji_W_Chmurze\lab13>

PS C:\Programowanie_Aplikacji_W_Chmurze\lab13> curl http://localhost:4001

Предупреждение безопасности: риск выполнения сценария
Invoke-WebRequest анализирует содержимое веб-страницы. При анализе страницы может выполняться код сценария на веб-странице.
      РЕКОМЕНДУЕМОЕ ДЕЙСТВИЕ:
      Используйте параметр -UseBasicParsing, чтобы предотвратить выполнение кода сценария.

      Продолжить?

[Y] Да - Y  [A] Да для всех - A  [N] Нет - N  [L] Нет для всех - L  [S] Приостановить - S  [?] Справка (значением по умолчанию является "N"): Y


StatusCode        : 200
StatusDescription : OK
Content           : <!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "DTD/xhtml1-transitional.dtd">
                    <html xmlns="http://www.w3.org/1999/xhtml"><head>
                    <style type="text/css">
                    body {background-color: #fff; co...
RawContent        : HTTP/1.1 200 OK
                    Transfer-Encoding: chunked
                    Connection: keep-alive
                    Content-Type: text/html; charset=UTF-8
                    Date: Sat, 06 Jun 2026 13:27:49 GMT
                    Server: nginx/1.25.5
                    X-Powered-By: PHP/8.2.31

PS C:\Programowanie_Aplikacji_W_Chmurze\lab13> curl http://localhost:6001

Предупреждение безопасности: риск выполнения сценария
Invoke-WebRequest анализирует содержимое веб-страницы. При анализе страницы может выполняться код сценария на веб-странице.
      РЕКОМЕНДУЕМОЕ ДЕЙСТВИЕ:
      Используйте параметр -UseBasicParsing, чтобы предотвратить выполнение кода сценария.

      Продолжить?

[Y] Да - Y  [A] Да для всех - A  [N] Нет - N  [L] Нет для всех - L  [S] Приостановить - S  [?] Справка (значением по умолчанию является "N"): Y


StatusCode        : 200
StatusDescription : OK
Content           : <!doctype html>
                    <html lang="ru" dir="ltr">
                    <head>
                      <meta charset="utf-8">
                      <meta name="viewport" content="width=device-width, initial-scale=1">
                      <meta name="referrer" content="same-origin">
                      <meta...
RawContent        : HTTP/1.1 200 OK
                    Cache-Control: no-store, no-cache, must-revalidate, pre-check=0, post-check=0, max-age=0
                    Date: Sat, 06 Jun 2026 13:31:38 GMT
                    Expires: Sat, 06 Jun 2026 13:31:38 +0000
                    Last-Modified:...
Forms             : {, login_form}
Headers           : {[Cache-Control, no-store, no-cache, must-revalidate, pre-check=0, post-check=0, max-age=0], [Date, Sat, 06 Jun 2026 13:31:38 GMT], [Ex
                    pires, Sat, 06 Jun 2026 13:31:38 +0000], [Last-Modified, Sat, 06 Jun 2026 13:31:38 +0000]...}
Images            : {@{innerHTML=; innerText=; outerHTML=<IMG id=imLogo border=0 name=imLogo alt=phpMyAdmin src="./themes/pmahomme/img/logo_right.png">; ou
                    terText=; tagName=IMG; id=imLogo; border=0; name=imLogo; alt=phpMyAdmin; src=./themes/pmahomme/img/logo_right.png}, @{innerHTML=; inner
                    Text=; outerHTML=<IMG title="" class="icon ic_s_error" alt="" src="themes/dot.gif">; outerText=; tagName=IMG; title=; class=icon ic_s_e
                    rror; alt=; src=themes/dot.gif}, @{innerHTML=; innerText=; outerHTML=<IMG title=Документация class="icon ic_b_help" alt=Документация sr
                    c="themes/dot.gif">; outerText=; tagName=IMG; title=Документация; class=icon ic_b_help; alt=Документация; src=themes/dot.gif}}
InputFields       : {@{innerHTML=; innerText=; outerHTML=<INPUT type=hidden value=ru name=lang>; outerText=; tagName=INPUT; type=hidden; value=ru; name=lan
                    g}, @{innerHTML=; innerText=; outerHTML=<INPUT type=hidden value=705b76236176652742215c4e5669343a name=token>; outerText=; tagName=INPU
                    T; type=hidden; value=705b76236176652742215c4e5669343a; name=token}, @{innerHTML=; innerText=; outerHTML=<INPUT type=hidden value=ru na
                    me=lang>; outerText=; tagName=INPUT; type=hidden; value=ru; name=lang}, @{innerHTML=; innerText=; outerHTML=<INPUT type=hidden value=70
                    5b76236176652742215c4e5669343a name=token>; outerText=; tagName=INPUT; type=hidden; value=705b76236176652742215c4e5669343a; name=token}
                    ...}
Links             : {@{innerHTML=<IMG id=imLogo border=0 name=imLogo alt=phpMyAdmin src="./themes/pmahomme/img/logo_right.png"> ; innerText= ; outerHTML=<A
                     class=logo href="./url.php?url=https%3A%2F%2Fwww.phpmyadmin.net%2F" rel="noopener noreferrer" target=_blank><IMG id=imLogo border=0 na
                    me=imLogo alt=phpMyAdmin src="./themes/pmahomme/img/logo_right.png"> </A>; outerText= ; tagName=A; class=logo; href=./url.php?url=https
                    %3A%2F%2Fwww.phpmyadmin.net%2F; rel=noopener noreferrer; target=_blank}, @{innerHTML=<IMG title=Документация class="icon ic_b_help" alt
                    =Документация src="themes/dot.gif">; innerText=; outerHTML=<A href="./doc/html/index.html" target=documentation><IMG title=Документация
                     class="icon ic_b_help" alt=Документация src="themes/dot.gif"></A>; outerText=; tagName=A; href=./doc/html/index.html; target=documenta
                    tion}}
ParsedHtml        : mshtml.HTMLDocumentClass
RawContentLength  : 23013



PS C:\Programowanie_Aplikacji_W_Chmurze\lab13>

PS C:\Programowanie_Aplikacji_W_Chmurze\lab13> docker compose down
[+] down 6/6
 ✔ Container phpmyadmin   Removed                                                                                                                       2.3s
 ✔ Container nginx        Removed                                                                                                                       1.0s
 ✔ Container php-fpm      Removed                                                                                                                       1.1s
 ✔ Container mysql_db     Removed                                                                                                                       1.6s
 ✔ Network lab13_frontend Removed                                                                                                                       1.2s
 ✔ Network lab13_backend  Removed                                                                                                                       0.5s
PS C:\Programowanie_Aplikacji_W_Chmurze\lab13>