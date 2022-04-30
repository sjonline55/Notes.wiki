Welcome to the Notes wiki!

Controller Testing : 
1. Unit Testing : 
You can do unit testing with Mock MVC. 

Use @Extendwith(MockitoExtension)
@AutoCOnfigureMockMVC (it is used with SpringbootTest annotation)
setup the mock mvc as standalone. 

You will need to Mock dependency
Inject dependency in controller. 
Referecen controller in mockMVC. 

2. Integration Testing 
SpringBootTest annotation used with @SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)




 

