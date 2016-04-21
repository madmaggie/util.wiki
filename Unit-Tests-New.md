
existingFileTypes should contain atMostOneOf (0, 8)


1) Mocking a trait extended in the class that we want to test

 class LauncherConfigManager extends LauncherUtils { }

 * LauncherConfigManager is using 2 methods from LauncherUtils trait that we will mock in this eg
 */
 class LauncherConfigManagerTest extends UnitFunSuite {

 //We create a mock of the trait that our class is extending
  val launcherUtilMock = mock[LauncherUtils]

  //We override the methods from the extended trait with the one from our mock
  object LauncherConfigManagerTest extends LauncherConfigManager {

    override def getFileTypeAndSizeForJob(stdOutJob: StdOutJobConfigEntry, businessDate: String): (String,       Double) = {
      launcherUtilMock.getFileTypeAndSizeForJob(stdOutJob, businessDate)
    }

     override def getStdOutLauncherConfigFile(): String = {
       launcherUtilMock.getStdOutLauncherConfigFile()
     }
   }

 //Use the mock as in a normal situation
 test("Should return configurations for POSITION") {
  Mockito.when(launcherUtilMock.getFileTypeAndSizeForJob(Matchers.any[StdOutJobConfigEntry],     Matchers.any[String])).thenReturn(("txt", 100d))
  when(launcherUtilMock.getStdOutLauncherConfigFile()).thenReturn("src/test/resources/stdOutLauncher.conf")
  val jobs = LauncherConfigManagerTest.getConfigurationsForJob(stdOutJob("POSITION"))
  jobs.size should equal(3)
  jobs.foreach {
   job => job.feedType should equal("POSITION")
  }
 }


2) Mocking an Object (Objects should be used directly only when singletones are required) A good practice is to create a Facade trait for the given object that will be extended by the classed where we need to use the singleton. Then we can apply the strategy from point 1

object SingletonNeeded {

  def doSomething() {}

}

trait SingletonNeededFacade {

  def doSomething() {
    SingletonNeeded.doSomething()
  }

}
As another option we can mock up the given object in the before phase with jmockit. This will keep the same mocked value in all the test without the possibility to change it:

 before {

   new MockUp[Settings.type]() {
    @Mock
    def getStdOutLauncherConfigFolder(): String = {
      "config/"
    }
  }
}

tearDown mocked objects with mockUp


?

- Before <-> BeforeAll
