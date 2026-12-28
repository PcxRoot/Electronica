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

---
# Circuitos

Para que se produzca el desplazamiento de las cargas eléctricas, se requiere al menos una fuente de tensión, ya sea en CC o CA, un receptor o carga eléctrica y un conjunto de cables o conductores eléctricos que los usan.

De esta forma, pueden darse dos situaciones: que el circuito esté cerrado, con el consiguiente desplazamiento de cargas actuando sobre los receptores, o que el circuito esté abierto, sin desplazamiento de cargas y sin actuación sobre los receptores.

![img](img/circuito_simple.svg)

En este circuito, si el botón se pulsa, el circuito se cierra y la corriente fluye. Mientras que si lo soltamos, el circuito se abre y no puede seguir circulando la corriente.

## 1. Simbología eléctrica en electrónica

En electrónica, cuando se usa un circuito de alimentación de ***corriente continua***, es muy habitual emplear símbolos independientes para la tensión de alimentación con la que trabaja el circuito y la masa de referencia o *ground*.

En el siguiente ejemplo vemos dos esquemas eléctricos que representan lo mismo. El primero es el que vimos antes con la alimentación representada con una fuente de tensión definida. En el nuevo, la fuente de tensión se muestra utilizando símbolos de referencia, tanto para el positivo como para el negativo.

![img](img/circuito_simple_2.svg)

Ambos circuitos son válidos, pero el nuevo es especialmente útil para la representación de grandes esquemas que trabajan con diferentes fuentes de tensión.

## 1.1. Circuitos serie y paralelo

Cualquier dispositivo, en algún momento, deberá conectarse de esta forma a otros elementos del circuito. Por lo que tenemos que tener muy claro cómo se realizan y representan estos tipos de conexión, para entender los circuitos con los que trabajaremos.

### 1.1.1. Conexión en serie

>Se dice que dos o más aparatos eléctricos están en serie cuando se une el final del primero con el principio del siguiente, y los extremos del circuito resultante se conectan a la alimentación.

En este caso, los elementos de circuito dependen unos de otros, de forma que, si uno de ellos falla, los otros dejarán de funcionar o alimentarse.

![img](img/circuito_serie.svg)

>*Si montásemos este circuito de forma física, la salida de la primera bombilla se uniría directamente con la entrada de la segunda, y la salida de la segunda con la entrada de la tercera.*

### 1.1.2. Conexión paralelo o derivación

Se dice que dos o más aparatos están conectados en paralelo cuando se unen todos sus principios a un mismo punto y todos sus finales a otro. En este caso, los elementos funcionan de forma totalmente independiente. Si uno de ellos falla, los otros continuarán trabajando.

![img](img/circuito_paralelo.svg)

>*Si montásemos este circuito de forma física, el cable de la entrada de cada bombilla estaría conectada a otro cable que funciona como nodo. En ese punto se juntan las entradas de cada bombilla, y las salidas irían de igual manera a otro cable que funciona como nodo.*

>[!important]
>Un ***nodo*** es la intersección entre tres o más cables o componentes.

---
# Magnitudes eléctricas básicas

## 1. Resistencia eléctrica ($\Omega$)

>Todo cuerpo presenta una resistencia al paso de la corriente eléctrica. En función de que esa resistencia se mayor o menor, la conducción de corriente se hace con mayor o menor dificultad.

La resistencia de mide en ***Ohmios*** $\Omega$, y cuanta mayor resistencia tenga un cuerpo, más difícil será para la corriente atravesarlo y viceversa. Este concepto es fundamental en la electrónica y la electricidad en sí, y debemos entender bien como funciona para evitar quemar componentes, o incluso aprovecharla para solucionar problemas físicos (como con las resistencias *pull-up* y *pull-down*).

## 2. Intensidad de corriente ($A$)

>La cantidad de cargas que circulan por un circuito eléctrico por unidad de tiempo recibe el nombre de intensidad de corriente.

Se mide en ***Amperios*** $A$, aunque en muchos circuitos electrónicos es habitual usar la medida en ***miliamperios*** $mA$ e incluso ***microamperios*** $\mu A$.

### 2.1. Medida de la intensidad de la corriente usando el Amperímetro

Esto es fundamental. Muchas veces deberemos de medir la corriente de un circuito eléctrico o electrónico con un Amperímetro. Y si no sabemos como hacerlo, podemos estropear el dispositivo.

La ***intensidad de corriente*** se mide en ***SERIE***. Lo que quiere decir que deberemos desconectar alguna parte del circuito para poder poner el Amperímetro en medio (como si fuera un cable más en serie).

![img](img/amperimetro.svg)

>[!note]
>*El símbolo del Amperímetro es igual que el que se ve en el esquema, pero en vez de una M con una raya abajo, solo es una A.*

### 2.2. La intensidad en un circuito en serie

>En un circuito serie, la corriente del circuito es la misma que la que recorre todos sus receptores.

Eso quiere decir que, en un tramo en serie del circuito, la intensidad es igual en todo el tramo en serie. 

$$I_{Total}=I_1=I_2=I_3$$

![img](img/intensidad_serie.svg)

### 2.3. Intensidad en un circuito en paralelo

En un circuito paralelo, la corriente se divide en cada una de las ramas en función del consumo de cada uno de sus receptores. Así, la intensidad total es la suma de la intensidades parciales. I_{Total}=I_1+I_2+I_3
![img](img/intensidad_paralelo%201.svg)

