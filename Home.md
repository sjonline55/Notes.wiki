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

You can use testRestTemplate for testing. 

the response you will get in the form of responseEntity. 

Testing BDD VS TDD : 

BDD - It is behavioral driven testing. It is similar to acceptance testing. The focus of this testing is from end user perspective. 

TDD : This framework is used to test small methods in the code. 

The BDD and TDD both can be used together

The BDD helps developer give more confidence as works as acceptance test. 


TDD Standards : 
Focus on one feature at a time
Make sure each test fails initially
Write a test before writing production code
Have a good naming convention
Write independent tests
Automate tests
Tests should execute fast
Write short tests
Use mocks to reduce coupling
Refactor often
Know when to use TDD






 

