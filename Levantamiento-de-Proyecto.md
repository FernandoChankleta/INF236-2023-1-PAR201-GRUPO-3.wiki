# Iniciar Servidor MERN

1. La primera línea, _"cd mern/server"_ , se utiliza para cambiar el directorio de trabajo actual a la carpeta "server" dentro de un proyecto MERN. Esto es necesario para asegurarse de que se está trabajando en el directorio correcto antes de ejecutar los comandos.
2. _"npm install"_, se utiliza para instalar todas las dependencias del servidor.
3. _"npm start"_, se utiliza para iniciar el servidor.

![Captura_de_pantalla_2023-04-24_011436](https://github.com/FernandoChankleta/INF236-2023-1-PAR201-GRUPO-3/assets/135480028/96d333bb-3c53-4ed7-b989-54c33c0a08c1)

### Servidor Funcionando

![Captura_de_pantalla_2023-04-24_011415](https://github.com/FernandoChankleta/INF236-2023-1-PAR201-GRUPO-3/assets/135480028/a7225e7f-ee00-4866-b8b3-7892f2a058b8)

# Iniciar Cliente MERN
1.  _"cd mern/client"_, se utiliza para cambiar el directorio de trabajo actual a la carpeta "client" dentro del proyecto MERN. Esto es necesario para asegurarse de que se está trabajando en el directorio correcto antes de ejecutar los comandos.
2. _"npm install"_, se utiliza para instalar todas las dependencias del servidor web
3. _"npm start"_, se utiliza para iniciar el servidor web.

![Captura_de_pantalla_2023-04-24_011457](https://github.com/FernandoChankleta/INF236-2023-1-PAR201-GRUPO-3/assets/135480028/a0b29558-04e6-4f6f-b711-730037e8a0c7)
![Captura_de_pantalla_2023-04-24_011516](https://github.com/FernandoChankleta/INF236-2023-1-PAR201-GRUPO-3/assets/135480028/6f5215e5-5c8b-40bc-b24d-285b2bbfe1df)
![Captura_de_pantalla_2023-04-24_011533](https://github.com/FernandoChankleta/INF236-2023-1-PAR201-GRUPO-3/assets/135480028/4ca58a53-d051-42ba-9d4f-7b0cbe931d53)


### Cliente Funcionando
![Captura_de_pantalla_2023-04-24_011602](https://github.com/FernandoChankleta/INF236-2023-1-PAR201-GRUPO-3/assets/135480028/a7cde28d-e937-47b3-ac5d-3f00c33fed13)

# Problematicas/Situaciónes a tener en cuenta

* Las ips publicas tienen que estar vinculadas a la base de datos mediante la sección network access.
![Captura_de_pantalla_2023-04-24_011933](https://github.com/FernandoChankleta/INF236-2023-1-PAR201-GRUPO-3/assets/135480028/30c8fd35-0e44-4a37-a8e8-e27a773e38bd)


* Para tener acceso a la base de datos, es fundamental tener clara la contraseña que recide aquí y no con la que ingresas a mongodb.
![Captura_de_pantalla_2023-04-24_011949](https://github.com/FernandoChankleta/INF236-2023-1-PAR201-GRUPO-3/assets/135480028/767bb584-09a7-40c9-8f49-0345d4ed3f1b)


* Conexión a la base de datos gracias al connection string que se ingresa en config.env, teniendo en cuenta el usuario y contraseña, destacando que no son los mismos que nuestro usuario y contraseña de mongodb (y que se localiza en la imagen anterior).
![Captura_de_pantalla_2023-04-24_012016](https://github.com/FernandoChankleta/INF236-2023-1-PAR201-GRUPO-3/assets/135480028/b25333dc-89dd-4997-b30b-f5ec2d698e7d)

* Finalmente el uso de una versión menor o igual a la 16.0 es necesaria para el funcionamiento de nuestro servidor/cliente, viendose reflejado en unas de las problematicas surgidas en este proyecto, y por supuesto documentada a continuación:

1. Con una versión mayor a 16.0
![IMAGEN_1](https://github.com/FernandoChankleta/INF236-2023-1-PAR201-GRUPO-3/assets/135480028/4fd43730-b645-42bd-b51f-c35bbd9f54e7)


2. Con la versión 15.14
![IMAGEN_2](https://github.com/FernandoChankleta/INF236-2023-1-PAR201-GRUPO-3/assets/135480028/7b41a666-16d0-40fd-a21a-9a56047af886)

![IMAGEN_2](uploads/bce006d08e833be5accc7626673fa24c/IMAGEN_2.jpeg)