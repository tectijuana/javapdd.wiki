PATRON PROTOTYPE

El patrón de diseño Prototype (Prototipo), tiene como finalidad crear nuevos objetos duplicándolos, clonando una instancia creada previamente.
Este patrón especifica la clase de objetos a crear mediante la clonación de un prototipo que es una instancia ya creada. La clase de los objetos que servirán de prototipo deberá incluir en su interfaz la manera de solicitar una copia, que será desarrollada luego por las clases concretas de prototipos.

USOS

Este patrón propone la creación de distintas variantes de objetos que nuestra aplicación necesite, en el momento y contexto adecuado. Toda la lógica necesaria para la decisión sobre el tipo de objetos que usará la aplicación en su ejecución se hace independiente, de manera que el código que utiliza estos objetos solicitará una copia del objeto que necesite. En este contexto, una copia significa otra instancia del objeto. El único requisito que debe cumplir este objeto es suministrar la funcionalidad de clonarse.

EJEMPLO

**![](https://github.com/Ulises-Camacho/new-bridged-heroku/blob/master/prototype%20chart.png)**

En el caso, por ejemplo, de un editor gráfico, podemos crear rectángulos, círculos, etc... Como copias de prototipos. Estos objetos gráficos pertenecerán a una jerarquía cuyas clases derivadas implementarán el mecanismo de clonación.

PROS: 

Este patrón permite la especificación de nuevos objetos generando un objeto con valores por defecto sobre el que posteriormente se podrán aplicar cambios. La especificación de nuevos objetos también puede realizarse mediante la variación de su estructura. Reducción del número de subclases.

CONTRAS:

La jerarquía de prototipos debe ofrecer la posibilidad de clonar un elemento y esta operación puede no ser sencilla de implementar. Por otro lado, si la clonación se produce frecuentemente, el coste puede ser importante.

CODIGO EJEMPLO:

    import java.sql.*;
    import java.util.HashMap;
    import java.util.ArrayList;
    import java.util.Map;

    import java.net.URI;
    import java.net.URISyntaxException;

    import static spark.Spark.*;
    import spark.template.freemarker.FreeMarkerEngine;
    import spark.ModelAndView;
    import static spark.Spark.get;

    import com.heroku.sdk.jdbc.DatabaseUrl;
 
    interface Shape {
    public void draw();
    } 

    class Square implements Shape {
    public void draw() {
 
    get("/hello", (req, res) -> "Square");

        get("/", (request, response) -> {
                Map<String, Object> attributes = new HashMap<>();
                attributes.put("message", "Square");

            return new ModelAndView(attributes, "index.ftl");
        }, new FreeMarkerEngine());
 
 
    }
    }
 
    class Line implements Shape {
    public void draw() {
 
    get("/hello", (req, res) -> "\nLinea");

    get("/", (request, response) -> {
            Map<String, Object> attributes = new HashMap<>();
            attributes.put("message", "\nLine");

            return new ModelAndView(attributes, "index.ftl");
        }, new FreeMarkerEngine());
 
     }
    }
    class Cricle implements Shape {
    public void draw() {
 
    get("/hello", (req, res) -> "\nCirculo");

    get("/", (request, response) -> {
            Map<String, Object> attributes = new HashMap<>();
            attributes.put("message", "\nCirculo");

            return new ModelAndView(attributes, "index.ftl");
        }, new FreeMarkerEngine());
 
     }
    }


    class Main {

      public static void main(String[] args) {
      port(Integer.valueOf(System.getenv("PORT")));
      staticFileLocation("/public");

      Shape s2 = new Square ();
      Shape s1 = new Line ();
      Shape s3 = new Circle();
    
     paint (s1);
     paint (s2);
     paint (s3);
 
    get("/db", (req, res) -> {
      Connection connection = null;
      Map<String, Object> attributes = new HashMap<>();
      try {
        connection = DatabaseUrl.extract().getConnection();

        Statement stmt = connection.createStatement();
        stmt.executeUpdate("CREATE TABLE IF NOT EXISTS ticks (tick timestamp)");
        stmt.executeUpdate("INSERT INTO ticks VALUES (now())");
        ResultSet rs = stmt.executeQuery("SELECT tick FROM ticks");

        ArrayList<String> output = new ArrayList<String>();
        while (rs.next()) {
          output.add( "Read from DB: " + rs.getTimestamp("tick"));
        }

        attributes.put("results", output);
        return new ModelAndView(attributes, "db.ftl");
      } catch (Exception e) {
        attributes.put("message", "There was an error: " + e);
        return new ModelAndView(attributes, "error.ftl");
        } finally {
        if (connection != null) try{connection.close();} catch(SQLException e){}
        }
      }, new FreeMarkerEngine());

      }

     static void paint (Shape s) {
     s.draw ();
      }

     }

