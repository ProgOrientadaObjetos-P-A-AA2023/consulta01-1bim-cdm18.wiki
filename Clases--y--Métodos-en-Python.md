### Definición de una clase en Python 
Las clases proveen una forma de empaquetar datos y funcionalidad a la vez. Al crear una clase, se crea un nuevo tipo de _objeto_ (se hablará a fondo en la otra página), que permiten crear nuevas instancias de ese objeto. Cada una (clase) tiene la capacidad de poseer atributos. Las instancias también pueden (definidos por su clase) y lo usan para para modificar su estado.
Para crear una clase vamos a emplear la palabra reservada class seguido de un nombre escrito en minúscula, a excepción de la primera letra de cada palabra, que se escribe en mayúscula, y sin guiones bajos.

![image](https://github.com/ProgOrientadaObjetos-P-A-AA2023/consulta01-1bim-cdm18/assets/115649470/ddaac39a-0b73-402e-be06-c9f3a46fabc7)

### Métodos en Python
Sabemos que las clases pueden contener funciones, a las que llamamos métodos. Para ello vamos a usar la misma nomenclatura que aprendimos en el apartado anterior, con la diferencia que esta vez todo nuestro código estará indentado cuatro espacios, para indicar que queremos ubicarlo dentro de la clase.

![image](https://github.com/ProgOrientadaObjetos-P-A-AA2023/consulta01-1bim-cdm18/assets/115649470/1e9102fb-48bf-4159-a78a-eefba256cc33)

Todas las funciones definidas dentro de una clase deberán tener por lo menos un argumento, que por convención se lo llama _self _y es una referencia a la instancia de la clase. Ahora bien, se puede crear una instancia de la clase.

![image](https://github.com/ProgOrientadaObjetos-P-A-AA2023/consulta01-1bim-cdm18/assets/115649470/d908c8bc-0d92-4de0-b2fc-ccde8eb9678b)


Una clase también puede contener variables, a las que se conoce con el nombre de atributos. En primer lugar, se define el método Ejecutor ya mencionado que, al igual que el resto, debe llevar por primer argumento a self. Dentro de él al crear una variable, para que no se pierda una vez finalizada la función y pueda ser accedida desde otros métodos de la clase (incluso por fuera), es definida como _self.nombre_. Haciendo practicamente lo siguiente:
![image](https://github.com/ProgOrientadaObjetos-P-A-AA2023/consulta01-1bim-cdm18/assets/115649470/dd6e5165-6e69-4c30-ae9b-45c40f177cc3)


Para crear atributos definimos un método especial llamado __init__(), que es invocado por Python automáticamente siempre que se crea una instancia de la clase (conocido también como constructor o inicializador/ejecutor).

![image](https://github.com/ProgOrientadaObjetos-P-A-AA2023/consulta01-1bim-cdm18/assets/115649470/d95ec51b-7f56-40c8-a59b-e11a502ec5bd)

