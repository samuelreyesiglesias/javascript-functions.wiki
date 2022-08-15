Vue.component("comp", {

    data: function () {

        return {

            count:0

        }

    },

    computed: {


    }, watch: {


    }, methods: {

        alerta: function () {

            toastr.warning("ok")

        },

        funcion: function () {

            toastr.success("New testing of a function inside methods");

        }

    },

    props: ["valor"],

    //cuando usemos componentes debemos tener un elemento contenedor de los demas elementos html... y dentro de esta etiqueta padre anidar

    //las variables tanto props como las que estan ubicadas en el objeto data.


    template: `<b>Hi {{valor}} {{ count }} <button @click="count++">You clicked me {{ count }} times.</button><button @click="alerta">Test </button>

 <input type=button value="ver" @click="funcion"> </b>`


});




//esta es la forma de llamar este componente


/*<comp valor="Hola este es un componente vue"></comp>*/

