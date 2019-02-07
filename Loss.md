Hyperdock tries to minimize the loss of the optimization target.

## Loss File

The `loss.json` format for the loss file is:

```json
{
  "status": "OK",
  "loss": 0.0
}
```

Status can be either *FAIL* or *OK*. When status is *OK* Hyperdock expects the float *loss* to indicate how well the optmization went, where smaller is considered better. 
