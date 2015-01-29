`public class ResourceBundleTest {`

    `public static void main(String [] args) {`

        `ClassLoader cl = ClassLoader.getSystemClassLoader();`

        `URL[] urls = ((URLClassLoader)cl).getURLs();`

        `for(URL url: urls){`
            `System.out.println(url.getFile());`
        `}`

        `ResourceBundle rb = ResourceBundle.getBundle("MyResouceBundle");`
        `rb.getString("hello");`


    `}`

`}`
