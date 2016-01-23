-Hoy veremos estructuras de control ciclo for. ( BD1 -normalizacion, cene val)  orlc
github/curso-basededatos/bse-datos. 
-https://github.com/curso-basedatos/base-datos/wiki/introduccion
-INTEGRIDAD DE DATOS APLICAR HASTA LA TERCERA FORMA, FÁCIL DE BUSCAR DATOSY QUE NO HALLA DULICIDAD CUANDO SE HAGA UN DELETE
-BASE DE DATOS ES EL NÚCLEO DE U SW.
                                               peliculas
TITULO  SALA  HORARIO SINOPSIS  CLASIFICACION
SNOOPY 1,2,3,  1,2,3 TABLA SNOOPY  AAA
UN DATO MUCHOS DATOS    UN DATO   UN DATO

SOLUCIÓN DE LA  1 FORMA NORMAL                                     SOLUCIÓN DE LA 2 FORMA NORMAL
--------------                                                       --------------                                                       
PELÍCULAS(TABLA)                                                      PELÍCULAS(TABLA)
TITULO, SINOPSIS, CLASIFICACIÓN                            ID_PELICULA (PK), TITULO,SINOPSIS, CLASIFICACION
UNO A MUCHOS                                                  -------------------------------------                   
---------------                                                      SALA (TABLA)
SALA (TABLA)                                                     ID_PELICULA(FK), NUM_SALA(INTEGER)
---------------                                                   ----------------------------------
HORARIO (TABLA)                                                          HORARIO
---------------                                                    ID_PELICULA(FK),  HORA(VARCHAR)