En este caso, la intensidad se divide en función de la corriente que consuma el receptor de cada trama. Por ejemplo, si la intensidad total del circuito fuera de $3A$ y cada bombilla tomara $1A$ para funcionar. Los $3A$ del total se divide en $1A$ para cada tramo.

## 3. Voltaje o tensión eléctrica ($V$)

>En un circuito eléctrico, las cargas circulan siempre que exista un diferencia de potencial entre dos de sus puntos. Esa diferencia de potencial se denomina ***tensión eléctrica*** o ***voltaje***.

### 3.1. Medida de la tensión eléctrica

La tensión se mide en ***voltios*** $V$, con un ***Voltímetro***. El cual se conecta en ***PARALELO*** entre los dos puntos con diferente potencial. Así, si se desea conocer la tensión que hay entre la fase y el neutro de una red de alimentación, se debe conectar cada una de las puntas de prueba del voltímetro a cada uno de los bornes de la red.

![img](img/voltimetro.svg)

### 3.2. Voltaje en un circuito de receptores en serie

En un circuito serie, la tensión de la red se reparte entre cada uno de los receptores que en él intervienen, en función de las características eléctricas de los mismos. Así, la suma de las tensiones parciales da como resultado la tensión total, que es la de la red del circuito. 

>En esta caso, cada receptor produce una caída de tensión en sus bornes.

$$V_{Total}=V_1+V_2+V_3$$

![img](img/voltaje_serie.svg)

### 3.3. Voltaje en un circuito en paralelo

En un circuito paralelo, las tensiones en los bornes de los receptores y la de la red de alimentación son iguales.

>Las tensiones parciales, independientemente del tipo de receptor y su potencia, son las mismas en todos ellos.

$$V_{Total}=V_1=V_2=V_3$$

![img](img/voltaje_paralelo.svg)

---
# Pilas y baterías

>Las pilas y baterías (también denominadas *acumuladores*) son generadores químicos de corriente continua que permiten acumular energía eléctrica y usarla en un dispositivo electrónico móvil cuando sea oportuno.

Aunque a veces se les denomina de la misma manera, una pila y una batería son dos dispositivos distintos. La pila no pierde energía si no se utiliza y, sin embargo, la batería si lo hace, aunque sus terminales no estén conectados al circuito que alimenta. Además, las baterías son recargables y las pilas no.

Tanto las pilas como las baterías tienen dos terminales polarizados (denominados *polos*), a los cuales se conecta al circuito de utilización.

Las principales características de las pilas y baterías son:
- ***Diferencia de potencial o tensión:*** es la tensión máxima en voltios que se puede medir entre sus polos.
- ***Corriente:*** es el valor máximo en amperios (o miliamperios) que es capaz de entregar al circuito.
- ***Resistencia interna:*** es el valor resistivo en Ohmios que presenta ante el paso de la corriente a través de ellas.

>[!note]
>*La capacidad de carga que tiene una batería se da en amperios o miliamperios.*
>
>*Así, cuanto mayor es este valor, para las mismas condiciones de uso, mayor es la cantidad de electricidad que puede almacenar en la batería, y, por tanto, mayor también es el tiempo empleado en su descarga.*

## 1. Asociación de pilas y baterías

>Las pilas y baterías pueden asociarse entre sí para cambiar, en este caso, las características de salida del circuito que forman.

Es importante tener en cuenta que para poder realizar la asociación de pilas y baterías, todos los dispositivos deben tener idénticas características, ya que si esto no es así, alguno de ellos actuará como receptor en lugar como generador, absorbiendo energía de los demás.

### 1.1. Asociación en serie

La conexión en serie de pilas y baterías debe hacerse conectando el polo positivo de la primera pila con el polo negativo de la siguiente, y así sucesivamente, de forma que el conjunto se comporte como una sola batería, cuya tensión es la suma de las tensiones individuales de cada una de las pilas asociadas.

$$V_{Total}=V_1+V_2+V_3$$

$$I_{Total}=I_1=I_2=I_3$$

![img](img/asociacion_serie.svg)
En este caso, al estar conectadas en serie, la corriente que circula por el circuito es la misma que tiene cualquiera de las pilas individuales.

### 1.2. Asociación en paralelo

La conexión en paralelo se realiza uniendo todos los polos positivos en un punto común y todos los negativos en otro. De esta forma, el conjunto se comporta también como una sola batería, cuya tensión es la misma que la de cualquiera de ellas, pero, en este caso, la corriente entregada por el conjunto es la suma de las corrientes individuales de cada una de las baterías. $$V_{Total}=V_1=V_2=V_3$$

$$I_{Total}=I_1+I_2+I_3$$

![img](img/asociacion_paralelo.svg)

### 1.3. Asociación mixta

La conexión mixta de pilas o baterías consiste en conectar en paralelo dos o más circuitos de baterías en serie. De esta forma, el conjunto se comporta como una sola batería, en la que la tensión y la corriente resultantes son mayores que las de cualquiera de los dispositivos individuales. La tensión viene dada por las baterías asociadas en serie, y la corriente por bloques conectados en paralelo.

![img](img/asociacion_mixta.svg)

En el ejemplo se observa un circuito de tres ramas de baterías en serie, que, a su vez, están conectadas entre sí. Así, si cada batería es de, por ejemplo, $3V$ y $1A$, cada rama en serie entregará $9V$ y $1A$, por lo que el conjunto será de $9V$ y $3A$.
