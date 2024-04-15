# Datadog

## APM traces

**query samples**

`Service:hub-server @url:*drivers-license*`
`trace_id:2934837843`

**tricks**

search for logs using kubectl, find trace id, then do `https://app.datadoghq.com/apm/trace/{id}`

if code looks like this
```go
infra.Logger.Info().Str("event", "message.new")
```
query to find field would be `@event:message.new`

## RUM custom actions

find with `@action.target.name:foobar`