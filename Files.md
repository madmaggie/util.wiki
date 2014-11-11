
public static final String LINE_SEPARATOR = "\r\n|\n|\r";

 public boolean writeFile(final String file, final String data) {
        boolean writeWasOk = false;
        try {
            org.apache.commons.io.FileUtils.writeStringToFile(new File(file), data);
            writeWasOk = true;
        } catch (IOException e) {
            logger.error("Could not write to the output file: " + file, e);
        }
        return writeWasOk;
    }

    public boolean deleteFile(final String file) {
        boolean deleteWasOk = false;
        try {
            Files.delete(FileSystems.getDefault().getPath(file));
            deleteWasOk = true;
        } catch (IOException e) {
            logger.error("Could not delete the output file: " + file, e);
        }
        return deleteWasOk;
    }

 public int getNumberOfLines(final String str) throws IOException {
            return  str.split("\r\n|\r|\n").length;
    }

public boolean initRootFolder(final String rootFolder) {
        boolean result = true;
        File root = new File(rootFolder);

        if (!root.exists()) {
            result = new File(rootFolder).mkdirs();
        }

        return result;
    }

DigestUtils.md5Hex(data)