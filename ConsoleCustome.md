# Personalizar consola

Personalizar la terminal de nuestro sistema operativo.

# Reiniciar por si la daña XD ./bashrc

Se crea un backup de la terminal que cambiamos

 ``` $ cp ~/.bashrc ~/.bashrc.bak ```

Copiamos la version por default con

 ``` $ cp /etc/skel/.bashrc ~/ ```

Finalmente iniciamos el .bashrc para actualizar el archivo copiado

 ``` $ source ~/.bashrc ```


## Mensaje de bienvenida

Modificar el archivo en la raiz que tiene nombre .bashrc
en la parte superior se agrega un echo que nos salude XD

```
echo "

         --------------------- ------------------------------------
        |   oooo oooooooooooo |      Welcome Juan Felipe RG        |
        |    888  888       8 |          Start typing              |
        |    888  888         |            right now               |
        |    888  888oooo8    |                                    |
        |    888  888    °    |         Phrase of today            |
        |    888  888         |             FUCK U                 |
        |.o. 88P o888o        |                                    |
        | Y888P               |      2019  - recovery trash PC     |
         --------------------- ------------------------------------
"
```

Nota : Evitar tratar de cambiar el color se daña el
diseño de la consola.

## Fecha y hora en consola

Poner la fecha y la hora de forma constante en la terminal
se agrega el siguiente codigo

```
while true; do echo -ne "\e[s\e[0;$((COLUMNS-27))H$(date)\e[u"; sleep 1; done& 
```

## Otras Formas de Personalizacion de la Terminal

### ScreenFetch

Pone el nombre y logo de la distribucion que se use 
ademas de una recopilacion de propiedades del sistema

Para instalar:

```sudo apt-get install screenfetch```

Para agregarlo en el arranque de la terminal agregar en .bashrc

```screenfetch```

mas info. [https://geekland.eu/personalizar-terminal-con-screenfetch/]

### Mi estupida y sensual terminal

No me gusto pero es otra forma de personalizacion 
[https://hipertextual.com/archivo/2014/10/mi-estupida-y-sensual-terminal/]

### ZSH & Git-Core

Otra forma aunque no queria utilizarlo ya que implica el cambio
de todo el shell

Instalar ZSH:

```sudo apt-get install zsh```

Instalar Git-core:

```sudo apt-get install git-core```

Descargar el instalador de Oh My ZSH que es un aditamento de ZSH

```wget https://github.com/robbyrussell/oh-my-zsh/raw/master/tools/install.sh -O - | zsh```

Cambiar todo el Shell a ZSH

```chsh -s `which zsh` ```

### Creador de mensajes de bienvenida Cowsay & Fortune-mod

instalar cowsay

```sudo apt-get install cowsay```

instalar fortune

```sudo apt-get install fortune-mod```

agregar comando de cowsay en bashrc y listo

```fortune | cowsay -pn```

muestra una vaca con una frase que se puede personalizar despues.

```fortune | cowsay -f ```

a este comando se le puede agregar

1. tux : muestra a tux 
2. stegosaurus :  muestra un estegosaurio

Ejemplo:

```fortune | cowsay -f tux "Texto que dice el dibujo"```



