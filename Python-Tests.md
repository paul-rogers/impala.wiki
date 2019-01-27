Impala uses [pytest](https://docs.pytest.org/en/latest/contents.html) for testing. The test files are deeply wrapped, however, by a set of ad-hoc scripts so that the pytest aspect can be hard to see. Impala tests are run using the [`${IMPALA_HOME}/tests/run-tests.py`](https://cwiki.apache.org/confluence/display/IMPALA/How+to+load%2C+run%2C+and+create+new+Impala+tests) script.

Tests work best when you have a good understanding of the source code; they are not meant to be be self documenting or to explain problems that they find.

Tests are extremely verbose, but are somewhat tight lipped about explaining failures. That is, you can get thousands of lines of output, but no clear indication if something failed or what it is. Veterans know where to look, but newbies can get lost.

## Exploration Strategies

* core - ??
* exhaustive - ??

Core is run in the pre-review tests. Levels are not cumulative: tests that run in core do not (may not?) run in exhaustive.

## Exit Codes

It does appear that pytest exit codes are reported in Impala logs. See [this page](https://docs.pytest.org/en/latest/usage.html) for the list. In particular 0 means good, 1 means a test failed, anything else means that something is broken.

## Finding Failures

*Do not* rely on the reported pass/fail numbers at the end of the run: they lie. You can have a failure, but get a report that all tests ran. It seems that some tests run in parallel, or sequentially and that the final number is only the number of the last bit of tests; the failures for prior runs are reported separately. You have to hunt through the logs to determine if anything failed or what it might be.

In a build, look for an entry like this:

```
04:20:18 =================================== FAILURES ===================================
04:20:18 ___________________________ TestWebPage.test_catalog ___________________________
04:20:18 [gw4] linux2 -- Python 2.7.5 /data/jenkins/workspace/impala-cdh6.x-core/repos/Impala/bin/../infra/python/env/bin/python
04:20:18 webserver/test_web_pages.py:265: in test_catalog
04:20:18     self.__test_table_metrics("functional", "alltypes", "total-file-size-bytes")
04:20:18 webserver/test_web_pages.py:283: in __test_table_metrics
04:20:18     "?name=%s.%s" % (db_name, tbl_name), metric, ports_to_test=self.CATALOG_TEST_PORT)
04:20:18 webserver/test_web_pages.py:144: in get_and_check_status
04:20:18     assert response.status_code == requests.codes.ok\
04:20:18 E   AssertionError: Offending url: http://localhost:25020/table_metrics?name=functional.alltypes
04:20:18 E   assert (200 == 200 and 'total-file-size-bytes' in '<!--\nLicensed to the Apache Software Foundation (ASF) under one\nor more contributor license agreements.  See the NOTI...lltypesare not available because the table is currently modified by another operation.</pre>\n\n</div>\n</body>\n</html>\n\n')
04:20:18 E    +  where 200 = <Response [200]>.status_code
04:20:18 E    +  and   200 = <lookup 'status_codes'>.ok
04:20:18 E    +    where <lookup 'status_codes'> = requests.codes
04:20:18 E    +  and   '<!--\nLicensed to the Apache Software Foundation (ASF) under one\nor more contributor license agreements.  See the NOTI...lltypesare not available because the table is currently modified by another operation.</pre>\n\n</div>\n</body>\n</html>\n\n' = <Response [200]>.text
04:20:18 ----------------------------- Captured stderr call -----------------------------
04:20:18 -- 2019-01-25 04:16:29,992 INFO     MainThread: Starting new HTTP connection (1): localhost
```

The key things to note:

* The name of the test is *not* the name inside the nice heading, it is instead the file listed two lines later. In this case, `webserver/test_web_pages.py`.
* Somewhere in the stack will be the actual test function, something you'll learn over time.
* Tests usually fail due to a failed Python `assert`. In the happy path, the assert is very clear from the stack. But, in most cases, such as the above, the assert is buried inside a helper function that does a higher-level check.
* In this case, the code is comparing two blocks of text: a "golden" block typically from a file, and an "actual" block obtained in the test. This test appears to be doing a simple comparison. Others do a line-by-line comparison and the incorrect line will be buried somewhere in a long list of comparisons.
* Sometimes the captured stderr log can be helpful, other times not.

When you see a failure, the next logical step is to reproduce it in your own dev environment as described below.