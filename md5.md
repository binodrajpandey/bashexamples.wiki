## 1. get MD5 value
```
$md5 integrationtest.env a.txt
Output:
MD5 (integrationtest.env) = 1403973746b766d464b812338ad28492
MD5 (a.txt) = 329fb779a7418defe03aa656b5f16c5d

$md5 -q integrationtest.env
1403973746b766d464b812338ad28492

$cat integrationtest.env|md5
1403973746b766d464b812338ad28492

$openssl md5 integrationtest.env
MD5(integrationtest.env)= 1403973746b766d464b812338ad28492
```
## 2. Install md5sum
```
$brew install md5sha1sum
$md5sum --version
$md5sum integrationtest.env a.txt
1403973746b766d464b812338ad28492  integrationtest.env
329fb779a7418defe03aa656b5f16c5d  a.txt
```