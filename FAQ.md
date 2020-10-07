# Preguntas y Respuestas Frecuentes

## ¿Cómo solucionar el  error [**SSL: CERTIFICATE_VERIFY_FAILED**]? 

> ERROR: Unable to download JSON metadata: <urlopen error [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed (_ssl.c:877)> (caused by URLError(SSLError(1, '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed (_ssl.c:877)'),))

Según los logs pienso que sea un problema de Certificados Actualizados en su sistema. Puedes actualizar los certificados del sistema o los que usa Python. Debajo te dejo algunas opciones:

### Actualizar Certificados

En Python
```bash
sudo pip3 install -U certifi
```

```bash
sudo pip3 install -U pyopenssl
```

En Debian
```bash
sudo update-ca-certificates --fresh
export SSL_CERT_DIR=/etc/ssl/certs
export REQUESTS_CA_BUNDLE=/etc/ssl/certs/ca-certificates.crt
```

### No usar Certificados
Es una opción (no recomendada) pero utilizala solo al usar algún script en  Python que desees no use verificación  de los certificados en HTTPS
```bash
PYTHONHTTPSVERIFY=0
```

Espero que puedas solucionar con esas opciones. Saludos!