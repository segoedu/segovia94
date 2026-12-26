<p align="center">
  <img src="cabecera.svg" alt="SEGOVIA 94, el juego de comprar calles, en 80x25" width="100%">
</p>

```text
╔════════════════════════════════ LEEME.TXT ═════════════════════════════════╗
║                                                                            ║
║   SEGOVIA 94                                              Versión 1.0      ║
║   Compra calles, cobra alquileres y sé el último en pie.                   ║
║                                                                            ║
║   Hacia 1994 yo era un crío que aprendía a programar con Turbo Pascal.     ║
║   Con él me hice un juego de comprar calles, con la pantalla dibujada a    ║
║   base de caracteres. Le tenía mucho cariño y se perdió, como se perdían   ║
║   entonces las cosas: sin copia de seguridad.                              ║
║                                                                            ║
║   Esto es su recuerdo, rehecho muchos años después. Sigue siendo una       ║
║   pantalla de texto de 80x25 con marcos dobles, ventanas con sombra y      ║
║   pitidos. Y sus calles son las de Segovia: las de mi familia y mis        ║
║   barrios.                                                                 ║
║                                                                            ║
║   Requisitos:  un navegador, un teclado o un ratón, y ganas de picarse.    ║
║   No requiere: instalación, conexión, disquete 2 de 3 ni HIMEM.SYS.        ║
║                                                                            ║
╚════════════════════════════════════════════════════════════════════════════╝
```

## C:\\> CD JUEGOS

```text
C:\JUEGOS>segovia94

Cargando barrios...
Colocando el Acueducto, piedra a piedra...
```

► Puedes **[jugar ahora](https://segoedu.github.io/segovia94/segovia94.html)** o descargar [`segovia94.html`](segovia94.html) y abrirlo con doble clic, sin conexión.

## C:\\JUEGOS> DIR *.JPG

| Como lo recordaba | Pulsando F2 |
|:---:|:---:|
| ![Tablero en blanco y negro](captura-bn.jpg) | ![Tablero con los barrios en color](captura-color.jpg) |

## C:\\JUEGOS> TYPE REGLAS.TXT

```text
┌─ EL TABLERO ───────────────────────────────────────────────────────────────┐
│ 28 casillas. Cada lado es un barrio:                                       │
│                                                                            │
│   San José ........... Atenas, Carretera de Riaza, Padre Claret            │
│   San Millán ......... San Francisco, Plaza y Avenida del Acueducto        │
│   El Azoguejo ........ San Juan, Vía Roma, Plaza del Azoguejo              │
│   Centro ............. Mal Consejo, La Judería, Calle Real, Plaza Mayor    │
│                                                                            │
│ Y además: tres colegios, el autobús, el tren, la Alameda y la Cárcel.      │
└────────────────────────────────────────────────────────────────────────────┘
┌─ LA PARTIDA ───────────────────────────────────────────────────────────────┐
│ - De 2 a 4 jugadores, personas u ordenador. Se paga en pesetas.            │
│ - Empiezas con 120.000 pts y cobras 12.000 al pasar por la Salida.         │
│ - Con un barrio entero, el alquiler se dobla y puedes edificar:            │
│   hasta tres casas y, después, un hotel.                                   │
│ - Lo que no compra quien cae en ello sale a subasta.                       │
│ - Puedes hipotecar y hacer tratos con los demás.                           │
│ - Las tarjetas de Chismes y Correo traen de todo: la beca, la cinta        │
│   del videoclub sin devolver, la abuela con la comida en la mesa...        │
│ - Cada 40 rondas sube el IPC y, con él, los alquileres.                    │
└────────────────────────────────────────────────────────────────────────────┘
```

## C:\\JUEGOS> TYPE TECLAS.TXT

| Tecla | Qué hace |
|:---:|---|
| `F1` | Ayuda |
| `F2` | Color: blanco y negro, o cada barrio con el suyo |
| `F3` | Sonido: nada, pitidos, o pitidos y música |
| `F4` | Velocidad: lenta, normal o rápida |
| Letras | La opción resaltada: **T**irar, **E**dificar, **H**ipotecas, **N**egociar... |
| Flechas, `Intro`, `Esc` | Moverse, aceptar y volver |
| `+` y `-` | Al negociar, subir o bajar el dinero |

Con el ratón también se puede todo, y si pulsas una casilla ves su escritura. La
partida se guarda sola al empezar cada turno.

La música son tres piezas a dos voces: *Pasacalles del Acueducto*, *Jota del
Azoguejo* y *Noche en la Judería*.

## C:\\JUEGOS> TYPE SEGOVIA94.PAS

```pascal
PROGRAM Segovia94;
USES Crt, Dos, Recuerdos;
BEGIN
  { Un único HTML, JavaScript sin bibliotecas.                   }
  { La pantalla es una matriz de 80x25 caracteres en un canvas.  }
  { Los marcos, las fichas y las casitas van píxel a píxel.      }
  { El sonido son ondas cuadradas, como las del altavoz del PC.  }
END.
```

---

```text
C:\JUEGOS>exit

Runtime error 200 at 1994:0094.
(Es broma.)

C:\>_
```
