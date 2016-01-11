
https://community.oracle.com/thread/1527929?start=0&tstart=0
http://stackoverflow.com/questions/21786780/how-to-read-value-from-bean-in-applicationcontext-xml

<bean id="configurationEncryptor" class="org.jasypt.encryption.pbe.config.SimpleStringPBEConfig" >
        <property name="algorithm" value="PBEWithMD5AndDES"/>
        <!--<property name="password" value ="${stout.master.key}"/>-->
        <property name="password" value =reader./>
    </bean>

    <bean id="encryptor" class="org.jasypt.encryption.pbe.StandardPBEStringEncryptor">
        <property name="config" ref="configurationEncryptor" />
    </bean>

    <bean id="propertyPlaceholderConfigurer" class="org.jasypt.spring3.properties.EncryptablePropertyPlaceholderConfigurer">
        <constructor-arg ref="encryptor" />
        <property name="location">
            <value>file:///${stdOut.home.folder}/stdout-launcher/config/orca.properties</value>
        </property>
    </bean>



test:

<bean id="environmentVariablesConfiguration"  class="org.jasypt.encryption.pbe.config.EnvironmentStringPBEConfig">
        <property name="algorithm" value="PBEWithMD5AndDES" />
        <property name="passwordEnvName" value="APP_ENCRYPTION_PASSWORD" />
    </bean>

    <bean id="configurationEncryptor" class="org.jasypt.encryption.pbe.StandardPBEStringEncryptor">
        <property name="config" ref="environmentVariablesConfiguration" />
    </bean>

    <bean id="propertyPlaceholderConfigurer" class="org.jasypt.spring3.properties.EncryptablePropertyPlaceholderConfigurer">
        <constructor-arg ref="configurationEncryptor" />
        <property name="locations">
            <value>file:src/test/config/orca-test-encrypt.properties</value>
        </property >
    </bean>

     <property name="username" value="${orca.connection.username}"/>
     <property name="password" value="${orca.connection.password}"/>

<bean id="propertyPlaceholderConfigurer" class="org.jasypt.spring3.properties.EncryptablePropertyPlaceholderConfigurer">
        <constructor-arg ref="configurationEncryptor" />
        <property name="ignoreUnresolvablePlaceholders" value="true"/>
        <property name="location">
            <!--<value>"file:src/main/config/orca.properties"</value>-->
            <value>"file:///${stdOut.home.folder}/stdout-HK/stdout-launcher/config/orca.properties"</value>
        </property>
    </bean>

    <bean id="configurationEncryptor" class="org.jasypt.encryption.pbe.StandardPBEStringEncryptor">
        <property name="config" ref="environmentVariablesConfiguration" />
    </bean>

    <bean id="environmentVariablesConfiguration"  class="org.jasypt.encryption.pbe.config.EnvironmentStringPBEConfig">
        <property name="algorithm" value="PBEWithMD5AndDES" />
        <property name="password" value="${stout.master.key}" />
    </bean>


<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:util="http://www.springframework.org/schema/util"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
            http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd
            http://www.springframework.org/schema/util http://www.springframework.org/schema/util/spring-util.xsd">



def getEncryptor: StandardPBEStringEncryptor = {
    StdOutInit.getApplicationContext.getBean("configurationEncryptor").asInstanceOf[StandardPBEStringEncryptor]
  }


class Decryptor(fileName: String, consolePrinter: ConsolePrinter) {

  private val encryptor = EncryptedValues.getEncryptor

  private val props: EncryptableProperties = getEncriptableProperties

  def loadProps(): Unit = {
    props.load(new FileInputStream(fileName))
  }

  private def getEncriptableProperties = {
    new EncryptableProperties(encryptor)
  }

  def getProperty(key: String): String = {
    try {
      props.getProperty(key)
    } catch {
      case ei: EncryptionInitializationException => {
        consolePrinter.printError("Decryption key is not set" +
          "Check if encryption key is provided in location: userHome\\stout\\stoutEncrypt.txt")
        ""
      }
      case eop: EncryptionOperationNotPossibleException => {
        consolePrinter.printError("Encryption has failed." +
          "The decryption key could be different then the key used for encryption")
        ""
      }
    }
  }
}


