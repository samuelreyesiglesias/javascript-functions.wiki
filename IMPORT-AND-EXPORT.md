   
Esto lo usamos desde archivo donde queremos importar los datos Javascript:





`<script type="module">`



        `//Importamos libreria Necesaria para cargar Datos de Empresa, Marca, Sucursal!`


        `import {  wait, ShowInformationOfMarca } from './js/global/GlobalFrontsApp-Empresas.js';`



    `</script>`






Esto es lo que contiene el archivo Javascript que importamos previamente 👍 






function wait(time) {

    return new Promise(resolve => {

        setTimeout(() => {

            resolve();

        }, time);

    });

}




function ShowInformationOfMarca(ID_EMPRESA) {

    app.empresaList = [];

    app.frontList = [];

    axios.get(`${HOST}EmpresaMarca/GetById/` + ID_EMPRESA)

        .then((response) => {

            app.empresaList = response.data.data;

        })

        .catch(function (error) {

            toastr.error(error.response, "Error al obtener empresas");

        });

}



export { wait, ShowInformationOfMarca };

