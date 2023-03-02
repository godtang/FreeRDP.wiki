## version
base 4fc7a9417de0f16fe2ade8d774e46413d62a38ba

## insatll depends
download and install [openssl](https://slproweb.com/products/Win32OpenSSL.html)
choose x86 or x64 

## generate vs sln

### open vs command prompt
example
`Developer Command Prompt for VS 2019`


### 32

```
git clone ...
mkdir 32
cd 32
cmake .. -DOPENSSL_ROOT_DIR="32 openssl path" -DBUILD_SHARED_LIBS=OFF -DCHANNEL_URBDRC=OFF -A Win32 -DMSVC_RUNTIME=static

```
### 64

```
git clone ...
mkdir 64
cd 64
cmake .. -DOPENSSL_ROOT_DIR="64 openssl path" -DBUILD_SHARED_LIBS=OFF -DCHANNEL_URBDRC=OFF -DMSVC_RUNTIME=static
```

## build
use vs build windows\wfreerdp-client project