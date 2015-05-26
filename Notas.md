                                     # CONTRUCTORES
## E.T.E.1

public class Test1 {
     public Test1(){ }                         ////ninguna linea tiene error//////////
     public void Test1(){ }  ---Este es un metodo
     public int Test1(){ }  ---Este es un metodo
}

## E.T.E2

public class test1{
     int x;
     float y;                           
     public Test1(int x, float y){ }
     public Test1(float x, int y){ }
     public Test1(int y,float x){ }  ---Error---No se debe repetir la primera linea(int,float)
}

                                     # ENCAPSULAMIENTO

## Encapsulamiento es el ocultamiento de informacion (atributos)

1.- Poner los atributos con modificador private
2.- Para asignar valor a cada atributo implementar en la clase un metodo o mutador. Siempre son public
3.- Para poder el valor asignao con los metodos mutados se debe crear un metodo para cada atributo