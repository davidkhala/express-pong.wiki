## acme.sh notes
```
curl  https://get.acme.sh | sh -s email=david-khala@hotmail.com
sudo apt install -y socat
```

### Option: GoDaddy DNS
1. 访问https://developer.godaddy.com/keys/以获取 API Key与Secret （Environment选Production，而不要选ote）
1. ```
   export GD_Key="..."
   export GD_Secret="..."
   acme.sh --issue --dns dns_gd -d davidkhala.com -d www.davidkhala.com

   ```
1. The result will output towards under folder `~/.acme.sh/davidkhala.com/`
