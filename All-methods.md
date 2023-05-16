# Assertion for 1 object

## True

```go
actually.Got(v).True(t)
```

If `v` would be a `true` of boolean type, then it will pass. Otherwise, it will be failed.

## False

```go
actually.Got(v).False(t)
```

If `v` would be a `false` of boolean type, then it will pass. Otherwise, it will be failed.

## Nil

```go
actually.Got(v).Nil(t)
```

If `v` would be a `nil`, then it will pass.

## NotNil

```
actually.Got(v).NotNil(t)
```

If `v` would be other than `nil`, then it will pass.

## NoError

```go
actually.Got(err).NoError(t)
```

If `err` would be `nil`, then it will pass.

There is a special setter for `error` value for `NoError` method: `GotError`.

```go
actually.GotError(err).NoError(t)
```

`GotError` accepts only `error` type. You can specify more strict on compile.

----------

# Assertion for 2 objects

TBD