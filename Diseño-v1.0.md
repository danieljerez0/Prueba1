# Diseño – Juego del ahorcado
## Main
Crea una `Partida`.
Mientras no `esCompleta()` y `quedanIntentos()`:
`representarAhorcado(nErrores)`
`representarPalabra()`
Muestra `getIntentosRestantes()`
Pide una letra
Prueba `adivinarLetra()` y muestra el resultado
Cuando termina la `Partida`, muestra:
El ahorcado
El resultado (victoria o derrota)
El número de intentos
La palabra a averiguar
Partida
Atributos
Atributo	Tipo
palabras	Lista de palabras
palabra	String
nErrores	int
encontradas	boolean[]
MAX_INTENTOS	6 (constante)
Métodos
Método	Devuelve
`seleccionarPalabra(String palabra)`	void
`representarPalabra()`	String
`adivinarLetra(char letra)`	boolean
`esCompleta()`	boolean
`quedanIntentos()`	boolean
`representarAhorcado(int errores)`	String
`getIntentosRestantes()`	int