class Encryptor(fileNames: List[String], consolePrinter: ConsolePrinter) {

  private val encryptor: StandardPBEStringEncryptor = EncryptedValues.getEncryptor

  def encryptAllProps() : Unit = {
    for (fileName <- fileNames) {
      encryptProps(fileName)
    }
  }

  private def encryptProps(fileName: String) : Unit = {
    try {
      val config = new Properties()
      config.load(new FileInputStream(fileName))

      for (key <- EncryptedValues.values) {
        val encryptedValue = encrypt(config.getProperty(key.toString))
        config.setProperty(key.toString, "ENC(" + encryptedValue + ")")
      }
      config.store(new FileOutputStream(fileName), "")
    } catch {
      case ei: EncryptionInitializationException => consolePrinter.printError("Encryption key is not setup")
      case ei: EncryptionOperationNotPossibleException => consolePrinter.printError("Encryption has failed")
    }
  }


  def encrypt(input: String): String = {
    encryptor.encrypt(input)
  }

  def decrypt(input: String): String = {
    encryptor.decrypt(input)
  }
}


class EncryptorTest extends UnitFunSuite {

//  override protected def beforeAll() {
//    new MockUp[EncryptedValues.type]() {
//      @Mock
//      def getEncryptor(): StandardPBEStringEncryptor = {
//        val testEncryptor = new StandardPBEStringEncryptor()
//        testEncryptor.setAlgorithm("PBEWithMD5AndDES")
//        testEncryptor.setPassword("default")
//        testEncryptor
//      }
//    }
//  }

  private object TestEncryptInstance extends Encryptor(List("src/test/config/orca-test-encrypt.properties"), consolePrinter)

  private object DecryptorInstance extends Decryptor("src/test/config/orca-test-encrypt.properties", consolePrinter)

  val consolePrinter : ConsolePrinter = new ConsolePrinter

  test("Encrypt for a string") {
    Given("the original password in clear text")
    val originalPassword = "pass"
    When("the password is encrypted")
    val encryptedPassword = TestEncryptInstance.encrypt(originalPassword)
    And("the password is decrypted")
    val decryptedPassword = TestEncryptInstance.decrypt(encryptedPassword)
    Then("the original password is equal to the decrypted password")
    assert(originalPassword == decryptedPassword)
  }

  test("Encrypt for all specified props") {
    Given("A properties file that has username and password unencrypted")
    val fileName = "src/test/config/orca-test-encrypt.properties"
    val config = new Properties()
    config.load(new FileInputStream(fileName))
    config.setProperty("orca.connection.username", "user")
    config.setProperty("orca.connection.password", "pass")
    config.store(new FileOutputStream(fileName), null)

    When("the required properties have been encrypted and loaded to the Decryptor")
    TestEncryptInstance.encryptAllProps
    DecryptorInstance.loadProps

    Then("the original password is equal to the decrypted password")
    DecryptorInstance.getProperty("orca.connection.username") should equal ("user")
    DecryptorInstance.getProperty("orca.connection.password") should equal ("pass")
  }
}









https://wiki.jasig.org/display/CASUM/HOWTO+Use+Jasypt+to+encrypt+passwords+in+configuration+files

<dependency>
            <groupId>org.jasypt</groupId>
            <artifactId>jasypt-spring3</artifactId>
            <version>1.9.0</version>
        </dependency>


http://stackoverflow.com/questions/3423135/how-to-use-encrypted-password-in-apache-basicdatasource?answertab=votes#tab-top

http://forum.spring.io/forum/spring-projects/security/50519-encrypting-passwords-in-property-files

http://www.jasypt.org/howtoencryptuserpasswords.html

http://stackoverflow.com/questions/7249880/spring-encrypt-values-from-properties-file

http://www.jasypt.org/maven.html