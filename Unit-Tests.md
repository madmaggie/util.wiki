### Spy

//        val test = spy(new GenerationInit)
//
//        Mockito.when(test.initBroadcastVariable(
//          org.mockito.Matchers.eq(tuple._2.jobName),
//          org.mockito.Matchers.eq("1"),
//          org.mockito.Matchers.eq(FeedType.Position),
//          org.mockito.Matchers.eq(None), org.mockito.Matchers.eq(None))).getMock



//        .initBroadcastVariable(
            //              jobName = tuple._2.jobName, taskID = "1", feedType = FeedType.Position, outputDir = Some(tuple._2.stdOutOutputFolder),
            //              configLocation = Some("src/test")
            //          ))](
//            BroadcastVariableInitTest.initBroadcastVariable(
//                            jobName = tuple._2.jobName, taskID = "1", feedType = FeedType.Position, outputDir = Some(tuple._2.stdOutOutputFolder),
//                            configLocation = Some("src/test")
//                       ))



//        BroadcastVariableInitTest.initBroadcastVariable(
//              jobName = tuple._2.jobName, taskID = "1", feedType = FeedType.Position, outputDir = Some(tuple._2.stdOutOutputFolder),
//              configLocation = Some("src/test")
//          ))




### Temporary Folder
@Rule
  implicit val parquetFolder: TemporaryFolder = new TemporaryFolder()

before {
    parquetFolder.create()
  }

trait TempFolderUtil {

  def addTempFolderToContext(path: String, linguaContext: LinguaContext): LinguaContext = {
    Deencapsulation.setField(linguaContext, "databaseFolder", path.toString)
    linguaContext
  }

  def addTempFolderToBroadcastContext(path: String, linguaContext: LinguaContext): Broadcast[LinguaContext] = {
    val broadcastContext = SparkContextForStdout.context.broadcast(addTempFolderToContext(path, linguaContext))
    broadcastContext
  }
}


### Deencapsulation

- Time consuming, uses reflection => only use when really necesary
  
  If not: create object every time or use a functon with object params that change

- Deencapsulation.setField(linguaPosObject, "id", "")


### Standard classes can be mocked
 `Map<String, Object> messageMap = mock(Map.class);`

  `when(messageMap.isEmpty()).thenReturn(false);`
### Expect an exception

`@Rule `
  `public ExpectedException thrownException = ExpectedException.none();`

    thrownException.expect(LinguaGenerationException.class);

    intercept[NullPointerException] { }


### Mock a component

1) Using JMockit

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

The effect will be that instance will behave like a mock:

RealClassMock mock = new RealClassMock ();

RealClass instance = Deencapsulation.newInstance(RealClass.class);

Deencapsulation.setField(instance, "someField", someFieldReferance);


2) Using Mockito

You will return specific values when component method is called.

More issues with static methods / fields and private method / fields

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