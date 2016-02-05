
[Q] Cum initializez niste variabile din Broadcast? Sau e ok sa fac asta?
     - case class?
     - ex var: publishingSystem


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
