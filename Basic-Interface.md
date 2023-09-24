# Assertion interface

Specific interfaces like below.

```go
actually.Got(v).True(t)
actually.Got(v).Expect(vv).Same(t)
```

Set any value by `Got`, then call assertion method with `*testing.T`. If you want to assert 2 objects, then you set one more value by `Expect`. This is basic interface of Actually.

You can call the two methods `Got` and `Expect` in any order.

And all assertion methods for 2 objects on Actually have `Same` or `NotSame` prefix. 

# Fail report

This is a report of actually on fail.

```go
=== RUN   Test
    prog_test.go:10: 
            Trace:          /tmp/sandbox1598591906/prog_test.go:10
            Function:       Test()
            Fail reason:    Not same value
            Expected:       Type: int, Dump: 2
            Actually got:   Type: int, Dump: 1
--- FAIL: Test (0.00s)
FAIL
```

Actually's fail report has been implemented for that you can obviously see WHY/HOW THIS TEST WAS FAILED.

See also [Helper-functions](/Helper-functions) to make your development cheerful.