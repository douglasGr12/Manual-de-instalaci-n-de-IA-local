# Manual de instalación de IA local

## Levantamiento de Ollama

1. extraer el archivo docker.&#x20;

Este docker solo contiene el orquestador de IA ollama.

2. levantar el docker mediante el comando

```
docker compose up -d
```

3. una vez levantado el docker procederemos a instalarlo en el docker para evitar consumos en segundo plano si se intala nativamente mediante el siguiente comando instalamos.

```
docker exec -it ollama-service ollama run llama3.2
```

luego del run se coloca la ia a instalar no solo debe ser llama3.2 en la documentacion hay un conjunto de ia a instalar.

Recomendacion: Instalar el qwen 3.5 o 2.5 para codigo.}

4. una vez instalado pueden revisar si se instalo correctamente con el comando:

```
docker exec -it ollama-service ollama list
```



## Conectar a cursor

Para conectar a cursor se debe realizar lo siguiente:

1. ir al apartado de agent settings para posterior ir al apartado de models.

<figure><img src=".gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>

2. en buscar escriben exactamente el nombre de la ia que les aparece al hacer list, para luego hacer clic en Add Custom Model y por ultimo agregan el modelo.

<figure><img src=".gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>

3. Ahora vamos al apartado del terminal justo donde dice puertos y vamos a mapear el puerto para que acceda cursor a la ia. Para ello hace clic en reenvió de puerto.

<figure><img src=".gitbook/assets/image (6).png" alt=""><figcaption></figcaption></figure>

4. luego el puerto que hayamos colocado en el docker-compose para el ollama es el que vamos a colocar en el puerto en mi caso es el 11434.

<figure><img src=".gitbook/assets/image (7).png" alt=""><figcaption></figcaption></figure>

5. posteriormente ponemos ese link en publico haciendo clic derecho y luego vamos en visibilidad del puerto para hacerlo publico.

<figure><img src=".gitbook/assets/image (8).png" alt=""><figcaption></figcaption></figure>

6. copiamos el link y en el apartado de api key lo colocamos como link de open AI y en api key de open AI podemos colocar cualquier cosa pero para que funcione correctamente debemos habilitar estas opciones.

<figure><img src=".gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/image (10).png" alt=""><figcaption></figcaption></figure>

7. Para finalizar elegimos el modelo registrado y podemos ocuparlo.

<figure><img src=".gitbook/assets/image (11).png" alt=""><figcaption></figcaption></figure>
