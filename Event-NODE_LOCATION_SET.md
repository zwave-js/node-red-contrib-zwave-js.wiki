<script>
alert('Hello')
</script>

This event is emitted when a Z-Wave Node has had its location set.

`node` represents the ID of the affected node.  
`object` is the location that was set

```javascript
{
  payload: {
    node: 2,
    event: "NODE_LOCATION_SET",
    object: "Main Hall",
    timestamp: "23-12-2020T12:23:23+000",
  }
}
```