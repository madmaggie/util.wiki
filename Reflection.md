private val packageName = "com.ubs.ged.risk.stdout.hydra.generator."

   
  protected def getMeasureColumns(feedType: FeedType): Seq[String] = {
    getMeasureColumnsAsObject(feedType).flatMap(measureColumn => measureColumn.split(","))
  }

  protected def getMeasureColumnsAsObject(feedType: FeedType) = {
    val measureDefinitions = loadMeasureDefinition(feedType: FeedType)
    measureDefinitions.map(measureDefinition =>
      getExtraColumnsFromMeasure(measureDefinition) ++ measureDefinition.hydraColumn.asInstanceOf[SealedHydraColumn].columnName
    )
  }

  private def getExtraColumnsFromMeasure(measureDefinition: MeasureCreator): String = {
    val measureType = measureDefinition.getClass.getCanonicalName.split(packageName)(1)
    measureType match {
      case "MeasureWithExtraColumnDependency" =>
        s"${measureDefinition.asInstanceOf[MeasureWithExtraColumnDependency].extraHydraColumn.asInstanceOf[SealedHydraColumn].columnName},"
      case "MDIdDependentOnCurrencyMapColumn" =>
        s"${measureDefinition.asInstanceOf[MDIdDependentOnCurrencyMapColumn].fxColumn.asInstanceOf[SealedHydraColumn].columnName},"
      case "MDIdDependentOnCurrencyMapColumnAndSingleLineCheck" =>
        s"${measureDefinition.asInstanceOf[MDIdDependentOnCurrencyMapColumnAndSingleLineCheck].fxColumn.asInstanceOf[SealedHydraColumn].columnName},"
      case _ => ""
    }
  }
