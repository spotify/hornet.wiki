### Basic JUnit Test

    public class HornetSampleTest {
    
      private static Client hermesClient;
      private static String server;
      
      public static void config(Map<String,String> config) {
        // Will be called first, and pass in any user configuration.
        server = config.get("server");
      } 
    
      @BeforeClass
      public static void suiteSetup() {
        // Set up something for the test cycle
        hermesClient = Hermes.newClient(server);
      }
    
      @AfterClass
      public static void suiteTeardown() {
        // Tear down something for the test cycle
        hermesClient.close();
        hermesClient = null;
      }
    
      @Before
      public void setup() {
        // Set up something for the test.
      }
    
      @After
      public void teardown() {
        // Tear down something for the test.
      }
    
      @Test
      public void test1() throws Exception {
        // This is where you call hermesClient or your client and test your service.
      }
    
      @Test
      public void test2() throws Exception {
        // Test something else.
      }

    }

### Method Call Order
For each thread count cycle, test methods will be called in the following order:

    config
    suiteSetup
    
    setup
    test1
    teardown
    setup
    test1
    teardown
    setup
    test1
    teardown
    ...
    
    setup
    test2
    teardown
    setup
    test2
    teardown
    ...
    
    suiteTeardown