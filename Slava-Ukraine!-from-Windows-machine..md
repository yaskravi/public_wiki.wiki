## 1. Install WSL
[Detailed instruction](https://docs.microsoft.com/en-us/windows/wsl/install)
On Windows machine run cmd as administrator

```
> wsl --install
> wsl --install -d Ubuntu-20.04
```

## 2. Install docker desktop on your windows machine
[Docker Desktop WSL 2 backend](https://docs.docker.com/desktop/windows/wsl/)

2. Update the OS
```
# sudo apt-get update
# sudo apt-get upgrade -y
```

## 3. Install docker inside WSL
[Detailed instructions](https://docs.docker.com/engine/install/ubuntu/)
```
$ sudo apt-get remove docker docker-engine docker.io containerd runc
$ sudo apt-get install \
    ca-certificates \
    curl \
    gnupg \
    lsb-release
$  curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
$  echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
$ sudo apt-get update
$ sudo apt-get install docker-ce docker-ce-cli containerd.io
```
## 4. Install and launch VPN
### Free by request or promo code

- <https://clearvpn.com/> with the promo code `SAVEUKRAINE` or just click <https://my.clearvpn.com/promo/redeem?code=SAVEUKRAINE> you would get 1 year of subscription
- NordVPN: You need to fill out form <https://nordvpn.org/emergency-vpn/>
- <https://windscribe.com/> with promo code `ПИЗДЕЦ` you would get 30gb
- <https://www.hotspotshield.com/blog/privacy-security-for-ukraine>
- <https://www.vpnunlimited.com/stop-russian-aggression>
- F-Secure FREEDOME VPN - <https://onlineshop.f-secure.com/789/purl-free-freedome-for-ukraine>

### Free

- <https://protonvpn.com/>
- <https://www.f-secure.com/>
- <https://www.urban-vpn.com/>

## 5. Launch attack application
Launch 1000 needles advanced attack container. It is required to use VPN, it is better to connect to Russia in your VPN application. It is not required to use VPN if you are in Russia or Belarus.
```
docker run --rm -it --pull always ghcr.io/arriven/db1000n-advanced
```
Or
```
docker run --rm -it --pull always ghcr.io/arriven/db1000n
```