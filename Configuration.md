### Test Configuration

You can specify configuration on the command line or in a file that is passed in via the --config
parameter.  Every option is available in both places.  If specified in both, the command line will
take precedence.  This allows you to setup some or all variables in a configuration file and then
change some (e.g. thread-counts, duration, etc.) from run to run on the command line.

Example configuration file "awesome_load_test.conf":

    ## Test Configuration
    # Note: All these variables will be passed to the test's config method (see User Configuration below) .

    # Host to hit
    host = <...>

    ## Hornet Configuration
    
    test = com.spotify.your.AwesomeTest
    cycle_duration = 5s
    cycle_sleep_duration = 10s
    record_dir=/your/report/dir
    requests_per_seconds = 50-50-200

### User Configuration

Any other configuration parameters will be passed through to your test.  These will be accessible via the `public static void config(Map<String,String> config)` method in your test.  This will be called before any other test or setup/teardown methods.  Note that underscores and dashes are interchangeable in the configuration file, however, they will be converted to dashes in the config method.
  