
[Q] Cum initializez niste variabile din Broadcast? Sau e ok sa fac asta?
     - case class?
     - ex var: publishingSystem


trait ReportCopy extends FileContentInfoProvider {

  protected def copyLinguaFilesToExpirationFolder(outputFolder:String, stdOutJob: StdOutJob) = {

    LinguaFileType.values().foreach {
      fileType =>
        val fileNames = getFullFileName(outputFolder, LinguaFileType.valueOf(fileType.getName), stdOutJob)
        fileNames.foreach {
          fileContentInfo => copyFileToExpirationFolder(fileContentInfo.getFileName, fileContentInfo.getFilePath)
        }
    }
  }

  private def getFullFileName(outputFolder : String, linguaFileType: LinguaFileType, stdOutJob: StdOutJob) : Seq[FileContentInfo] = {
    val notificationParameter = new NotificationMessageParameters(stdOutJob.jobConfigEntry, stdOutJob.jobParams, stdOutJob.sourceDate)

    val option: Option[(Int, Seq[FileContentInfo])] = getFilesContent(stdOutJob.jobConfigEntry.outputDirectory,
      stdOutJob.sourceDate, stdOutJob.jobConfigEntry.inputFilesPattern, notificationParameter.notificationId,
      stdOutJob.jobConfigEntry.deliveryDir, true, false, false)
    option.get._2
  }



  private def copyFileToExpirationFolder(fileName: String, outputFolder: String): Unit = {
    val sourceLocation = new File( s"${outputFolder}${File.separator}${fileName}")

    val expirationFolderLocation = ConfigManager.getProperty(ConfigProperties.expirationFolder)
    val destinationLocation = new File( s"${expirationFolderLocation}${File.separator}${fileName}")

    FileUtils.copyFile(sourceLocation, destinationLocation)
  }
}






trait ReportCopy extends FlatFileNameGenerator{
  

  protected def copyLinguaFilesToExpirationFolder(broadcastVariablesContainer: Broadcast[BroadcastVariablesContainer],
                                                linguaFeed: LinguaFeed) : Boolean = {

    val outputContext = broadcastVariablesContainer.value.getOutputContext

    
    LinguaFileType.values().foreach(
      fileType => copyFileToExpirationFolder(getFullFileName(fileType, outputContext))
    
    )   

  }

  private def getFullFileName(linguaFileType: LinguaFileType, outputContext: OutputContext) {
    getFileName(LinguaFileType.CALCULATED_MEASURES,
      new File(outputContext.outputFolder),
      outputContext.publishingSystem,
      linguaFeed.getRegion,
      linguaFeed.getBusinessDate,
      linguaFeed.uniqueIdentifier,
      outputContext.fileExtension)
  }
  
  private def copyFileToExpirationFolder(fileName: String, outputContext: OutputContext): Unit = {
    val sourceLocation = new File( s"${outputContext.outputFolder}${File.separator}${fileName}")

    val expirationFolderLocation = ConfigManager.getProperty(ConfigProperties.expirationFolder)
    val destinationLocation = new File( s"${expirationFolderLocation}${File.separator}${fileName}")
    
    FileUtils.copyFile(sourceLocation, destinationLocation)
  }
  
}
