class StopSparkContextThread extends Runnable{
    @Override
    def run() {
      try {
        Thread.sleep(13000)
        SparkContextForStdout.context.stop()
      } catch {
        case (e: InterruptedException) => e.printStackTrace()
      }
    }
  }

val thrower = new StopSparkContextThread
    new Thread(thrower).start()