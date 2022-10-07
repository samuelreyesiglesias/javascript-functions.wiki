class Cursos{ 

    constructor(nombre,categoria,precio){ 

        this._nombre = nombre; 

        this._categoria = categoria; 

        this._precio = precio; 

    } 


    
    get nombre(){ return this._nombre; } 

    set nombre(nombre){ this._nombre = nombre; }



    get categoria(){return this._categoria;}

    set categoria(categoria){this._categoria = categoria;}



    get precio(){return this._precio;}

    set precio(precio){this._precio = precio;}

    
} 


const CursoJsPOO = new Cursos('Js POO','Programacion',100);


![e513d27ffb48633f56e221070fd0bfaa](https://user-images.githubusercontent.com/51006648/194660972-3bb705af-662b-4964-8b1e-3d0232414364.jpg)




CursoJsPOO.nombre; // 'Js POO'