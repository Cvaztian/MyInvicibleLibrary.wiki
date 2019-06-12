# Formato
* ¿Para qué la ocupo?
* ¿Qué hace?
* ¿Cómo la instalo?
* Alguna otra información o link pertinente

# Casablanca
* La utilizo para todo el manejo del REST, tanto en cliente como en server.
* Facilita mucho la creación y la llamada a métodos REST
* https://github.com/microsoft/cpprestsdk <- Seguir instrucciones

# Json for modern C++
* La utilizo para el manejo de los JSON, tanto en cliente como en server.
* Facilita muchísimo la serialización y deserialización de los json.
* Para instalar:
  * Solo copiar el repo en la carpeta donde esta el proyecto y en el CMakeLists agregar: add_subdirectory(json)
* Repo: https://github.com/nlohmann/json.git
* Ejemplo: A continuación un ejemplo de serialización y deserialización:


#include <nlohmann/json>

nlohmann::json j;

    struct Product // Clase que se va a convertir a json y viceversa

    {

        std::string name;

        int price;

        std::vector<std::string> sizes;

    };

    Product product= Product();  // Creando el objeto a convertir

    // Populando el objeto

    product.name = "hola";

    product.price = 12;

    product.sizes = std::vector<std::string>();

    product.sizes.push_back("Ala");

    product.sizes.push_back("bala");

    // Aqui se popula el json, recordar que al no ser un lenguaje reflexivo hay que hacerlo a pata practicamente

    j = {

        { "name", product.name },   // explicit relationship between "name" and "name"
        { "price", product.price }, // explicit relationship between "price" and "price"
        { "sizes", product.sizes }  // explicit relationship between "sizes" and "sizes"
    };
    cout << j;
    // Ahora el proceso inverso
    Product nproduct = Product();  // Creo un contenedor donde voy a poner los datos que tiene el json
    nproduct.name = j["name"];  // Y voy, atributo por atributo, llenandolo.
    cout << product.name;

