> Below steps to provide method level description for swagger

1.Import io.swagger.annotations.ApiOperation

2.Add method level annotation 
@ApiOperation(value = "  short description here ", notes ="detailed description of method  ")

Or 

@ApiOperation(value = " short description here ",
              notes = "  detailed description of method  ",
              response = Name of response class,
              responseContainer = "Object")

3.Please use below url for swagger documentation 
  [SwaggerUI](http://localhost:8099/swagger-ui.html#/)
             
please mention port number of your srevice.

Dependencies for swagger are:

` <dependency>`
 	`<groupId>io.springfox</groupId>`
 	`<artifactId>springfox-swagger2</artifactId>`
 	`<version>2.6.1</version>`
 	`<scope>compile</scope>`
 `</dependency>`
 `<dependency>`
         `<groupId>io.springfox</groupId>`
 	`<artifactId>springfox-swagger-ui</artifactId>`
 	`<version>2.6.1</version>`
 	`<scope>compile</scope>`
 `</dependency>`

