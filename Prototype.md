<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Prototype</title>
</head>

<body>

    <pre>
        Que es un prototype?
        Un prototype es una referencia a un objeto que se puede usar para crear nuevos objetos.
    
        Por ejemplo, si queremos crear una clase llamada Persona, podemos hacer lo siguiente:
        // Creamos la clase Persona
        class Persona{
            // Creamos el constructor de la clase
            constructor(nombre, apellido){
                this.nombre = nombre;
                this.apellido = apellido;
            }
            // Creamos un método que imprima el nombre y apellido
            imprimirNombre(){
                console.log(`${this.nombre} ${this.apellido}`);
            }
        }
        // Creamos un objeto de la clase Persona
        const persona = new Persona('Juan', 'Perez');
        // Imprimimos el nombre y apellido
        persona.imprimirNombre(); // 'Juan Perez'
        // Creamos una segunda persona
        const otraPersona = new Persona('Pedro', 'Gomez');
        // Imprimimos el nombre y apellido  
        otraPersona.imprimirNombre(); // 'Pedro Gomez'
        // Ahora vamos a crear una clase que herede de Persona
        class Alumno extends Persona{
            // Creamos el constructor de la clase
            constructor(nombre, apellido, carrera){
                // Llamamos al constructor de la clase padre
                super(nombre, apellido);
                this.carrera = carrera;
            }
            // Creamos un método que imprima el nombre, apellido y carrera
            imprimirNombre(){
                // Llamamos al método imprimirNombre de la clase padre
                super.imprimirNombre();
                console.log(`${this.carrera}`);
            }
        }
        // Creamos un objeto de la clase Alumno
        const alumno = new Alumno('Juan', 'Perez', 'Ingeniería en Sistemas');
        // Imprimimos el nombre, apellido y carrera
        alumno.imprimirNombre(); // 'Juan Perez Ingeniería en Sistemas'
        
        ¿Qué pasa si queremos crear una clase que herede de otra clase que no existe?
        Para evitar esto, podemos usar el método Object.create()
        const persona = Object.create(Object.prototype);
        persona.nombre = 'Juan';
        persona.apellido = 'Perez';
        persona.imprimirNombre = function(){
            console.log(`${this.nombre} ${this.apellido}`);
        }
        persona.imprimirNombre(); // 'Juan Perez'
        // Ahora vamos a crear una clase que herede de Persona
        class Alumno extends Persona{
            // Creamos el constructor de la clase
            constructor(nombre, apellido, carrera){
                // Llamamos al constructor de la clase padre
                super(nombre, apellido);
                this.carrera = carrera;
            }
            // Creamos un método que imprima el nombre, apellido y carrera
            imprimirNombre(){
                // Llamamos al método imprimirNombre de la clase padre
                super.imprimirNombre();
                console.log(`${this.carrera}`);
            }
        }
        // Creamos un objeto de la clase Alumno
        const alumno = new Alumno('Juan', 'Perez', 'Ingeniería en Sistemas');
        // Imprimimos el nombre, apellido y carrera
        alumno.imprimirNombre(); // 'Juan Perez Ingeniería en Sistemas'
    
    </pre>

</body>

</html>