## Simple string

[playground](https://go.dev/play/p/XWZspFfjN_g)

```go
func Test(t *testing.T) {
	a.Got("aiko").Expect("eiko").Same(t)
}
```

```go
=== RUN   Test
    prog_test.go:10: 
        	Trace:       	/tmp/sandbox2938945883/prog_test.go:10
        	Function:    	Test()
        	Fail reason: 	Not same value
        	Expected:    	Dump: "eiko"
        	Actually got:	Dump: "aiko"
        	Diff Details:	--- Expected
        	             	+++ Actually got
        	             	@@ -1 +1 @@
        	             	-eiko
        	             	+aiko
--- FAIL: Test (0.00s)
FAIL
```

## Wrong type

[playground](https://go.dev/play/p/xQHiO3xzy7Y)

```go
func Test(t *testing.T) {
	a.Got(int32(123)).Expect(float32(123)).Same(t)
}
```

```go
=== RUN   Test
    prog_test.go:10: 
        	Trace:       	/tmp/sandbox4125056554/prog_test.go:10
        	Function:    	Test()
        	Fail reason: 	Different type
        	Expected:    	Type: float32, Dump: 123
        	Actually got:	Type: int32, Dump: 123
--- FAIL: Test (0.00s)
FAIL
```
