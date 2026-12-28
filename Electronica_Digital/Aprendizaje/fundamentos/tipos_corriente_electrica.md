# Corriente eléctrica

>[!note]
>*Definición*
>La ***corriente eléctrica*** es el movimiento de cargas eléctricas a través de los conductores de un circuito.

Al principio, y aunque la definición no es demasiado compleja, me pareció algo demasiado abstracto como para entender realmente de lo que me estaban hablando. Por lo que voy a tratarlo desde el nivel más bajo.

## 1. Anatomía del Átomo

Una átomo es la unidad más pequeña en la que se puede dividir un elemento químico (como el cobre, el silicio o el oro) sin que pierda sus propiedades.

>Si pudiéramos cortar un hilo de cobre por la mitad millones de veces llegaríamos a un único átomo de cobre; si lo dividiéramos todavía más, dejaría de ser cobre y solo nos quedarían partículas subatómicas genéricas, idénticas a las de cualquier otro material del universo.

### 1.1. Las tres partículas

Como ya hemos visto, un *átomo* se divide en dos zonas diferenciadas:
- ***El núcleo (centro):*** Diminuto pero que concentra casi toda la masa del átomo. Contiene dos tipos de partículas fuertemente unidas:
	- ***Protones (+):*** Tienen carga eléctrica ***positiva***.
	- ***Neutrones (0):*** No tienen carga eléctrica (son neutros) y ayudan a mantener estable el núcleo.
- ***La corteza (exterior):*** Alrededor del núcleo giran en distintas capas o niveles de energía los **electrones (-)**, que son muchísimo más ligeros y tienen carga eléctrica ***negativa***.

![img](img/atomo.png)

>En estado normal, un átomo es **eléctricamente neutro**: tiene exactamente el mismo número de protones que de electrones, por lo que sus cargas se cancelan. Además, entre partículas rige la regla fundamental de la electrostática: **cargas iguales se repelen** (`-` con `-`, `+` con `+`) y **cargas opuestas se atraen** (`+` con `-`).

### 1.2. Por qué solo se mueven los electrones?

Los protones están encerrados en el núcleo por fuerzas nucleares enormes, así que no pueden soltarse ni viajar por un cable. En cambio, los electrones que orbitan en la **última capa** (llamados ***electrones de valencia***) están más lejos del núcleo y sienten una atracción mucho más débil.

Esa última capa determina cómo se comporta cada material frente a la electricidad:

- **Conductores (cobre, aluminio, plata, oro):** Tienen muy pocos electrones en su última capa (el cobre solo tiene 1). Están tan débilmente sujetos que se desprenden con facilidad y saltan constantemente de un átomo a otro formando una "nube" de ***electrones libres***.  
- **Aislantes (plástico, goma, vidrio, aire seco):** Sus electrones externos están fuertemente atados al núcleo. No existen electrones libres disponibles para moverse, y por eso se usan para recubrir los cables.  
- **Semiconductores (silicio, germanio):** Están a medio camino; por sí solos conducen poco, pero permiten controlar con precisión cuándo dejan pasar corriente y cuándo no. Son la base de los LEDs, los transistores, etc.

![img](img/Capa-de-valencia.jpg)

## 2. Del movimiento caótico a la corriente eléctrica

Un cable de cobre suelto encima de nuestra mesa ya está lleno de electrones libres moviéndose, pero lo hacen **al azar en todas direcciones**. Como tantos electrones van hacia un lado como hacia el otro, el resultado neto es cero: ***no hay corriente eléctrica***.

Cuando conectamos ese cable a una fuente de alimentación (como una pila), se impone un orden:

1. El **polo negativo (-)** tiene exceso de electrones y **empuja** (repele) a los electrones libres del cable.
2. El **polo positivo (+)** tiene falta de electrones y **tira** (atrae) de ellos.
3. Los electrones libres dejan de vagar sin rumbo y empiezan a desplazarse ordenadamente en la misma dirección, saltando de átomo en átomo a lo largo del conductor. Ese desplazamiento ordenado es la ***corriente eléctrica***.

>[!note]
>*Analogía (Tubo de canicas)*
>Imaginemos un tubo lleno a rebosar de canicas. Si empujamos una canica por un extremo, en ese mismo instante sale otra por el extremo opuesto. Ninguna canica ha cruzado el tubo a gran velocidad; lo que ha viajado casi al instante es el **empujón**. En un cable pasa igual: cada electrón avanza físicamente muy despacio (fracciones de milímetro por segundo), pero el impulso eléctrico se propaga casi a la velocidad de la luz.

La ley que hace posible esto, como vimos antes, es la ley fundamental de la electrostática. Como el polo negativo tiene un exceso de electrones (-) y el polo positivo tiene un déficit de electrones (quedando con carga neta positiva +), el polo negativo repele a los electrones libres que ya existen en el cable y el polo positivo tira de ellos atrayéndolos.


>[!note]
>*Curiosidad*
>Como ya hemos dicho, los que se mueven son los electrones (*carga negativa*), físicamente la corriente sale del polo ***negativo*** (`-`) y viaja hacia el polo ***positivo*** (`+`).
>
>Nos obstante, antes de que se descubriera el electrón, se asumió que la corriente iba del polo ***positivo*** (`+`) al ***negativo*** (`-`). En todos los esquemas, libros y cálculos de electrónica se sigue utilizando este sentido por acuerdo universal, y todas las fórmulas funcionan exactamente igual.

## 3. Tipos de corriente

En función de como se produzca el movimiento de la corriente eléctrica, se pueden distinguir dos tipos de corriente: ***corriente continua*** y ***corriente alterna***.

### 3.1. Corriente continua (⎓)

>La ***corriente continua***, también denominada **CC** (o **DC**). se genera en baterías, pilas, paneles solares, fuentes de alimentación, etc.

En un circuito de corriente continua el movimiento de cargas eléctricas se hace siempre en el mismo sentido. Es decir, solamente tiene una dirección. El movimiento de cargas (electrones) se hace desde el polo negativo al positivo.

### 3.2. Corriente alterna (∿)

>En la ***corriente alterna***, también denominada **CA** o (**AC**), el movimiento de las cargas se hace en ambos sentidos alternativamente.

Las cargas se mueven en un segundo 50 veces en un sentido y 50 veces en otro, y se denomina ***frecuencia***. Así, la frecuencia de la red eléctrica es de 50Hz y el símbolo general de la corriente alterna es una *sinusoide*.
