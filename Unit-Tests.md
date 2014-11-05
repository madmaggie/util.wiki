### Assert method arguments

1) Mockito

`ArgumentCaptor<Person> argument = ArgumentCaptor.forClass(Person.class);`

   `verify(mock).doSomething(argument.capture());`

   `assertEquals("John", argument.getValue().getName());`


2) JMockit

`private static class NewClass extends MockUp<MockSomeClass> {   `
    
		@Mock(invocations = 1)      
 
		private static void methodToMock(final String arg) { 

			assertThat(arg, is(equalTo("myValue")));      

		}

`}`

### Links
* http://mockito.googlecode.com/svn/branches/1.8.0/javadoc/org/mockito/Mockito.html 
* http://gojko.net/2009/10/23/mockito-in-six-easy-examples/ 
* http://tutorials.jenkov.com/java-unit-testing/stub-mock-and-proxy-testing.html