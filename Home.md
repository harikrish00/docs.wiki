
1. Have setUp() and tearDown() methods and separate out the repeating items into them
1. setUp() method should have @Before annotation. Example below

```groovy
@Before
public void setUp() {
	// Initialize objects and other variables
}
```

1. tearDown() should have @After annotation. Example below

```groovy
@After
public void setUp() {
	// Destroy objects and other variables
}
```

### Testing Exceptions

Lets use the @Test(expected = Exception.class) when testing exceptions. Example below

```groovy
@Test( expected = WorkflowMissingKeyException )
public void testMissingKeyInTheSpecThrowsException() throws WorkflowMissingKeyException {
	workflow.validate()
}
```


### Naming convention

1. Annotate test cases with @Test
1. Capitalize the test case function names with the following convention
1. We are testing the behaviour so the test case function name should clearly specify what we are testing

```groovy
public void testValidateReturnsTrueForGoodWorkflowSpec()
public void testValidateThrowsExceptionWhenKeyMissingInTheSpec()
public void testValidateReturnsFalseIfNoSpecKey()
```
### As minimum assertions as possible

Unit tests needs to run faster and provide immediate feedback of the code being written or modified.
Hence keeping minimum assertions helps and one aspect per test case will help achieve that.

### Timeouts when possible

if there is a possibilty of test running for longer time, timeouts are useful and helps us keeping the tests run faster. 
we can use the timeout like this @Test (timeout = 200 )