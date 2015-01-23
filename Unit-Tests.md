### Standard classes can be mocked
 `Map<String, Object> messageMap = mock(Map.class);`

  `when(messageMap.isEmpty()).thenReturn(false);`
### Expect an exception

`@Rule `
  `public ExpectedException thrownException = ExpectedException.none();`

    thrownException.expect(LinguaGenerationException.class);



### Mock a component

1) Change implementation inside component

a) `final ClassName myMockedComponent = new MockUp <ClassName>() {`

    @mockit.Mock

    public final ReturnType mockedMethod(final String arg) {

    }
`}.getMockInstance();`

Usage:

`final ClassName trueComponent = Deencapsulation.getField(someObject, "classField");`

`Deencapsulation.setField(someObject, myMockedComponent );`

`assert someObject
`

b) private static final class RealClassMock extends MockUp<RealClass> {

    @mockit.Mock

    public final ReturnType mockedMethod(final String arg) {

    }
}

Usage

RealClassMock mock = new RealClassMock ();

RealClass instance = Deencapsulation.newInstance(RealClass.class);

Deencapsulation.setField(instance, "someField", someFieldReferance);

Effect will be that instance will behave like a mock


2) Return specific values when component method is called

`when(ClassName.methodName(Mockito.any(Map.class), Mockito.anyString())).thenReturn(someOtherMethod()) `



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