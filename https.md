- TLS options:
   - [Nodejs 11+] `minVersion` set the minimum TLS version to allow. ['TLSv1.2', 'TLSv1.1', 'TLSv1']. Cannot be specified along with the secureProtocol option. It is not recommended to use less than TLSv1.2. Default: 'TLSv1'.
   - `secureProtocol` The TLS protocol version to use. The possible values are listed as [SSL_METHODS](https://www.openssl.org/docs/man1.1.0/man7/ssl.html#Dealing-with-Protocol-Methods), use the function names as strings. It is not recommended to use TLS versions less than 1.2. Default: none, see minVersion.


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
