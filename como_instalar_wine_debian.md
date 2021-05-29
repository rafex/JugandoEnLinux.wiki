# Instalar WineHQ en Debian

Se debe habilitar los 32 bit con el siguiente comando

```Shell
sudo dpkg --add-architecture i386
```

Para tener acceso al repositorio se debe descargar la llave:

```Shell
wget -nc https://dl.winehq.org/wine-builds/winehq.key
sudo apt-key add winehq.key
```

##### Repositorios

|Para esta versión |Se debe agregar en /etc/apt/source.list  |
--- | --- |
|Debian 10 (Buster) |deb https://dl.winehq.org/wine-builds/debian/ buster main |
|Debian Testing (currently Bullseye) |deb https://dl.winehq.org/wine-builds/debian/ bullseye main |

Ahora se debe actualizar el repositorio

```Shell
sudo apt update
```

#####  Ahora debe elegir una opción instalar

|Rama | |
--- | --- |
|Estable |sudo apt install --install-recommends winehq-stable |
|Desarrollo |sudo apt install --install-recommends winehq-devel |
|Pre Estable |sudo apt install --install-recommends winehq-staging |
