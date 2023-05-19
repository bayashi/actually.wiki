# Assert 1 object

## Expect &lt;nil&gt;

[playground](https://go.dev/play/p/RWbHaDd30xS)

```go
a.Got("").Nil(t)
```

```go
=== RUN   Test
    prog_test.go:10: 
        	Trace:       	/tmp/sandbox1163385091/prog_test.go:10
        	Function:    	Test()
        	Expected:    	<nil>
        	Actually got:	Type:string, ""
--- FAIL: Test (0.00s)
FAIL
```

## Expect not &lt;nil&gt;

[playground](https://go.dev/play/p/4_96oZ30-65)

```go
a.Got(nil).NotNil(t)
```

```go
=== RUN   Test
    prog_test.go:10: 
        	Trace:       	/tmp/sandbox331591686/prog_test.go:10
        	Function:    	Test()
        	Fail reason: 	Expected other than <nil>, but got <nil>
        	Expected:    	Not <nil>
        	Actually got:	<nil>
--- FAIL: Test (0.00s)
FAIL
```

## Expect True

[playground](https://go.dev/play/p/uOGwIo5FPwd)

```go
a.Got(1).True(t)
```

```go
=== RUN   Test
    prog_test.go:10: 
        	Trace:       	/tmp/sandbox543705390/prog_test.go:10
        	Function:    	Test()
        	Fail reason: 	Different type
        	Expected:    	Boolean type <true>
        	Actually got:	Type:int, 1
--- FAIL: Test (0.00s)
FAIL
```

### same boolean type, but it's `false`

[playground](https://go.dev/play/p/Hr8_Ua5hTae)

```go
a.Got(false).True(t)
```

```go
=== RUN   Test
    prog_test.go:10: 
        	Trace:       	/tmp/sandbox1884561809/prog_test.go:10
        	Function:    	Test()
        	Expected:    	Boolean type <true>
        	Actually got:	false
--- FAIL: Test (0.00s)
FAIL
```

## Expect false
[
playground](https://go.dev/play/p/izAf-IHXQwH)

```go
a.Got(0).False(t)
```

```go
=== RUN   Test
    prog_test.go:10: 
        	Trace:       	/tmp/sandbox414188558/prog_test.go:10
        	Function:    	Test()
        	Fail reason: 	Different type
        	Expected:    	Boolean type <false>
        	Actually got:	Type:int, 0
--- FAIL: Test (0.00s)
FAIL
```

# Assert 2 objects

## Simple string

[playground](https://go.dev/play/p/XWZspFfjN_g)

```go
a.Got("aiko").Expect("eiko").Same(t)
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
a.Got(int32(123)).Expect(float32(123)).Same(t)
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

TBD...