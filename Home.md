# gitlab構築(ubuntu15-server)

1. postfixインスト
sudo apt-get install postfix

2. /etc/postfix/main.cf 設定
```
relayhost = [smtp.XXXX.XXX.XX.jp]:587 ←接続サービスのプロバイダーのSMTPサーバーを指定します
smtp_sasl_auth_enable = yes
smtp_sasl_password_maps = hash:/etc/postfix/authinfo
smtp_sasl_security_options = noanonymous
recipient_canonical_maps = hash:/etc/postfix/recipient_canonical
sender_canonical_maps = hash:/etc/postfix/sender_canonical
```

3.smtp-auth認証のための設定
```
sudo echo [smtp.XXXX.XXX.XX.jp]:587 USER@XXXX.XXX.XX.jp:PASSWORD > /etc/postfix/authinfo ←接続サービスのプロバイダーのSMTPサーバー、接続ユーザー名、接続パスワードを指定します
sudo chmod 604 /etc/postfix/authinfo
sudo postmap /etc/postfix/authinfo
```

4. /etc/postfix/sender_canonical ファイルを作成して次の内容を書く。
```
root@www2.YOUR.DOMAIN   USER@YOUR.DOMAIN
USER@www2.YOUR.DOMAIN   USER@YOUR.DOMAIN
@www2.YOUR.DOMAIN      @YOUR.DOMAIN
```

5. (/etc/postfix/recipient_canonical)
```
root@www2.YOUR.DOMAIN USER@gmail.com
USER@www2.YOUR.DOMAIN USER@gmail.com
```

6. postmap
```
sudo postmap /etc/postfix/recipient_canonical
sudo postmap /etc/postfix/sender_canonical
```

7. reload
```
sudo /etc/init.d/postfix restart
```
ここまででメールが送信できるか確認しておく
```
mail hoge@xxxx.jp ←実際受信できるアドレス
CC:(なし)
Subject:適当
ほげほげ
(ctl+D)
```

8. gitlabインストール
```
https://about.gitlab.com/downloads/#ubuntu1404
(このあたりgitlab-ce_8.5.0-ce.1_amd64.deb)
```

