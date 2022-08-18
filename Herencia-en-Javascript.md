


class Dispositivo{

    constructor(name){

        this._name = name;

    }

    encender(){

        console.log(`${this._name} encendido`);

    }

}


class Smartphone extends Dispositivo{

    constructor(name){

        super(name);

    }

    encender(){

        super.encender();

        console.log(`${this._name} encendido`);

    }

}

class Tablet extends Dispositivo{

    constructor(name){
        super(name);
    }
    encender(){
        super.encender();

        console.log(`${this._name} encendido`);
    }
}


class SmartTV extends Dispositivo{

    constructor(name){

        super(name);

    }

    encender(){

        super.encender();

        console.log(`${this._name} encendido`);

    }

}



