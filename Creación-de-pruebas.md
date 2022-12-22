# Creación de pruebas
## Código de casos de prueba
Siguiendo la teoría de cobertura de código MC/DC hemos creado 12 casos de pruebas, todos ellos en la clase [ClienteTest](https://github.com/AgustinESI/ISOFT2-2022-ET.03/blob/main/src/test/java/ISOFT2_2022_ET/ISOFT2_2022_ET/ClienteTest.java).

Todos ellos siguen dos formatos:

* Test que controlan que se lanza una excepción

``` java
@Test(expected = SinCuentaException.class)
public void cdp1() {
	Cliente cliente = new Cliente();
	cliente.setEdad(24);
	cliente.setEstudia_Trabaja(false);
	cliente.setViveSolo_VivePadres(true);
		
	cliente.tipoDeCuenta();
}
```

* Test que comprueba que el funcionamiento es correcto

``` java
@Test()
public void cdp3() {
	Cliente cliente = new Cliente();
	cliente.setEdad(15);
	cliente.setEstudia_Trabaja(false);
	cliente.setViveSolo_VivePadres(false);
		
	assertEquals(cliente.tipoDeCuenta(), "Cuenta Vamos que tu puedes");
}
```

## Pruebas 

Los resultados de las pruebas se pueden ver en los siguientes enlaces
| Pre-Mantenimiento | Post-Mantenimiento |
| ----------------- | ------------------ |
| [enlace 1](https://laurentiuzlt.github.io/)                 | [enlace 2](https://caarlos0311.github.io/)                 |
 